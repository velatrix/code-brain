---
type: design
title: Gallery view settings (sort, tile size, show flat)
created: 2026-05-20
updated: 2026-05-20
status: stable
tags: [mediavault, frontend, view, sort]
---

# Gallery view settings (sort, tile size, show flat)

## Summary

One Pinia store holds every gallery-level view preference. Two are persistent across sessions (tile size, sort key + direction) and one is page-local non-persistent (show-flat). The store also exports a pure `sortFiles` helper so consumers don't reimplement the comparator.

## Store: `useGalleryViewStore`

`src/modules/vault/stores/useGalleryViewStore.ts`

State:

```ts
type TileSize = "s" | "m" | "l" | "xl" | "xxl";  // 128 → 340 px
type SortBy = "imported" | "name" | "mime" | "extension" | "size";
type SortDir = "asc" | "desc";
```

Three reactive refs: `tileSize`, `sortBy`, `sortDir`. Defaults: `m`, `imported`, `desc` (newest first, matches pre-existing implicit behavior so the UI doesn't shift for old users).

### Persistence

Single JSON entry under `localStorage["mv:gallery-view"]`:

```json
{ "tileSize": "m", "sortBy": "imported", "sortDir": "desc" }
```

`loadInitial()` validates each field independently. A corrupted single field falls back to its individual default; the others survive. A `watch` on the three refs persists the merged object on every change.

Tile size has a stepper helper (`stepTileSize(delta)`) used by the Ctrl+wheel handler in Gallery/Search/Trash NScrollbars. Sort key + direction don't need one — the SortControl writes them directly.

### `sortFiles` helper

Pure function exported from the same file:

```ts
sortFiles(files: readonly FileEntry[], by: SortBy, dir: SortDir): FileEntry[]
```

Builds a new array, never mutates the input. Tiebreaker is name-asc for every non-name sort key, so same-`importedAt` / same-`size` files don't jump in the grid as the underlying data changes. Direction is applied last (negate the comparator for `desc`).

`extension` sort relies on `FileEntry.extension` being kept in sync by the backend (set on `import_file`, recomputed on `RenameFile.apply`, backfilled at unlock for old vaults via `MetadataDoc::fixup_extensions()`). See [[storage]] §2.2.

## UI

### SortControl

`src/modules/vault/components/SortControl.vue`

Two controls in an `NFlex` row, 4 px gap:

- `<NSelect>` 130 px, options are just the metric names (Imported / Name / Type / Extension / Size). Native tick on the active item.
- `<NButton tertiary size="small">` with `ArrowUpOutline` (asc) or `ArrowDownOutline` (desc). Tooltip says "Ascending" / "Descending". Click toggles.

Mounted in `GalleryPage` and `SearchPage` headers, left of TileSizeControl with an `<NDivider vertical />` between sections. Trash uses a fixed `deletedAt desc` sort and doesn't render the control.

### TileSizeControl

`src/modules/vault/components/TileSizeControl.vue` (pre-existing).

`NDropdown` triggered by a small icon button (`GridOutline`). Options are the five sizes; selected one shows a checkmark icon.

### View-settings gear (Show Flat)

Gear icon (`SettingsOutline`, tertiary small button) on the **left** of SortControl in the GalleryPage header. Click opens an NDropdown.

Right now the dropdown has one entry: **Show Flat**. Designed for additions — each entry behaves like a checkbox via an `icon: () => h(NIcon, { component: CheckmarkOutline })` slot that's present only when the option is active.

**Show Flat state**: a local `ref<boolean>` inside `GalleryPage`. Not in the store. Not persisted. Resets to `false` on app reload, but stays on across breadcrumb navigation within a session (so a user can flat-view at root, click into a folder, and the same flat-view applies to that subtree).

When ON:
- `visibleFolders` is empty.
- `descendantFolderIds` BFS the folder tree from `currentFolderId` collecting every descendant.
- `visibleFiles` filter accepts a file if its `folderId === currentFolderId` OR its `folderId` is in the descendant set.
- Sort + tile-size still apply to the merged file list.

When OFF: original behavior — only files/folders directly in `currentFolderId`.

## Scope

- Sort + tile size: global across all pages that render `FileGrid` (Gallery, Search). Trash pinned to `deletedAt desc`.
- Show Flat: Gallery only. Search results are already cross-folder by nature, no flat toggle needed. Trash same (deleted_at is the natural ordering there).

## Alternatives considered

- **Single combined sort select with 10 entries** (`Imported (newest first)`, `Name (A-Z)`, ...). Rejected after first attempt — user explicitly disliked the "2 of everything" feel. Direction-button toggle separates concerns cleanly: pick metric, then choose direction.
- **Persist Show Flat**. Rejected — user explicitly said "one time only". A sticky flat-view across sessions risks confusion on next launch ("why is my folder tree gone?").
- **Auto-reset Show Flat on folder navigation**. Considered. Decision: keep it on across breadcrumb navigation so flat-view of a subtree is a one-click operation. If user redirects to "reset on navigation" later, it's a single watcher.
- **Separate sort stores per page**. Rejected — one global store is consistent with how tile size already works, and the visual jump between pages with different sort orders would be jarring.

## Trade-offs

- **Default `sortDir: "desc"`** for imported is intentional (newest-first matches the pre-existing behavior). For name/size the user's first selection feels backwards (Z-A, largest-first) until they flip the direction button. Documented; live with it; users learn it.
- **Tiebreaker is always name-asc**. Doesn't follow direction. Means sorting by size-desc with two same-size files always puts the alphabetically-earlier one first, regardless of direction. Predictable; arguably correct.
- **`extension` sort relies on stored value, not derived-on-the-fly**. Cheaper but requires backend invariant maintenance (see [[storage]] §2.2). The fixup-on-unlock pattern absorbs schema migration.

## Open questions

- Sort and tile size are stored under one key — if we ever need to invalidate one without the other (e.g., a tile-size scale change), we'd need a version field. Not bothering yet.
- Show Flat could benefit from a depth limit (`max 3 levels`) for very deep trees. None of the user's current vaults have that depth; ignore for now.

## References

- [[storage]] §2.2 — `FileEntry` schema includes `extension`.
- [[storage]] §7 — `RenameFile.apply` recomputes extension.
- [[../decisions/0006-name-uniqueness]] — unrelated but lives on the same module surface.
- `src/modules/vault/stores/useGalleryViewStore.ts` — store + `sortFiles`.
- `src/modules/vault/components/SortControl.vue`, `TileSizeControl.vue`.
- `src/modules/vault/pages/GalleryPage.vue` — Show Flat ref + descendant BFS + view menu wiring.
