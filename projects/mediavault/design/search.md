---
type: design
title: Search
created: 2026-05-20
updated: 2026-05-20
tags: [mediavault, frontend, search]
---

# Search

## Goal
Two affordances on the same store:
- **Quick search** from the header NInput (Enter to commit, jumps to /search).
- **Advanced search** in a popover anchored to a header button (multi-criteria, pending/commit semantics).

Both write to `useSearchStore` and render through one `SearchPage`.

## Store (`src/modules/vault/stores/useSearchStore.ts`)
No URL sync — Tauri app, refresh/share/back don't apply. Resets on vault lock like every other vault store.

State: `q`, `tagMode: "any"|"all"|"untagged"` (default `any`), `tagIds[]`, `dateFrom/dateTo` (unix seconds), `types[]`, `folderId`, `recursive`.

Derived:
- `hasAnyFilter`: any of the above is non-default.
- `results`: filtered `FileEntry[]`, OR `[]` when `!hasAnyFilter` — refuses to dump thousands of unfiltered files at the user.

Actions: `snapshot()`/`commit(filters)` for atomic pending-state seed and replace, plus granular setters/removers for chip-X handlers (`removeTag`, `removeType`, `clearDate`, `clearFolder`, `clearAll`).

## Page (`pages/SearchPage.vue`)
Cloned from `GalleryPage`'s outer shell verbatim per [[../../../guides/frontend-app-shell|frontend-app-shell]] consistency: NLayout has-sider, "Search" NBreadcrumb, NScrollbar wrapping a file-only FileGrid (search doesn't surface folders), PropertiesSidebar with the same FLIP-smoothed transition, Lightbox, context menu. Header right shows result count (hidden when no filter) + Clear All.

Above the grid: removable filter chips (NTag closable) — one per active filter; small "Match ALL" badge when tagMode = all with ≥1 tag. Empty states distinguish `!hasAnyFilter` ("type or open Advanced") from `hasAnyFilter && results.length === 0` ("no matches").

## Quick search (`layouts/VaultLayout.vue`)
Header NInput v-models a LOCAL `quickText` ref, not `searchStore.q`. Enter commits via `setQuery + router.push`; clear-X commits empty. A watch on `searchStore.q` syncs local back when external commits happen (advanced drawer's Search, chip-X removals on /search).

Earlier design committed on every keystroke and auto-routed when `hasAnyFilter` flipped true. Reverted — user explicitly wanted no search until they click.

## Advanced popover (`components/AdvancedSearchPanel.vue`)
NPopover with `raw`, `placement="bottom-start"` (opens rightward of the Advanced button), `display-directive="show"` so the panel stays mounted across opens. Inside is an NCard, `class="!w-[500px]"` (Tailwind `!important` because Naive's `.n-card { width: 100% }` injects last via CSS-in-JS), `:segmented="{ content: true, action: true }"`, `closable`. Clear All + Search buttons go in the `#action` slot (NOT `#footer` — footer-soft-segmented insets the divider; action has no horizontal margin so the border-top spans edge-to-edge).

Body order: Keyword, File type, Date imported, Folder (with "Include subfolders" inline in the form-item label via `.fw-title` — see "Utilities" below), divider, Tag matching mode, per-tag-group multiselects.

### Per-tag-group selects
Earlier design used one NSelect with NSelect option groups. Reverted — user wanted each group as its own labeled row. Now: v-for over `tagsStore.groups`, each renders an NFormItem with `:label="group.name"` and an NSelect whose options are just that group's tags. Selections merge into a flat `pending.tagIds` via `selectedInGroup(id)` / `setSelectedInGroup(id, ids)`. All per-group rows hide when `tagMode === "untagged"`.

### Pending pattern
Panel never mutates the store on filter input. A local `reactive<SearchFilters>` is seeded ONCE on mount via `searchStore.snapshot()` and survives open/close cycles because `display-directive="show"` keeps the panel mounted. Only the Search button calls `commit(pending)` + closes + routes. Clear All wipes both pending AND the active store. Earlier live-filtering design with a footer Close button reverted — user wanted explicit commit and noted NCard's closable X is enough.

## Theme & layout utilities

### `Card.colorPopover` override
`theme.ts → Card.colorPopover: tokens.surface`. Naive's NCard CSS swaps background by ancestor selector (`:insideModal()`, `:insidePopover()` from `card/src/styles/index.cssr.mjs`). Dark-theme defaults in `card/styles/dark.mjs` set `colorEmbeddedPopover = popoverColor` (= `surfaceRaised` = `inputColor` in this theme), so a card inside a popover blends with the inputs inside it. Pinning `Card.colorPopover` to `tokens.surface` makes popover-cards match modal-cards.

### `.fw-title` utility (`src/styles/main.css`)
```css
.n-form-item.fw-title .n-form-item-label__text {
    flex: 1;
}
```
Naive wraps every NFormItem label in `<span class="n-form-item-label__text">` that's a `flex: 0 1 auto` child of the form-item-label flex container. No Naive prop exposes the span, so an NFormItem `#label` slot containing `<NFlex justify="space-between">` shrinks to content. `.fw-title` opts the span into `flex: 1`. Used on the Folder form item to put the "Include subfolders" checkbox inline with the label.

## Decisions
- **No URL state** — Tauri app, no refresh/share/back.
- **Empty results when no filter** — never dump thousands of files.
- **Commit-on-Enter (quick) / commit-on-Search-button (advanced)** — no implicit searches.
- **Tag groups split per-row, not one grouped select** — user found single grouped select "rid[iculous]".
- **Mode + untagged merged into one dropdown** — three mutually-exclusive states, one control.
- **Popover-card matches dialog-card** — unified via `Card.colorPopover`.

## Not in scope
- Full-text / file-content indexing — name + tag substring is enough.
- Saved searches / search history.
