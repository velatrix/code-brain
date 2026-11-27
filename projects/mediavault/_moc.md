---
type: project
title: MediaVault
created: 2026-05-18
updated: 2026-05-21
status: active
tags: [project, encryption, tauri, rust, vue]
---

# MediaVault

## Goal
Personal encrypted media vault — a Tauri 2 desktop app that holds the user's photos, videos, and other media in an at-rest-encrypted folder on disk. Open with a password, browse / play / tag / organize, lock to clear the key from RAM. Backend in Rust, frontend in Vue 3 + Naive UI (see [[frontend-app-shell]] for the UI stack).

## Status
Stable. Storage layer hardened over a single multi-pass audit (2026-05-18) — WAL added, blob format upgraded to AEAD-with-AAD, full fsync discipline, cross-process file lock, streaming exports. Blob storage bucketed by UUID prefix (2026-05-20) to keep Windows File Explorer responsive at scale. Recycle-bin via soft delete (2026-05-20) — files + folders get `deleted_at`; trashed blobs stay on disk until a manual purge in the new Trash view. Tags/groups stay destructive (their bindings on files are preserved through a file's trash trip automatically). Frontend search shipped (2026-05-20) — quick search from the header + an advanced popover with per-tag-group filters, Pinia-only state that resets on lock. Sort + view-settings shipped (2026-05-20) — per-page NSelect (imported/name/mime/extension/size) + direction toggle + tile-size dropdown, all persisted in `useGalleryViewStore`; gear menu adds non-persistent Show Flat that recursively merges descendant files. `FileEntry` gained a stored, normalised `extension` field that the backend keeps in sync on import + rename. Name-uniqueness validation shipped (2026-05-20) — case-insensitive per-folder/parent/group/global rules enforced on every mutation that creates or renames; frontend `NameConflictDialog` (Replace / Skip / Keep Both + Apply to all + optional tag transfer) for import collisions, inline NFormItem errors in every rename/create modal. Image lightbox got wheel-zoom + drag-pan and dropped background-click-close (2026-05-20). Security audit pass (2026-05-21) — full canonical reference at [[design/security]]: CSP, KDF param floor + AAD-bound master-key wrap, WAL records position-bound via AAD, name validation + zip-export sanitization, UUID gate on `get_blob`/`get_thumbnail`, purge gating on `deleted_at`, generation counter that aborts streaming exports on lock, Windows-reserved-name + system-dir refusal on user paths, 8 GiB import cap, pre-unlock path-disclosure trimmed, `Zeroizing` for WAL/metadata plaintext. Follow-up cleanup same day (2026-05-21) — closed the four remaining HIGH findings the same-day second audit surfaced (strict-hex `is_uuid_id` + `export_file` gate; resolve-before-validate path safety; gen-counter race captured inside mutex; WAL legacy AAD fallback deleted) AND ripped out every legacy / backward-compat code path for formats this codebase has never shipped: empty-AAD WAL fallback, empty-AAD master-key wrap fallback, `BlobFormat::V2` + `decrypt_legacy` + `migrate_v2_blobs_in_dir` + `migrate_legacy_blobs` command, `migrate_flat_to_bucketed`, `MetadataDoc::fixup_extensions`, and the no-AAD `aead_encrypt` / `aead_decrypt` wrappers. ~370 lines deleted; 190 → 179 tests (12 legacy tests removed, 3 regression tests added).

## Map
- Storage architecture (master reference): [[design/storage]]
- Security (threat model, audit posture): [[design/security]]
- Search architecture: [[design/search]]
- Gallery view settings (sort, tile size, show flat): [[design/view-settings]]
- Decisions:
  - [[decisions/0001-wal-instead-of-rewriting-snapshot]]
  - [[decisions/0002-aad-binding-blob-v3]]
  - [[decisions/0003-cross-process-vault-lock]]
  - [[decisions/0004-bucketed-blob-layout]]
  - [[decisions/0005-recycle-bin-soft-delete]]
  - [[decisions/0006-name-uniqueness]]

## Repository
`F:\Projects\MediaVault`
- `src/` — Vue 3 frontend (see [[frontend-app-shell]] guide)
- `src-tauri/src/` — Rust backend, the focus of [[design/storage]]

## Key entities & concepts
- [[design/storage|MetadataDoc]] — the in-memory representation of files, folders, tags, tag groups
- [[design/storage#mutation-reference|Mutation enum]] — every state change goes through this
- [[design/storage#blob-format-v3|Blob format v3]] — AEAD-with-AAD chunked encrypted file format
- [[design/storage#wal-format|metadata.wal]] — append-only mutation log

## Open questions
- Password change / key rotation is unimplemented.
- No mechanism to detect if a vault folder lives on a network share where advisory file locks aren't reliable.
- Restore-collision UX is a generic toast; an upgraded Rename / Cancel dialog would be friendlier.
- Disabling the WebView's native right-click menu is a one-line JS injection but not wired yet (the user wants it before shipping production builds).
- Frontend XSS local-exfiltration channel via `export_*` — CSP blocks remote exfil but a compromised renderer could still write decrypted blobs to disk. Tightening would require a dialog-plugin token instead of free-form target strings.

## Milestones
- [x] WAL replace rewrite-everything snapshot writes
- [x] Atomic update_tag (single mutation for combined name+color)
- [x] Full fsync discipline across all persistent writes
- [x] Cross-process file locking (`vault.lock` + fs4)
- [x] AAD-bound blob format (v3) — chunk reordering / header tampering caught
- [x] Streaming exports — peak RAM bounded at one chunk regardless of file size
- [x] Blob storage bucketed by UUID prefix
- [x] Recycle bin (soft delete + per-item restore + manual purge)
- [x] Search (quick from header + advanced popover, per-tag-group filters, store-only state)
- [x] Sort + view settings (sortBy/sortDir + tile size persistent, Show Flat non-persistent)
- [x] Name uniqueness validation (per-folder/parent/group/global, case-insensitive, dialog + inline errors)
- [x] Image lightbox zoom + pan, background-click-close removed
- [x] Security audit pass — CSP, AAD-bound master-key wrap + KDF floor, WAL position binding, name validation + zip sanitization, UUID gate on blob/thumb IPC, purge gating, lock-time export invalidation, system-path refusal, import RAM cap, path-leak strip, pre-unlock disclosure trim, `Zeroizing` for WAL/metadata plaintext (60 new Rust tests, 190 total)
- [x] Second-pass audit + legacy-format rip (2026-05-21) — strict-hex `is_uuid_id` + `export_file` gate; `resolve_for_validation` before `validate_user_path` at all 4 call sites; gen counter capture moved inside the mutex; deleted empty-AAD WAL fallback, empty-AAD master-key wrap fallback, `BlobFormat::V2`, `decrypt_legacy`, `migrate_v2_blobs_in_dir`, `migrate_legacy_blobs` command, `migrate_flat_to_bucketed`, `fixup_extensions`, and the no-AAD `aead_encrypt`/`aead_decrypt` wrappers. ~370 lines deleted; 179 Rust tests pass.
- [x] MED batch 1 (2026-05-21) — 10 of the 19 audit MEDs landed: blob header `total` capped against on-disk size BEFORE allocating (M1); salt length validated as exactly 16 bytes (M8); lock state desync fixed so the local `isUnlocked` flips immediately after a successful backend lock (M12); drag-drop listener leak when navigating mid-mount closed via `isUnmounted` flag (M13); `useSearchStore` gains `scrubTagIds`/`scrubFolderIds`, called from every tag-group/tag/folder deletion path so an active search doesn't silently empty against dead ids (M14); Lightbox Esc and GalleryPage hotkeys skip when a Naive modal is mounted on top (M15+M16); `VaultError::AlreadyExists` no longer carries the path (M17); `read_import_source` rejects symlinks + non-regular files (M18); `export_file` verifies the file id exists in metadata BEFORE creating the target file (M19, closes the truncate-any-file-via-XSS gadget). 181 Rust tests pass.
- [x] MED batch 2 (2026-05-21) — M2 and M7. M2: every multi-chunk IPC decrypt path (`read_blob`, `read_thumb`, `read_blob_range`, `read_thumb_range`) now honors lock-time invalidation. New `blobs::ChunkCheck` callback type + `read_blob_with_check` / `read_blob_range_with_check` variants invoke the callback between chunks; `VaultState` builds a closure returning `Err(Locked)` on gen mismatch via `lock_abort_check`. The bare `read_blob_range` wrapper was deleted — every production caller is the URI handler and must honor lock semantics. M7: `validate_entity_name` and `sanitize_path_component` extended to cover Windows reserved device stems (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9` with/without extensions), trailing dot or whitespace, Unicode bidi controls (`U+200E`, `U+200F`, `U+202A`-`U+202E`, `U+2066`-`U+2069` — closes the right-to-left override extension-spoof), and a 255-byte length cap. `is_win_reserved_component` moved from `commands.rs` to `metadata.rs` and is now shared with the host-path validator. 191 Rust tests pass.
- [ ] Password change / key rotation
- [ ] Trash retention policy (auto-purge after N days) — deferred, see ADR-0005
- [ ] Disable native context menu (one-line JS or `tauri-plugin-prevent-default`)
- [ ] Network-filesystem detection + warning when vault folder is on NFS / SMB / cloud-sync (advisory lock unreliable)
