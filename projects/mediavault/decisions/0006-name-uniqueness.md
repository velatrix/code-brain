---
type: adr
title: Per-scope name uniqueness with case-insensitive matching
created: 2026-05-20
updated: 2026-05-20
decision-date: 2026-05-20
status: accepted
tags: [adr, validation, ux, storage]
---

# Per-scope name uniqueness with case-insensitive matching

## Status
`accepted`

## Context

Before this change, MediaVault allowed unlimited duplicate names — two `vacation.jpg` files could live in the same folder, two `Photos` folders could share the same parent, two `Mood` tag groups could coexist. The pain surfaced concretely:

- **ZIP export**. A multi-file export with same-name siblings produces a ZIP whose entries collide on extract.
- **Cross-platform portability**. A vault with `Vacation.jpg` and `vacation.jpg` works on Linux (case-sensitive FS) and breaks when extracted on Windows or macOS (case-insensitive FS).
- **User confusion**. Two identically-named tiles in the grid are indistinguishable without opening properties.

The user is about to put real content into the vault and asked for validation rules before that happens.

## Decision

Enforce name uniqueness on every live entity, scoped to its natural sibling set, **case-insensitive everywhere**:

| Entity | Uniqueness scope |
|--------|------------------|
| File | siblings within the same `folder_id` |
| Folder | siblings within the same `parent_id` |
| Tag | siblings within the same `group_id` |
| Tag group | global (across the whole vault) |

Trashed records (`deleted_at.is_some()`) are excluded from the check. They're invisible to live UI and don't participate in exports, so they can shadow live names without conflict.

### Backend (source of truth)

`VaultError::NameCollision { kind: String, name: String }` is returned by every mutation that creates or renames an entity into a colliding name. The error maps to AppError `{ code: "NAME_COLLISION", message }` on the IPC boundary.

Four helpers on `MetadataDoc`:

```rust
file_name_collides_in_folder(name, folder_id, exclude_id)
folder_name_collides_in_parent(name, parent_id, exclude_id)
tag_name_collides_in_group(name, group_id, exclude_id)
tag_group_name_collides(name, exclude_id)
```

All compare `name.to_lowercase()` against `existing.name.to_lowercase()`. `exclude_id` lets a rename re-validate against siblings without colliding with itself.

Enforcement sites in `vault.rs`:
- `import_file` — checks before writing any blob, so a collision costs nothing.
- `rename_file` — checks against the file's current folder, excluding itself.
- `restore_file` — checks against the target folder (live siblings can have appeared while the file was trashed).
- `create_folder` — checks against parent siblings.
- `rename_folder` — checks excluding self.
- `restore_folder` — checks against parent siblings.
- `create_tag` — checks against the target group.
- `update_tag` — checks when `name` is being changed, against current group, excluding self.
- `create_tag_group` — checks globally.
- `rename_tag_group` — checks globally, excluding self.

### Restore-collision invariant

Without uniqueness checks on restore, the live-only invariant would be defeated: trash `photo.jpg`, import a new `photo.jpg` (allowed because the trashed one doesn't count), then restore the old one. Result: two live `photo.jpg`s. The restore-time check makes this case impossible — restore fails with `NameCollision`, surfaced to the user as a toast for now. Future enhancement: dialog with Rename / Cancel.

### Frontend: import collision flow

`NameConflictDialog` opens one conflict at a time. Three actions:

- **Skip** — drop this file from the batch.
- **Keep Both** — frontend computes a free name via `findFreeName` (Windows-Explorer ladder: `photo.jpg` → `photo (2).jpg` → `photo (3).jpg`, increments from existing `(n)` suffixes), then imports under that override.
- **Replace** — frontend trashes the existing file, imports the new one fresh, optionally re-tags the new entry with the old file's `tag_ids`. Old entry stays recoverable from Trash.

Two checkboxes:

- **Keep tags from the existing file** (default ON, shown only when the existing file has tags). Applies only to Replace. New file inherits the trashed file's `tag_ids` via a follow-up `set_file_tags` call.
- **Apply to all N remaining conflicts** (shown only when more conflicts follow). Captures the choice including keep-tags and reuses it for the rest of the batch without re-prompting.

Closing the dialog via the X aborts the rest of the batch; already-imported items stay, remaining queued items don't import.

### Frontend: rename + create dialogs

Each name-input modal accepts an `error: string | null` prop and renders it via `<NFormItem :validation-status="'error'" :feedback="error">`. Primary button disables while `error` is non-null.

Parent state owns the error ref and:

1. Watches the input. As the user types, recomputes the error against the store's live entities (client-side pre-validation, instant feedback).
2. On submit, if a backend `NAME_COLLISION` slips through (race with another action, store stale), sets the error from the backend message and keeps the modal open.

Covered modals: `RenameFileModal`, `RenameFolderModal`, `CreateFolderModal`, `CreateTagGroupModal`, `RenameTagGroupModal`, `TagEditModal`. Inline tag-creation in `PropertiesSidebar` and `TagsPage` (no modal) surfaces a specific toast instead.

### Tauri command signature change

`import_files` gained an optional `name_overrides: Option<Vec<Option<String>>>` parameter. When present, must match `paths` length; `Some(name)` at index `i` forces that file to be imported under the given name instead of the path-derived one. Keep-Both uses this with a single-path call to land the renamed alias without hitting the backend collision check.

## Consequences

- **Positive — invariant**: no two live files in one folder, two live folders under one parent, two live tags in one group, or two tag groups can share a name (case-insensitive). The invariant survives crash recovery (collision check runs before WAL append, so a colliding mutation never reaches the WAL).
- **Positive — ZIP export safety**: paired with the existing path-preserving ZIP export, name collisions inside a folder are impossible, so extraction can't lose files to overwrite.
- **Positive — UX clarity**: the user can always tell two tiles/folders/tags apart by name. Replace semantics are explicit (existing → trash, new takes the slot) and recoverable.
- **Positive — backend rejects defensively**: the frontend's client-side pre-check is for UX speed, not correctness. A stale UI or future automation can't bypass the rule.
- **Negative — single-folder duplicates can no longer happen**, even when the user explicitly wants them. The Keep-Both path mitigates by auto-suffixing.
- **Negative — restore can now fail**. A path that used to always succeed (`restore_file`, `restore_folder`) now has a `NameCollision` failure mode. Surface UX is a toast; not great. Acceptable for v1 because the case is rare (user has to deliberately trash + reimport + restore).
- **Neutral — case folding choice**: lowercase via `str::to_lowercase()` (Unicode-aware). Not strictly locale-correct for every script (Turkish dotless-i, etc.), but it matches what NTFS and APFS will see at export time, which is what actually matters.

## Alternatives considered

- **Case-sensitive matching**. Rejected. `Photo.jpg` and `photo.jpg` would coexist in the vault but collide on Windows/macOS export, defeating the main reason we added the rule.
- **Auto-suffix on import without prompting** (Finder/Explorer copy behavior). Rejected. Silent renames during a bulk import can leave the user confused about what got renamed and why. The dialog adds one click per conflict but makes the operation transparent.
- **In-place Replace** (same UUID, blob rewritten, tags preserved automatically). Rejected. More complex (new mutation variant for blob-swap, more crash-recovery states), and the trash-and-import model gives the user undo for free via the Trash view. Tag carry-over via opt-in checkbox covers the "I wanted the same tags" case explicitly.
- **Per-vault uniqueness for files (global, not per-folder)**. Rejected. Unnatural — a media vault wants `cover.jpg` in many albums.
- **Tag uniqueness global (across all groups)**. Rejected. Same tag name in different groups is a legitimate organizing pattern (`/Mood/Red` and `/Subject/Red`).
- **No restore-time collision check**, just trust the prior invariant. Rejected. The trashed-then-reimported sequence is a real path that would silently violate live-uniqueness; restore-time check closes the gap.
- **Backend-only validation, no frontend pre-check**. Rejected. Round-trip latency for every keystroke would be wasteful; pre-check against the store is instant and the backend stays the source of truth.

## References

- [[../design/storage]] §4.3 — live mutation flow that every uniqueness-enforcing path follows.
- [[../design/storage]] §7 — Mutation variants the check sits in front of.
- [[../design/view-settings]] — gallery view state; not directly related but the same module's UX surface.
- [[0005-recycle-bin-soft-delete]] — defines `deleted_at` and the live-vs-trashed split that the uniqueness scope relies on.
- `src-tauri/src/metadata.rs` — `MetadataDoc::*_collides_*` helpers + `extract_extension` (used by the related `extension` field on `FileEntry`).
- `src-tauri/src/vault.rs` — enforcement sites.
- `src-tauri/src/error.rs` — `VaultError::NameCollision` + `AppError` mapping.
- `src/modules/vault/components/NameConflictDialog.vue` — import-collision modal.
- `src/modules/vault/utils/fileName.ts` — `findFreeName`, `basenameFromPath`.
- `src/modules/vault/composables/useFileActions.ts` — rename-file inline error pattern (template for other modals).
