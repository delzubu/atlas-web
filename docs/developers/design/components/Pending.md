---
title: Pending
parent: Component reference
grand_parent: Design
nav_order: 20
nav_exclude: true
---

# Pending

[Component reference]({{ site.baseurl }}{% link docs/developers/design/components/index.md %}) · [Source specification](https://github.com/delzubu/atlas-core/blob/409e6b566809f4360914f26517450d0271cd63c6/docs/design/components/Pending.md)

The shared parts that show **waiting for the server**. Behaviour (the five kinds W1 to W5, timing, dialogs, long jobs) is in
[ux.md]({{ site.baseurl }}{% link docs/developers/design/ux.md %}), Waiting for the server; the look is in [ui_design.md]({{ site.baseurl }}{% link docs/developers/design/ui_design.md %}), Loading and failure. Apps use these
parts and draw no spinner or skeleton of their own (UX-46).

**Status: 9 Dec 2026.** All parts below ship in `packages/app-suite/src` (`pending.tsx`, `polled.ts`, `util.ts`, `suite.tsx`, `document.tsx`, `tree.tsx`, `resources/client.ts`) and are exported from the package. What each app still lacks is in the gaps of `ux.md`.

## Parts

| Part | For | Behaviour |
|---|---|---|
| `Spinner({ lg?, label? })` | One action or a small region | 16 px, `lg` 24 px. Drawn at once; `PendingRegion` and `useAfter(flag, 300)` add the 300 ms delay. A visually hidden `role="status"` carries `label`. Static under `prefers-reduced-motion` |
| `Skeleton` blocks | Content of a known shape | `surface-2` blocks at the size of what will come (`num`, `line`, `glyph` and a row helper). Static under reduced motion. Moved out of the launcher's stylesheet into the shared one |
| `PendingRegion({ pending, label, slowLabel?, error?, onRetry?, children })` | W1: a region that loads or refreshes | First load: skeleton or spinner and `label`. Refresh: children stay, dimmed, under the top progress line; after 5 s `slowLabel` ("Reading the board from Planner…") shows in `meta`. `error` renders one line with **Try again** (`onRetry`) and keeps the stale children. Sets `aria-busy` |
| `busy` on `Button`-like controls, `ActionBar` actions, `PanelTool`, DocHeader actions | W2 | Spinner replaces the leading icon, the label becomes the verb, the width is kept, `aria-busy` is set |
| `pending` on `DocHeader` and `SuiteInspector` | W1 for the item or panel | The top progress line of the header or panel |
| `loading` on an `AtlasTree` node | Expanding a folder or branch | Spinner in place of the chevron |
| `usePending()` | W2 and W3 | `run(fn)` returns a promise, sets `busy`, refuses a second call while one runs, reports an error, and on a toast-capable host reports the outcome (success or failure with **Reopen**) |
| `useAsync(load, key)` | W1 data | `load` receives an `AbortSignal`; a newer key supersedes the older; the previous data is kept while refetching and when the refetch fails; returns `{ data, error, loading, refreshing, reload }` (`loading` = any load in flight, `refreshing` = a refetch with data still shown) |
| `usePolled` | W4 | Polls only while a job runs, backs off 750 ms to 5 s, aborts on unmount, checks again on return |
| `SuiteTask` | W4 | The bottom bar: label, stage, elapsed clock; `cancels` says whether Cancel stops the server job, otherwise the button reads "Stop following" |
| Status `saving` | The AppBar | `useSuiteStatus({ state: 'busy', saving: true, … })` outranks `dirty`; the dot pulses |

## Dialogs

A dialog with a write in flight (UX-43) keeps its button busy. Esc or a click outside closes it without cancelling; the object it
edits shows the pending mark, and the outcome is a toast from the shell's `ToastProvider` (`SuiteFrame` mounts one unless the app has its own; where there is none,
the error stays in the dialog's own state). A failure toast carries **Reopen**, which needs the dialog's input to outlive its dialog: the caller (or
`usePending`) keeps it, the dialog does not.

## Tokens

`--delay-pending: 300ms`, `--delay-slow: 5s`, `--motion-spin: 800ms`. The pending region's dim is 0.6, its progress line 2 px
`accent`.

## Rules

- A part never invents progress. A determinate bar is allowed only for a known n of N ("3 of 12"); otherwise the clock or the stage
  name is shown. The assistant's phases ([Assistant]({{ site.baseurl }}{% link docs/developers/design/components/Assistant.md %})) are the model.
- A part shows no text it does not know: no "Working…" in place of what is happening when the app knows ("Reading the board…").
- Accessibility: one `role="status"` per region, not per spinner; `aria-busy` on the region; words always present (UX-42).
