---
type: design
title: MediaVault Security
created: 2026-05-21
updated: 2026-05-21
status: stable
tags: [design, security, audit, encryption]
---

# MediaVault Security

Canonical reference for what the vault protects against, what it doesn't, and which mechanisms enforce each property. Written after the 2026-05-21 security audit consolidated and hardened the existing protections, and updated the same day after a follow-up audit pass tightened the IPC ID gate, the path validator's resolution order, the export gen-counter race, and ripped out every legacy / backward-compat code path that defended formats this codebase has never shipped.

The encryption-at-rest core (Argon2id → AES-256-GCM → AEAD-with-AAD blobs + WAL) was already solid pre-audit. The first pass closed gaps around the IPC trust boundary, path safety, integrity binding, and lock-time invalidation. The second pass deleted ~370 lines of dead legacy code (v2 blobs, empty-AAD WAL fallback, empty-AAD master-key wrap fallback, flat→bucketed migration, fixup_extensions) — the codebase now has exactly one on-disk format per artifact and rejects anything else as Corrupt. A follow-up MED batch landed 10 of 19 audit MEDs: blob `total`-field allocation cap, salt-length strict check, lock-state desync fix, drag-drop listener leak, search-store stale-id scrub, modal-aware keyboard handling for Lightbox + GalleryPage, path-leak in `AlreadyExists`, symlink rejection on import sources, and an existence check on the `export_file` target. A second MED batch then landed M2 (gen-counter checks on every multi-chunk decrypt path, not just streaming exports) and M7 (validator + sanitizer extended to Windows reserved stems, trailing dot/whitespace, Unicode bidi controls, and a 255-byte length cap).

For implementation detail on the underlying storage, blob format, and WAL: see [[storage]]. For the decisions that shaped each format: ADRs [[../decisions/0001-wal-instead-of-rewriting-snapshot|0001]]–[[../decisions/0006-name-uniqueness|0006]].

---

## 1. Threat model

| Threat | Defended | Mechanism |
|--------|----------|-----------|
| Lost laptop / stolen drive | ✓ | Encryption at rest. Master key derived from password (Argon2id), wrapped under password-derived key. Without the password, nothing decrypts. |
| Cloud-backup leak | ✓ | Same as above — vault folder is self-encrypting. |
| Passive disclosure of blobs | ✓ | Per-chunk AES-256-GCM with random nonce. |
| Active write attack: blob header / chunk tampering | ✓ | v3 blob AAD = header ‖ chunk_idx. Any tamper fails decrypt. |
| Active write attack: WAL record reorder / drop / splice | ✓ | WAL record AAD = byte offset. Moving a record breaks decrypt. |
| Active write attack: KDF parameter downgrade in `vault.json` | ✓ | Master-key wrap AAD = KDF block (memory, iterations, parallelism, salt). Tamper breaks unwrap. Plus runtime floor (`KdfParams::validate_floor`). |
| Frontend XSS exfiltrates blobs via `mediavault://` URLs | ⚠ | CSP restricts `connect-src` to local IPC/scheme; `script-src` is `'self'` only (no `'unsafe-inline'` / `'unsafe-eval'`). Bounded but not zero — see §5. |
| Frontend XSS triggers `purge_*` to destroy live data | ✓ | `purge_file` / `purge_folder` refuse unless `deleted_at.is_some()` (`NotTrashed` error). |
| Path traversal via blob/thumbnail IDs | ✓ | `get_blob` / `get_thumbnail` UUID-validate before reaching `blob_path`'s flat fallback. Same gate on the `mediavault://` URI scheme handler. |
| Path traversal via attacker-controlled filenames in ZIP exports | ✓ | `validate_entity_name` rejects `/`, `\`, `..`, `.`, null, ASCII controls at the import/rename boundary. `sanitize_path_component` replaces them defensively at zip-write time for legacy doc state. |
| Lock-time decryption leakage | ✓ | `AtomicU64` generation counter bumped by `lock()`; long-running exports check it between chunks and abort. |
| Arbitrary file overwrite via `export_*` target | ✓ (partial) | `validate_user_path` rejects Windows reserved names and known system directory prefixes. Parent-must-exist check. Frontend dialog remains the trust anchor for the rest. |
| OOM via attacker-supplied path in import | ✓ | `MAX_IMPORT_BYTES = 8 GiB` enforced via stat before `fs::read`. |
| Filesystem-path leakage via IPC error messages | ✓ | Source paths logged via `dev_log!` (release no-op); IPC error strings are opaque. |
| Pre-unlock vault path disclosure | ✓ | `vault_status` returns folder leaf only while locked; full path returned only post-unlock. |
| Network filesystem lock unreliability | ✗ | Not detected. NFS / SMB / cloud-sync removes cross-process exclusion guarantee. Known limitation. |
| Memory snooping of live process | ✗ | Master key is `Zeroizing` while idle in `VaultInner`; WAL + metadata plaintext also `Zeroizing` during encrypt/decrypt. Debug-privileged process on the same host can still read. |
| Malicious frontend bundle | ✗ | Out of scope — frontend is part of MediaVault and trusted. |
| Side-channel attacks on AES / Argon2 | ✗ | Out of scope. |

---

## 2. Integrity binding scheme

Three independent AEAD bindings, each defending a different mutation surface against an attacker with filesystem write access but no key.

### 2.1 Blob format (per chunk)

```
AAD = [16-byte header bytes] ‖ [chunk_idx as u64 LE]   // 24 bytes
```

Header tampering, chunk reordering, cross-blob splicing, and truncation-via-header-edit all fail decrypt. There is exactly one on-disk format (`MV2\0` magic). The pre-AAD `MV1\0` v2 format and the pre-chunked single-AEAD legacy format were both removed in the 2026-05-21 follow-up pass — readers refuse anything that doesn't carry the current magic as `Corrupt("blob magic mismatch")`. Detail: [[storage#6-blob-format]].

### 2.2 WAL record format

```
AAD = [offset as u64 LE]   // 8 bytes
```

`offset` is the byte position of the record's length prefix in the file. Moving a record to a different offset, or changing an earlier record's length prefix to point past a later valid record, fails decrypt. There is no empty-AAD fallback: every WAL record must decrypt under its offset AAD. The fallback that used to exist for pre-2026-05-21 records was removed in the follow-up pass — keeping it open meant an attacker with FS write access could plant captured-old WAL bytes as a fresh log and have them replay, silently rolling back a rename / tag edit / restore. The replay path now treats any AAD-decrypt failure as either tampering (first record) or a partial-tail crash (later record).

Implementation: `src-tauri/src/wal.rs` — `aad_for_record(offset)` helper, `append` queries file size before encrypting, `replay_into` reconstructs AAD per record.

### 2.3 Master-key wrap (in `vault.json`)

```
AAD = [memory_kib u32 LE] ‖ [iterations u32 LE] ‖ [parallelism u32 LE] ‖ [salt 16 B]   // 28 bytes
```

Tampering with any KDF parameter or the salt breaks the wrap. Combined with `KdfParams::validate_floor()` — which refuses to derive a key from `memory_kib < 64 MiB`, `iterations < 2`, or `parallelism ∉ [1, 64]` — an attacker who edits `vault.json` to weaken the KDF can no longer have the legitimate user "unlock" under those weakened parameters. The floor catches it before Argon2 runs; the AAD catches it on unwrap. There is no empty-AAD fallback: the legacy path that used to exist for vault.json files written before the KDF binding shipped was removed in the follow-up pass (same rationale as the WAL fallback).

Salt length is strictly validated: `unlock` decodes the base64 salt and requires exactly 16 bytes via `try_into::<[u8; SALT_LEN]>`. An earlier implementation took a slice and silently zero-padded shorter inputs into a 16-byte AAD slot, making the AAD well-defined on the encrypt side but ambiguous on the decrypt side. The strict-length conversion forces a clean `VaultError::Corrupt` on any tampered length.

Implementation: `src-tauri/src/vault.rs` — `master_key_aad(params, salt)` helper, `aead_encrypt_with_aad` / `aead_decrypt_with_aad` in `crypto.rs`. (The no-AAD `aead_encrypt` / `aead_decrypt` wrappers were removed alongside the fallback.)

---

## 3. IPC boundary hardening

### 3.1 Content Security Policy

`src-tauri/tauri.conf.json`:

- `default-src 'self' tauri: http://tauri.localhost`
- `img-src` / `media-src` allow blob, data, the `mediavault://` scheme on both platform variants
- `script-src 'self'` — no inline scripts, no `eval`
- `style-src 'self' 'unsafe-inline'` — Naive UI runtime CSS-in-JS requires it
- `connect-src` limited to IPC + dev HMR (`ws://localhost:1420`, `http://localhost:1420`); no external https origins
- `font-src 'self' data:`

The single biggest leverage gain. Pre-fix `csp: null` meant any frontend XSS could `fetch()` every blob URL and POST plaintext to an attacker domain. Post-fix, the most a successful XSS gets is the ability to call IPC commands the renderer was already allowed to call — and those are individually gated (§3.2–§3.4).

### 3.2 UUID gating on blob/thumb IDs

`get_blob`, `get_thumbnail`, `export_file`, and the `mediavault://` URI scheme handler all reject any ID that doesn't parse as a canonical UUID before reaching `blobs::blob_path`. Without the gate, the function's flat fallback (`dir.join(format!("{id}.enc"))`) would resolve `../../foo` to a path outside the vault.

`blobs::is_uuid_id` is the single source of truth and validates *both* structure and hex content via `uuid::Uuid::parse_str`. An earlier implementation only checked length (36) and dash positions (8/13/18/23) — that gate was bypassable by crafted ids containing path separators (`\` or `/`) in the non-dash positions, which Windows would resolve as directory separators inside `blob_path`. The strict-hex check closes that bypass. The gate is invoked by `dispatch_mv`, `commands::get_blob`, `commands::get_thumbnail`, and `commands::export_file`.

### 3.3 Filename validation + sanitization

Two complementary guards at different layers:

**`metadata::validate_entity_name`** (vault layer, called before any mutation that creates or renames a file/folder) refuses with `VaultError::InvalidName` for:

- Path separators (`/`, `\`), null bytes, traversal segments (`.`, `..`), ASCII control characters (0x00-0x1F, 0x7F)
- Empty / whitespace-only names
- **Trailing `.` or whitespace** — Windows strips these at the FS layer, so `report.docx.` would export and resolve to `report.docx`, surprising the user
- **Windows reserved device stems** with or without extensions — `CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9`. The vault stores them fine but exports to a Windows host hit the device file; `is_win_reserved_component` shares the rules with the host-path validator (§3.5)
- **Unicode bidi controls** — `U+200E`, `U+200F`, `U+202A`-`U+202E`, `U+2066`-`U+2069`. The classic right-to-left override attack: `photo\u{202E}gpj.exe` renders as `photo.exe.jpg` while the real extension is `.exe`. Refusing at the validator means the bad name never reaches the doc
- **Names over `MAX_NAME_BYTES = 255` bytes** — every realistic FS we export to caps at this; longer names error or truncate at the host

Applied in `import_file`, `rename_file`, `create_folder`, `rename_folder`, `restore_file`, `restore_folder`.

**`metadata::sanitize_path_component`** (export layer, called when writing zip entries) mirrors the same rejection set with substitutions: path separators / ASCII controls / bidi controls become `_`; trailing dots and whitespace are trimmed; reserved stems get a `_` suffix (so `CON.txt` exports as `CON_.txt`); names over 255 bytes truncate at a UTF-8 char boundary. Defense in depth for legacy doc state — a pre-validation name in the doc would still export safely.

### 3.4 Trash gating

`purge_file` and `purge_folder` refuse with `VaultError::NotTrashed` unless `entry.deleted_at.is_some()`. The Trash view is the only UI surface that should reach these commands; a stale UI or hostile renderer can't destroy a live file via direct IPC.

### 3.4.1 Existence gating on `export_file`

`vault::export_file` looks up the file id in `metadata.files` UNDER the inner mutex BEFORE calling `File::create(target)`. Without this check, an export request for a UUID-shaped but unknown id would have created an empty file at the renderer-supplied target path and then errored out — a truncate-any-writable-file gadget for a hostile renderer (truncate `<existing-doc>.docx` to 0 bytes by exporting a nonexistent id to it). The check happens inside the same mutex acquisition as the path/key/gen capture so a concurrent `purge_file` can't race past it.

### 3.5 Path safety on user-supplied paths

`commands::validate_user_path` is the gate for every command that accepts a free-form filesystem path (`open_existing_vault`, `prepare_new_vault`, `export_file`, `export_zip`). It rejects:

- Windows reserved device names anywhere in the path (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`), with or without extensions
- Paths inside known system directories: Windows (`C:\Windows`, `C:\Program Files`, `C:\Program Files (x86)`, `C:\ProgramData`), Unix (`/etc`, `/usr`, `/bin`, `/sbin`, `/lib`, `/boot`, `/sys`, `/proc`, `/System`, `/Library`)

**Callers MUST resolve the path before validating.** `commands::resolve_for_validation` canonicalizes the path if it exists (or its parent + leaf if the leaf is a not-yet-created export target), so `..` segments get stripped before the system-dir check runs. The earlier code ran `validate_user_path` on the raw input — that meant a target like `C:\Users\Public\..\..\Windows\Temp\evil.exe` slipped past (its lowercased prefix doesn't start with `c:\windows\`) and the OS resolved it into the blocked dir at `File::create` time. All four call sites now run resolve-before-validate.

Vault paths are also persisted in their canonical form to `app_config.json` so symlinks can't be retargeted between sessions.

### 3.6 Resource limits

- `MAX_IMPORT_BYTES = 8 GiB` — `commands::read_import_source` stats before `fs::read`; OOM-via-huge-source path closed.
- `MAX_PLAUSIBLE_BLOB_BYTES = 64 GiB` — `blobs::validate_blob_total` rejects header-declared `total` values past this ceiling AND past a derived upper bound based on the file's on-disk size, BEFORE either `read_blob` or `read_blob_range` calls `Vec::with_capacity(total)`. Without the cap a tampered `total = u64::MAX` aborts the process via allocation-overflow before any AEAD check could trigger — a DoS reachable to any attacker with FS write access. The chunk-level AAD also catches the tamper at decrypt, but the capacity-overflow abort happens first, hence the upfront check.
- Symlink + special-file rejection on import — `read_import_source` runs `symlink_metadata` first (refuses symlinks before any open) and then `metadata().is_file()` (refuses character/block devices, FIFOs, sockets). Without this, a symlink to `/dev/zero` (or a Windows named pipe) stats as zero size and slips past the 8 GiB cap, then `std::fs::read` blocks forever or fills RAM.
- Path-leak strip — `commands::import_files` and `open_existing_vault` no longer echo source paths in `VaultError::Io` strings; paths go to `dev_log!` (release no-op). `VaultError::AlreadyExists` (raised by `create` when `vault.json` is already present) no longer carries the path either — the canonicalized location goes to `dev_log!` only.

---

## 4. Lock-time invalidation

`VaultState` carries `generation: AtomicU64`. `lock()` bumps it as the final step. Every multi-chunk decrypt path captures the generation at start and checks between chunks; when the counter changes, the next chunk returns `Err(VaultError::Locked)` and the read aborts mid-flight.

**The generation MUST be captured under the inner mutex**, alongside the path + key clone. An earlier implementation loaded the AtomicU64 *after* the mutex released — leaving a TOCTOU window where a concurrent `lock()` could bump the counter between the mutex release and the AtomicU64 load. Thread A would then read the post-lock value as `gen_at_start`, the in-loop check would never trip, and the read would run to completion with the cloned key after the user clicked Lock. The `snapshot_path_key_and_gen` helper captures all three atomically under the same mutex acquisition, eliminating the race. Used by all IPC read paths; `export_zip` does the equivalent inline capture inside its own mutex scope.

**Coverage:** every IPC decrypt path honors lock-time invalidation, not just streaming exports.

- **Streaming exports** (`export_file`, `export_zip`, `write_folder_to_zip`) — capture gen, pass a closure to `stream_blob`'s callback that returns `io::Error::Interrupted` on mismatch.
- **Full-file IPC reads** (`commands::get_blob` → `VaultState::read_blob`, `commands::get_thumbnail` → `read_thumb`) — use `blobs::read_blob_with_check` with a closure that returns `Err(Locked)` on mismatch. The chunk loop in `decrypt_chunked_full` invokes the check between every chunk.
- **Range IPC reads** (URI scheme handler `dispatch_mv` → `VaultState::read_blob_range` / `read_thumb_range`) — use `blobs::read_blob_range_with_check` with the same closure pattern.
- **Snapshot decrypt** (`metadata::load`) does NOT need a check — it runs under the inner mutex during `unlock`, so no concurrent `lock()` can race it. Uses the simpler `read_blob` no-check entry point.

There is intentionally no no-check wrapper for `read_blob_range` — every production caller is the URI handler, which must honor lock semantics, and forcing the explicit `_with_check` choice at every call site keeps the safety property visible.

The cloned master key in the read's stack remains valid AES material, but the generation check is what stops it from being used after the user clicks Lock. The worst-case post-lock leak window is now one chunk (~4 MiB, ~10 ms decrypt on AES-NI) per in-flight read — independent of the file's total size.

`Zeroizing` wraps:
- `master_key` in `VaultInner` (already)
- WAL plaintext: encrypt input + decrypt output (added)
- Metadata snapshot plaintext: serialize input + decrypt output (added)

So sensitive cleartext doesn't linger in the heap allocator after the relevant function returns.

---

## 5. What this design does NOT defend against

1. **A successful frontend XSS** — limited by CSP (§3.1) and per-command gates, but if the renderer is compromised it can still call any IPC the legitimate UI calls. The blobs it reads back are decrypted; CSP keeps them from being POSTed to an external origin, but a local exfiltration channel (e.g. writing to a known filesystem location via `export_*`) is harder to fully close.

2. **An attacker with the password** — out of scope by definition.

3. **An attacker who can execute code as the user** — memory snooping defeats `Zeroizing`. Outside MediaVault's threat model.

4. **Whole-blob deletion or whole-file truncation** — fails at read time as `IoError`, not silently. Observable, but not authenticated.

5. **`read_blob_size`'s unverified header `total`** — cosmetic only. Chunk-level AAD catches any actual decryption attempt; the inconsistency window is "Content-Length wrong while content auth-fails." Verifying would cost a chunk-0 decrypt per Range request (~5–10 ms) and was judged not worth the throughput hit. See [[storage#13-known-limitations]].

6. **Network filesystems** — `vault.lock` exclusion is unreliable on NFS / SMB / cloud-sync folders. Not detected or warned about.

---

## 6. Test coverage

Property-based safety tests live alongside their modules. **191 tests passing** as of 2026-05-21 after the second MED batch (179 → 181 from M1+M8 regressions, → 183 from M2 lock-abort regressions on both read paths, → 191 from M7 covering Windows reserved stems, trailing dot/space, bidi controls, length cap, and the sanitize transforms). Highlights:

- `crypto::tests` — KDF floor edge cases, AAD-bound encrypt/decrypt roundtrip, tamper detection. (No more legacy-compatibility tests; the no-AAD wrappers are gone.)
- `blobs::tests` — UUID gate accepts canonical / rejects path-traversal strings / accepts uppercase hex / rejects crafted 36-char strings with non-hex characters. (No more v2 / migration / flat-to-bucketed tests.)
- `metadata::tests` — `validate_entity_name` across empty, whitespace, `.`, `..`, `/`, `\`, null, control chars, unicode, high-ASCII; `sanitize_path_component` across separators, controls, only-dots, traversal strings, unicode preservation. (No more `fixup_extensions` test.)
- `wal::tests` — record swap detection, length-prefix tampering at offset 0 (Corrupt, not silent truncation), two identical mutations produce different ciphertext (AAD-distinct), planted empty-AAD record at offset 0 is rejected as Corrupt (regression for the dropped fallback).
- `vault::tests` — KDF floor enforcement at unlock, salt-tamper detection via master-key AAD, planted empty-AAD master-key wrap rejected as InvalidPassword (regression for the dropped fallback), round-trip after create, generation counter bumps on lock + stable across reads + per-instance, purge live-file rejection, purge folder cascade respects subtree boundary, restore→purge round trip, traversal-name rejection at every entry point.
- `commands::tests` — `is_win_reserved_component` across device names + extensions + safe look-alikes, `looks_like_system_path` per-OS, `validate_user_path` composite gate, `resolve_for_validation` resolves existing-path / via-parent-for-nonexistent-leaf, documented bypass test for un-resolved traversal into system dir.

None describe Vue component behavior — frontend tests were judged low-value for a solo-developer Tauri app and the vitest setup was reverted (see [[#7-decisions-not-taken]]).

---

## 7. Decisions not taken

- **Frontend test infrastructure**: vitest + @vue/test-utils + happy-dom briefly installed for store + component tests, then removed. The `useGalleryViewStore` per-vault namespacing logic is the only piece with meaningful branching; everything else (`NameConflictDialog` cancel-all wiring, `Lightbox` stale-file watcher) is testing Vue reactivity / Naive UI event routing more than MediaVault behavior. Cost (3 deps + config + brittle DOM selectors) > value for a solo-dev desktop app. Smoke-test in the running app is the verification path.

- **`read_blob_size` header verification**: would decrypt chunk 0 to validate `total`. Costs ~5–10 ms per Range request; protects only against cosmetic Content-Length inconsistency since chunk-level AAD already catches real tampering. Skipped.

## 7.1 Decisions reversed (2026-05-21 follow-up)

The first audit pass kept legacy-format fallbacks on the grounds that "vaults written before this pass need to upgrade transparently." The follow-up pass deleted all of them after realising the codebase has never shipped a vault using any of those formats:

- **WAL empty-AAD fallback** — deleted. Replay now requires offset-AAD for every record.
- **Master-key wrap empty-AAD fallback** — deleted. Unwrap now requires the KDF-block AAD.
- **v2 blob format** (`MV1\0`) — deleted, along with `migrate_legacy_blobs` and its Tauri command.
- **Legacy single-AEAD blob format** (no magic) — deleted along with `decrypt_legacy`.
- **Flat→bucketed blob migration** — deleted along with `migrate_flat_to_bucketed`; unlock no longer scans for unmigrated layouts.
- **`MetadataDoc::fixup_extensions`** — deleted along with its unlock-time call. The `extension` field is now solely populated by import + rename code paths.
- **`aead_encrypt` / `aead_decrypt` no-AAD wrappers** in `crypto.rs` — deleted. Every encrypt path now binds something meaningful into the AAD (KDF block, header || chunk_idx, byte offset).

Net effect: ~370 lines deleted. Every defense gets simpler (no fallback to forget about), faster unlocks (three migration passes removed), and the threat surface shrinks (an attacker can no longer plant captured-old bytes and have them accepted via a "this looks legacy" path).

---

## 8. Open questions

- Password change / key rotation — would re-derive password key, re-wrap master key under new AAD (current KDF block), invalidate old wrap. Currently unimplemented.
- Network-filesystem detection — flag vaults on NFS / SMB / cloud-sync folders so the user knows the cross-process lock is advisory only.
- Frontend XSS local-exfiltration channels — even with CSP locked down, a compromised renderer can still call `export_*` to write decrypted blobs to disk. Could be mitigated by requiring a dialog-plugin token instead of free-form target strings.

---

## 9. File-level reference for the audit

| File | What changed |
|------|--------------|
| `src-tauri/tauri.conf.json` | CSP from `null` to strict allowlist (§3.1) |
| `src-tauri/capabilities/default.json` | Removed unused `shell:default` capability |
| `src-tauri/src/crypto.rs` | `KdfParams::validate_floor`, `aead_*_with_aad` variants, tests. Follow-up: deleted no-AAD `aead_encrypt` / `aead_decrypt` wrappers |
| `src-tauri/src/vault.rs` | KDF floor + AAD wrap, generation counter, `validate_entity_name` plumbed into mutations, purge gating, `cleanup_tmp_files` tightened, pre-unlock path truncation. Follow-up: dropped empty-AAD master-key wrap fallback; gen counter capture moved INSIDE the mutex for `export_file`/`export_zip` (closes the TOCTOU race); removed `migrate_legacy_blobs` method + unlock-time `migrate_flat_to_bucketed` + `fixup_extensions` calls. MED batch 1: `SALT_LEN` const + `master_key_aad` now takes `&[u8; SALT_LEN]`; `unlock` does `salt_vec.try_into()` for strict-length check; `AlreadyExists` raised without path payload; `export_file` verifies id is in `metadata.files` under the same mutex acquisition that captures path/key/gen — before `File::create(target)`. MED batch 2: `snapshot_path_key_and_gen` helper + `lock_abort_check` builder; `read_blob`, `read_thumb`, `read_blob_range`, `read_thumb_range` now all route through the `_with_check` variants in `blobs.rs` with a closure that returns `Err(Locked)` on gen mismatch. |
| `src-tauri/src/wal.rs` | Offset-bound AAD + legacy fallback, `Zeroizing` plaintext, tests. Follow-up: deleted the empty-AAD fallback branch entirely; planted empty-AAD records now reject as Corrupt |
| `src-tauri/src/metadata.rs` | `validate_entity_name`, `sanitize_path_component`, `Zeroizing` plaintext in save/load, tests. Follow-up: deleted `MetadataDoc::fixup_extensions` (no legacy snapshots to back-fill). MED batch 2: `MAX_NAME_BYTES = 255` const, `WIN_RESERVED_STEMS` + `is_win_reserved_component` promoted from `commands.rs` (now shared with the host-path validator), `BIDI_CONTROLS` set + `is_bidi_control` helper, `is_ascii_control` extracted. `validate_entity_name` now rejects reserved stems, trailing dot / whitespace, bidi controls, and names over 255 bytes; `sanitize_path_component` mirrors with substitutions (bidi → `_`, trailing trim, reserved-stem `_` suffix, UTF-8-boundary-safe truncation). |
| `src-tauri/src/blobs.rs` | `is_uuid_id` exported, traversal-string tests. Follow-up: tightened `is_uuid_id` to require hex content via `Uuid::parse_str` (closes crafted-id bypass); deleted `BlobFormat::V2`, `MAGIC_V2`, `decrypt_legacy`, all v2 read branches, `migrate_v2_blobs_in_dir`, `migrate_one_v2_blob`, `MigrateStats`, `migrate_flat_to_bucketed`, `MigrateLayoutStats`, and the eight tests exercising those paths. MED batch 1: `MAX_PLAUSIBLE_BLOB_BYTES = 64 GiB` + `validate_blob_total(total, chunk_size, file_size)` helper called by both `read_blob` (via `decrypt_chunked_full`) and `read_blob_range` BEFORE `Vec::with_capacity` — header tamper to `u64::MAX` no longer crashes the process. MED batch 2: `ChunkCheck` type alias + `noop_check` function; new `read_blob_with_check` and `read_blob_range_with_check` variants invoke the callback between chunks so the IPC paths can abort on gen mismatch; `decrypt_chunked_full` gained the same `check` parameter. The bare `read_blob_range` wrapper was deleted — every production caller is the URI handler and must honor lock semantics. |
| `src-tauri/src/commands.rs` | `is_uuid_id` gate on `get_blob`/`get_thumbnail`, `validate_user_path` (Windows reserved + system-dir), `read_import_source` with 8 GiB cap, path-leak strip from errors, canonicalize on `open_existing_vault` / `prepare_new_vault`, parent-exists checks on `export_*`, tests. Follow-up: added `is_uuid_id` gate on `export_file`; new `resolve_for_validation` helper called BEFORE `validate_user_path` in all four call sites (closes the `..`-traversal bypass); deleted the `migrate_legacy_blobs` command + its import of `MigrateStats`. MED batch 1: `read_import_source` now does `symlink_metadata` no-follow check first (rejects symlinks) then `meta.is_file()` (rejects devices/FIFOs/sockets). MED batch 2: `WIN_RESERVED_STEMS` + `is_win_reserved_component` moved out to `metadata.rs` (shared with the entity-name validator); `commands.rs` imports the helper instead of duplicating it. |
| `src-tauri/src/lib.rs` | `parse_range` overflow now `saturating_add`. Follow-up: removed `migrate_legacy_blobs` from the invoke_handler registration |
| `src-tauri/src/error.rs` | `NotTrashed`, `InvalidName` variants + codes. MED batch: `AlreadyExists` dropped its `String` payload (path-leak fix); display string is now generic ("vault already exists in the selected folder"). |
| `src/lib/vaultUrl.ts` | (no change — URL-encoding was already in place) |
| `src/modules/vault/components/Lightbox.vue` | Zoom + pan, background-close removed (pre-audit). MED batch: window-level Esc handler skips when a Naive modal is mounted on top (avoids double-firing with NameConflictDialog). |
| `src/modules/vault/components/NameConflictDialog.vue` | `cancel-all` now on `@close` only, not `@update:show` |
| `src/modules/vault/stores/useGalleryViewStore.ts` | Per-vault localStorage namespacing, hydrate on unlock, reset on lock |
| `src/modules/vault/stores/useSearchStore.ts` | MED batch: new `scrubTagIds(Set<string>)` and `scrubFolderIds(Set<string>)` so an active search filter doesn't keep matching against deleted ids. |
| `src/modules/vault/stores/useTagsStore.ts` | MED batch: `deleteGroup` and `deleteTag` call `useSearchStore().scrubTagIds` alongside the files-store scrub. |
| `src/modules/vault/stores/useFoldersStore.ts` | MED batch: `dropMany` is now the single drop-from-local path (called by `purgeFolder` and `useTrashActions.emptyTrash`) and calls `useSearchStore().scrubFolderIds`. |
| `src/modules/core/stores/useVaultStore.ts` | MED batch: `lock()` sets `isUnlocked = false` unconditionally after `vaultApi.lock()` succeeds; `refreshStatus()` is in its own try/catch so a missed refresh doesn't leave the UI half-locked. |
| `src/modules/vault/pages/GalleryPage.vue` | Lightbox-stale watcher, import-batch serialization, drag-probe `console.log`s removed. MED batch: drag-drop listener registration now guarded by an `isUnmounted` flag so navigating during the async mount doesn't leave a listener on a dead component; `anyModalOpen()` includes `conflictDialogShow` so Delete/Ctrl+A/F2 don't leak through to the grid. |
| `src/modules/vault/pages/SearchPage.vue` | Lightbox-stale watcher |
| `src/modules/vault/pages/TrashPage.vue`, `TagsPage.vue`, `unlock/pages/Setup*.vue`, `unlock/components/SetupForm.vue`, `components/PropertiesSidebar.vue` | Em-dashes stripped from user-facing strings |
