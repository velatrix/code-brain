---
type: adr
title: Recycle bin via soft delete (files + folders)
created: 2026-05-20
updated: 2026-05-20
decision-date: 2026-05-20
status: accepted
tags: [adr, storage, ux, trash, recycle]
---

# Recycle bin via soft delete (files + folders)

## Status
`accepted`

## Context

Until this change, every user-facing delete in MediaVault was permanent:

- `Mutation::DeleteFile` removed the `FileEntry` from `doc.files`, then `delete_blob` removed the encrypted blob + thumbnail from disk.
- `Mutation::DeleteFolder` cascaded the same destruction over a folder's subtree (folders + files + blobs + thumbs).
- `Mutation::DeleteTag` / `Mutation::DeleteTagGroup` removed the tag/group and scrubbed bindings from every file's `tag_ids`.

A single misclick on a folder full of irreplaceable photos was unrecoverable. The only safety net was the confirmation dialog. As the user is about to start putting real content in the vault, the absence of any undo for files/folders became blocking: "we can't lose data when it's deleted."

The vault has no important data yet, so the change can be a clean cut — no migration path for old schema or old WAL mutations is required.

## Decision

Soft-delete **files and folders only** via a single new field `deleted_at: Option<u64>` (unix seconds; `None` = live). Trashed items stay in the metadata document; blobs stay on disk; all live UI views filter by `deleted_at.is_none()`.

A dedicated Trash view exposes everything with `deleted_at.is_some()` for restore or permanent delete.

**Tags and tag groups stay destructive.** They are not trashable; `Delete*` continues to remove them in one step and scrub bindings from files. See [Why tags and groups stay destructive](#why-tags-and-groups-stay-destructive) below.

### Schema delta

```rust
pub struct FileEntry { ..., #[serde(default)] pub deleted_at: Option<u64> }
pub struct Folder    { ..., #[serde(default)] pub deleted_at: Option<u64> }
// Tag and TagGroup unchanged.
```

No `trashed_via` grouping field, no separate trash collection, no per-record original-path snapshot. The single timestamp carries enough information: it marks the item as not live, sorts the trash view by recency, and is the only state needed for restore (just clear it).

### Mutation churn

The existing `DeleteFile` / `DeleteFolder` mutations are renamed to `PurgeFile` / `PurgeFolder` with identical apply semantics. They are now reachable only from the Trash view. `DeleteTag` / `DeleteTagGroup` keep their names and original destructive semantics.

Five new variants are added:

```rust
TrashFile     { id: String, deleted_at: u64 }
TrashFolder   { id: String, deleted_at: u64 }   // cascades; descendants get same ts

RestoreFile   { id: String, target_folder_id: Option<String> }
RestoreFolder { id: String }

EmptyTrash                                       // purges every file + folder with deleted_at.is_some()
```

`RestoreFile` carries `target_folder_id` so the frontend can answer the "what if my parent is also trashed?" question (see [Per-item restore semantics](#per-item-restore-semantics)) by either restoring under the original parent, an explicitly-restored ancestor, or `None` (root) — all expressible with one mutation parameter.

### Cascade behaviour

- **TrashFolder**: BFS the subtree (same algorithm as the old `DeleteFolder`), stamp `deleted_at` on every descendant folder + every file with `folder_id` in that subtree. Single WAL record (just `{ id, deleted_at }`); apply recomputes the subtree on replay. Items already trashed keep their existing timestamp — re-stamping is a no-op. Idempotent across crashed-compaction replay.
- **Single-item trash**: stamp that one record. No cascade.

`RestoreFolder` does **not** cascade — only the targeted folder is restored. Per-item restorability (chosen explicitly; see Alternatives) means children are listed separately in the Trash view and restored independently.

### Tag bindings on trashed files

A file's `tag_ids` array is **never touched** by trash. When a file is moved to trash, its tag bindings stay intact in the metadata. When the file is restored, every tag chip it had reappears automatically — no extra plumbing needed.

This is the actual "keep tags through deletion" property the user asked for. Trash is the wrapper that makes it work, but the work happens by simply not destroying the bindings on trash.

### Why tags and groups stay destructive

The thing the user wants protected is the blob content (photos / videos) and the folder structure that organises it. Tag taxonomy is reconstructable — if a tag is deleted by mistake, recreating it costs seconds. The blob is irreplaceable; the photo is not.

Trash for tags/groups would have meant:

- A `deleted_at` field on every tag and tag group.
- Trash-view tabs / sections to surface trashed tags.
- Restore semantics for tag membership.
- More mutation variants, more code paths, more UI surface.

None of that buys real protection — there is no analogue of "I just lost my wedding video" for tags. Keeping the destructive `DeleteTag` / `DeleteTagGroup` is simpler and matches their actual data-loss stakes.

### Per-item restore semantics

When the user restores a file whose original parent folder is still trashed, the frontend prompts:

> Parent folder is still in Trash. Restore the parent chain too, or restore just this file at the root?

This is option (i) from the design discussion — auto-restoring ancestors silently would surprise the user when they only wanted one specific file back; force-restoring to root silently would mislocate the file. One extra click per cross-trash restore is the cost; the upside is the user always knows where the file lands.

Implementation:

- "Restore parent chain": frontend emits `RestoreFolder` for each trashed ancestor in root-down order, then `RestoreFile { id, target_folder_id: <original parent id> }`.
- "Restore to root": frontend emits `RestoreFile { id, target_folder_id: None }`.

For bulk restore (multi-select in the Trash view), the frontend sorts the selection so folders come before files, then processes sequentially — by the time a file is restored, its requested parent already exists. If a file's chain hits a trashed parent mid-batch, the dialog opens and the batch resumes after the user picks.

### Default action

Every existing "Delete" affordance on files/folders (gallery context menu, keyboard `Delete`, properties sidebar) now triggers the corresponding **Trash** action. Confirm wording shifts from "This cannot be undone" → "Move to Trash. You can restore from the Trash view." A purge in the Trash view gets its own explicit "Permanently delete? This cannot be undone." confirm.

Tag delete dialogs are unchanged — they still say "Delete tag?" and "This cannot be undone."

### Purge policy

Manual only for v1. No background purge job, no retention timer, no size cap. The Trash view's "Clear All" button is the explicit empty-trash action. The vault is single-user single-process: there's no "the system" that can clean up behind the user's back, which means any automatic purge surprise becomes a "where did my photos go?" support issue.

Adding a retention policy later is non-breaking: a per-vault setting + an unlock-time scan that emits `PurgeFile` mutations for items older than the threshold.

### Trash view shape

The Trash view is a clone of `GalleryPage`'s shell — same `NBreadcrumb` header (label "Trash Root", no navigation), same `FileGrid` rendering trashed files + folders together as tiles, same selection model (shift/ctrl multi-select, anchor-based shift-range). One header button: **Clear All** (red, type=error).

Tile right-click context menu has two options: **Restore** and **Delete Permanently**. No Open / Rename / Properties / etc. — those make no sense on a trashed item.

Tabs, sections, per-kind grouping, custom layouts are all rejected for consistency with the rest of the app. Anything that looks different from the gallery would break the "one pattern per primitive" rule in `frontend-app-shell.md`.

### Backward compatibility

None. The user has no important data in the vault yet; existing vaults will be re-created from scratch. `#[serde(default)]` is kept on the new field as defensive coding for future schema additions, not as a migration mechanism. The renamed file/folder mutations break WAL replay against old WALs by design — old `DeleteFile` / `DeleteFolder` records will fail to deserialize.

## Consequences

- **Positive — no data loss on misclick.** Every file/folder delete in the UI is now a trash; the blob stays on disk until an explicit purge. The previous "single click → unrecoverable" failure mode is gone for the only data types where it actually mattered.
- **Positive — tag bindings on files survive a file-trash trip.** A file moved to trash and restored has every tag chip it had before, automatically — `tag_ids` is not scrubbed by `TrashFile`.
- **Positive — schema delta is one field on two record types.** No new collections, no per-kind soft-delete plumbing.
- **Positive — per-item restore.** A file in a 5000-file trashed folder can be pulled back individually. The frontend dialog covers the cross-parent-trash edge case explicitly.
- **Positive — Trash view stays visually consistent with the rest of the app.** Cloned `GalleryPage` shell (NBreadcrumb header + FileGrid + selection); no tabs, no bespoke layouts.
- **Negative — orphan blob disk space.** Trashed files keep their blobs on disk until purged. Manual-only purge means a user who never visits the Trash view accumulates unrecoverable disk. Mitigation: future retention policy is straightforward to add.
- **Negative — every files/folders list view must filter.** Every iteration over `doc.files` / `doc.folders` that's not in the Trash view path has to use `live_files()` / `live_folders()` helpers instead. Gated via the helpers; a stray raw access would leak trashed items into the live UI. Caught at code review + by tests asserting live views exclude trashed.
- **Neutral — no change to vault.json, WAL byte format, blob format v3, cross-process lock, or any of the unlock/lock/compact lifecycle.** This is a pure metadata-schema + mutation-enum + Tauri-IPC change.
- **Neutral — bucketed blob storage layout unaffected.** Trashed blobs remain in their UUID bucket; purge calls the same `delete_blob` path.

## Alternatives considered

- **Soft-delete tags and tag groups too.** Rejected. Discussed above ([Why tags and groups stay destructive](#why-tags-and-groups-stay-destructive)) — no real data-loss protection, doubles the mutation surface, adds Trash-view sections for low value. The user's request was about preserving tag bindings on file deletion, not making tags themselves recoverable; the file-trash-preserves-bindings property already covers that.

- **Separate `trash_files: Vec<FileEntry>` / `trash_folders: Vec<Folder>` collections.** Move trashed records out of the live vec into a parallel one. Rejected — folder `parent_id` and file `folder_id` references can dangle across the split; insertion order in the underlying `Vec` would not survive the round trip. The `deleted_at` flag preserves all relationships intact.

- **Real `Trash` folder as a regular `Folder` with a magic id.** Move trashed files into it; trashed folders become children. Rejected — pollutes the folder tree (visible in sidebar UI), breaks the "root folders are user-created" invariant, conflates two distinct concepts.

- **Trashed-via grouping field** (`trashed_via: Option<String>` carrying the id of the originally-trashed folder or self for single-item trash). Trash view shows one row per trash operation. Rejected per the user's explicit choice — they wanted "restore one specific file from a 5000-file trash batch" as a first-class operation.

- **Tabs / sections in the Trash view.** Rejected — no other page in this app uses tabs as a layout primitive. `frontend-app-shell.md` "Consistency" rules: pick one pattern and use it everywhere. The Trash view clones `GalleryPage`'s `FileGrid` shell instead.

- **Automatic retention purge** (e.g. items in trash > 30 days are auto-purged at unlock). Deferred. Easy to add later as a per-vault setting; hard to take away if users grow to rely on it.

- **Two-button UI** (separate "Move to Trash" and "Delete Permanently" both visible on live items). Rejected. Doubles the destructive surface area on every list/menu. The "Delete → Trash → Permanently delete" two-step is the standard model in macOS Finder, Photos, Windows Explorer; users have it cached.

- **Backward-compat migration for existing WAL records.** Rejected because the user explicitly waived it ("we have nothing important atm").

## References

- [[design/storage]] §7 — Mutation reference: the variants this ADR adds to, with apply semantics, idempotency contract, and cascade behaviour
- [[design/storage]] §4.3 — Live mutation flow: the pattern that every new `Trash*` / `Restore*` / `Purge*` method follows in `VaultState`
- [[design/storage]] §12 — Crash-recovery property matrix: the soft-delete + purge paths inherit existing guarantees
- [[decisions/0001-wal-instead-of-rewriting-snapshot]] — the WAL append + apply order + idempotent replay properties this ADR builds on
- [[design/storage]] §14 — Threat model unaffected: trashed blobs are still AEAD-protected, no new attack surface from delayed deletion
- [[guides/frontend-app-shell]] §Consistency — why the Trash view clones `GalleryPage`'s shell instead of introducing tabs or a bespoke header
