---
title: AppBar
parent: Component reference
grand_parent: Design
nav_order: 2
nav_exclude: true
---

# AppBar

[Component reference]({{ site.baseurl }}{% link docs/developers/design/components/index.md %}) · [Source specification](https://github.com/delzubu/atlas-core/blob/409e6b566809f4360914f26517450d0271cd63c6/docs/design/components/AppBar.md)

AppBar is the single 40px ink line of global chrome at the top of every Atlas app. It replaces the floating "Atlas / App" anchor, the panel-launcher button and the 64–108px content insets they forced.

## Anatomy (left to right)
1. **Rail toggle** (`[`): collapses or expands the Navigator. On phone it becomes ☰ and opens the Navigator overlay.
2. **Atlas mark, app name and version** open the **Atlas menu**. The build reads the project’s `VERSION` via `atlasVersion()` from `@atlas/app-suite/vite-version`. Show the version after the name in 12px regular `on-chrome-muted`, with tabular numerals and the tooltip “Version X.Y.Z (project)”. Below 768px the menu heading carries the name and version. Omit the version if it is unavailable in the build.
3. **Breadcrumb**: the path of the current item, in `ui` and `muted`, with the last segment in `fg`. It truncates from the left, and each segment is a link. The app supplies it.
4. **Search field** (flex, max 360px): a button styled as an input ("Search or run a command…  ⌘K"). It opens the existing command palette.
5. **Trailing slot**: the work status (a dot plus a word: "2 unsaved changes", "Saving…", "Search failed"; shown only when there is something to say) the help button (`?`, F1; shown by apps that have help pages, see [Help]({{ site.baseurl }}{% link docs/developers/design/components/Help.md %})) and the account button (initials; menu: who, Atlas home, Sign out). There is no theme toggle, because Atlas has one light theme.

## The Atlas menu

The menu is a single column. At 720px viewport height the design calls for all entries to fit without scrolling.

1. **Go to** starts with **Atlas home**, followed by up to three recent tools across editions. Show the newest first, filtered to tools the person may use and excluding the current app. With no history, use catalog order. Each tool’s description is its tooltip. Atlas home lists all available tools. Each app records its own opening through its backend in the person’s Atlas preferences.
2. **App commands** sit under a heading with the app name and version. Each app supplies the entries and order with `useSuiteMenu`. Typical entries are New, Open and Configure for the app’s documents. An app with a known build version can show the heading on its own.

The AppBar’s search field opens the command palette (Ctrl K or ⌘K). The help button (F1) opens Help, which includes the **Atlas guide ↗** link. Its address comes from the instance’s `help_site` setting and defaults to this site. Put item or selection commands at the item, with access through the palette as well. Keep pinned favourites in the command dock. [Command placement]({{ site.baseurl }}{% link docs/developers/design/ui_design.md %}#commands-where-they-live)

## Rules
- Height `appbar-h` (40px), ground `chrome-ink`, text `on-chrome` (secondary `on-chrome-muted`), a 24px mark and a 15px semibold app name. It is the page's frame: it has weight so the white page below can stay quiet.
- There are no app-specific buttons in the AppBar. App actions belong in DocHeader, ⋯ or the palette.
- In focus mode the bar stays (it is only 36px); the navigator toggle becomes an "Exit Focus" button.
- On phone the breadcrumb shows only its last crumb and the status shows only its dot.
- Use `z-chrome`. It is part of the grid, never `position: fixed` over content.

## API (`@atlas/app-suite`)
SuiteFrame renders the AppBar; apps feed it through hooks while a component is mounted:
- `useSuiteBreadcrumb([{ label, onSelect? }, …])`: the last crumb is the current page; earlier crumbs with `onSelect` are links.
- `useSuiteStatus({ state: 'ok' | 'busy' | 'dirty' | 'error', label, actions? } | null)`: when several components report, the most urgent wins (error > dirty > busy). **The status is a summary of the app's work, never the only sign that the person waits** (ux.md UX-40): the waiting itself is shown where the person looked ([Pending]({{ site.baseurl }}{% link docs/developers/design/components/Pending.md %})). The busy dot pulses (static under reduced motion). A busy status flagged `saving` outranks `dirty`, so "Saving…" shows while "N unsaved" is being saved. Every app that calls the server on an action reports busy while any of its W2 to W4 waits run.
- **`actions` (a `MenuItem[]`) make the status a menu button.** Work that spans items belongs here, not in any one item's DocHeader. For example, kb's "2 unsaved changes ▾" opens Review & commit… and Discard all…; see [kb-status-menu.png]({{ site.baseurl }}{% link docs/developers/design/screenshots/kb-status-menu.png %}).
- **Reviewing:** the review screen keeps the verdict in its own DocHeader: the commit message, **Commit** (primary), Discard all and Close. The list below holds only the per-file changes; see [kb-review-header.png]({{ site.baseurl }}{% link docs/developers/design/screenshots/kb-review-header.png %}).
- The account comes from `AuthProvider` automatically when a `SuiteProvider` is above it. Sign out is the launcher's sign-out (cached server config dropped, Atlas session ended), behind the app's unsaved-work guard.

| App | Breadcrumb | Status |
| --- | --- | --- |
| kb-explorer | repo / view / event (repo focuses the search) | N unsaved changes |
| workspace | workspace (opens the picker) / path segments | N unsaved files, Saving… |
| planner | workspace / plan / item | Scheduling…, Working on a long operation…, N issues ▾ (Show issues), Action failed |

## Replaces
`.atlas-anchor`, `.atlas-brand`, `.atlas-launcher`, `.atlas-content-inset` / `.atlas-workspace-content` padding-top, and `.atlas-panel` padding-top (packages/app-suite/src/style.css).
