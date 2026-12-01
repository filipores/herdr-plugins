# Spaces Helpers

A Spaces sidebar for the Herdr desktop app that shows the helpers an agent starts with `hc run`, folded under that agent's space. Everything from [Spaces Status](../herdr-spaces-status/RECIPE.md) stays: build that first, then add what follows.

![Spaces Helpers](preview.png)

## What you see

- Spaces without helpers look exactly as in Spaces Status.
- A space whose agents have live helpers gets a fold control at the right end of its row, after the Git hint: a 6 px dot, a label and a 10 px chevron (`chevron-right` folded, `chevron-down` open), 20 px high, 5 px padding, 5 px corners, 11.5 px text.
- Label and dot, by priority:
  - `N waiting` in the blocked orange `#f59e0b` when any helper is `blocked` or `error`.
  - `N active` with a dim label and a theme `muted` dot when any helper is `working`.
  - `N done` with a dim dot and label otherwise.
- Unfolded, one row per helper under the space: 28 px high, 8 px corners, laid out like a worktree row (30 px left inset, a 13 px wide mark column, 9 px gap), 12.5 px `muted` text. The mark is a 6 px dot in the same colors; on the right, model and effort in 11.5 px dim text (`6.1-terra · medium`).
- In the compact rail (sidebar under 160 px) helpers are not shown.

## How it behaves

- Helpers of a space are the live terminals (`terminals()`, `state === "live"`) whose `parent` is an agent of that space (`agents()`, matched by `address`, grouped by `space`). Others' helpers never show here.
- A helper's status is its `agents()` status when it has a pane, else its raw `terminals()` status.
- Model and effort come from the helper's `herdr.session-details` label (JSON `model.id` without `gpt-`, and `effort`). Missing or invalid: nothing shown.
- Working dots breathe: native `opacity` loop from 0.35 to 0.9 over 3200 ms, `ease-in-out`. Nothing else moves; waiting and done are still.
- Every space starts folded. Clicking the control toggles it and stores the open spaces in `localStorage` (`helpers.open`). The control stops `mouse_down` propagation, so it never selects or drags the row.
- Clicking a helper row: `agent.focus {terminal}` when it has a pane, otherwise `terminal.peek {terminal}`. `agent.focus` reports `ok` but shows nothing for a terminal without a pane.
- `bin/hc-tab <name> <folder> <command…>` starts a helper as a tab in the caller's space: `hc run --bg --name <name> --cwd <folder> --label herdr.space=<caller's herdr.space> --label herdr.tab=<new id> -- <command…>`, then `tab.rename` to `<name>`, retried for up to 3 s because Herdr adopts the terminal asynchronously.

## Built from

- Spaces Status's `main.js` and `navigation.js`, mod folder `spaces-helpers`, `mod.json` `{ "place": "none", "title": "Spaces Helpers" }`.
- Added `herdr` imports: `terminals`. Commands: `agent.focus`, `terminal.peek`, `tab.rename` (in `bin/hc-tab`).
- `grouped()` draws each space as `[row, ...helperRows]` with `flatMap`; `row()` appends the fold control; `open` is a class field so a view without `init()` still renders.
- Icons: Herdr's shipped `mods/workspace-chrome/chevron-*.svg`.

## Watch out

- Herdr writes `jsconfig.json` and `gpui-kit.d.ts` into a checked mod folder; don't ship them.
- A helper started without `herdr.space`/`herdr.tab` labels has no pane, so it can only be peeked at.
- Helpers stay listed while their process lives, even when finished. Ending them (`hc kill`) removes their rows and tabs.
- `bin/hc-tab` needs `HC_TERMINAL_ID` (run it from an agent in Herdr), `hc`, `herdr-app` and `python3`.

## Done when

Run these checks from `plugins/herdr-spaces-helpers/`.

- `herdr-app check mods/spaces-helpers` passes and `herdr-app status` lists no errors.
- `node --experimental-vm-modules checks/spaces-helpers.cjs` passes: Spaces Status's glow, pulse, drag and navigation cases plus folding, the waiting label, breathing, the orange mark and focus/peek routing.
- An agent runs `bin/hc-tab demo . sleep 30`: a `demo` tab appears in its space without taking focus, its space shows `1` in the fold, and the tab closes when `sleep` exits.
