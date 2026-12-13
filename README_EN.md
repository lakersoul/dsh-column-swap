# dsh-column-swap

> Swap DSH's **native right column** with the **agent conversation column**: `[rail | conversation | right column]` → `[rail | right column | conversation]`, each keeping its own width. It **starts in the native order** (changing nothing); the top-right toggle swaps the panes and switches back. The state is deliberately not persisted, so every start begins from the native layout.

**English** · [中文](./README.md)

## What it solves

DSH's `AppFrame` is a three-track grid:

```
[ DSH rail | agent conversation (1fr) | native right column (R px) ]
```

That right column *is* DSH's native sidebar (`@deepseek-ai/dsh-client-ui-sidebar-right` — panel, tabs, guide, docking and navigation service). DSH ships no "move the right column to the left" switch, and the public face of `ctx.layout` only exposes `openRightbar(track, fullscreen)` / `closeRightbar` — **there is no width setter**. So this is a pure client-side layout patch: semantic anchors + rewriting the frame's inline track sizes + a couple of CSS variables. **No upstream file is modified.**

It is independent of *what* occupies that column: with [dsh-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) (0.19+ registers every tab type into DSH's native right column) you swap its sidebar; with only DSH's built-in content (guide page / document preview) it works the same. It never requires, calls, or inspects any third-party plugin.

## Requirements

| | |
|---|---|
| DSH | `>=0.2.2-rc.5 <0.4.0-0` (current support; verified on `0.2.2-rc.5` and `0.3.0-rc.1`. `0.1.5-rc.1`, `0.1.7-rc.2` and `0.2.0-rc.2` are historical verification (old code), outside the engines range — the native right column arrived in `0.1.5-alpha.1`; from `0.1.7` the frame template became three track expressions, and the plugin splits track expressions at top-level whitespace so both spellings work) |
| Node.js | `>= 20` |
| Build | **None**: `lib/index.js` (host half) and `lib/client.js` (browser half) are the hand-written plain-JS sources — no TypeScript, no bundler |

## Install

```bash
dsh plugin --profile web add github:lakersoul/dsh-column-swap
# then restart DSH
```

Or paste the repository URL into the plugin market. The package declares `dsh.bundle.patch`, so `dsh plugin add` appends it to `dsh.profile.bundles` and the profile mounts it at boot.

For a local checkout (development):

```bash
git clone https://github.com/lakersoul/dsh-column-swap
cd dsh-column-swap
node install.mjs --dry-run && node install.mjs   # link: dependency + bundles entry + node_modules link
# then restart DSH
```

`install.mjs` supports two mount channels and always clears the other one — the same package mounted from two Loader sources makes `dsh-client-modules` throw. It targets `${DSH_HOME:-~/.dsh}/profiles/web` by default (override with `--profile <dir>`), using directory junctions on Windows and symlinks on POSIX systems.

## Design notes (each point is a real trap this plugin had to solve)

1. **Anchors** — right column = `[data-rightbar-col]`; frame = its nearest `display:grid` ancestor; the three columns = each anchor walked up to the frame's direct child (through any number of slot wrappers). The conversation column has four fallbacks; a missing rail never blocks. The rail is never placed by the plugin: since `0.2.2` the host pins all three columns with `grid-area` (1/1, 1/2, 1/3), and in drawer mode (`[data-sidebar-drawer]`, viewport < 768) the rail is an absolutely positioned overlay whose containing block must stay the frame.
2. **Track rewrite** — read the frame's *inline* `grid-template-columns` (React's source of truth; the computed value would read our own output and self-oscillate), split the three track expressions at **top-level whitespace** (the space inside `minmax(400px, 1fr)` is not a separator), and swap the last two while keeping every expression verbatim: `railTrack rightTrack conversationTrack`. Both host generations are supported — `0.1.5` writes `Spx minmax(0,1fr) Rpx`, `0.1.7` writes `Spx minmax(400px,1fr) minmax(0px,Rmax)`. Only three-track shapes are handled; anything else means "do nothing" rather than "write something broken". (The earlier whitespace-only parser read the third track as `Rmax)` and produced `… 900px) …` — an invalid declaration the browser drops at computed-value time, which drops the three columns into content-sized implicit tracks: exactly the "right sidebar no longer flush with the rail" symptom.) The drag-handle boundary is measured from the right column's right edge, because a `minmax` cap need not equal the used track width.
3. **`grid-row: 1` is mandatory** — with only a definite column, the sparse auto-placement cursor bumps the row whenever the column index goes *backwards*. Document order is rail(col1) → conversation(col3) → right(col2), so the right column lands in implicit row 2 — and `grid-template-rows: 100%` only defines row 1, whose implicit height is auto ⇒ height 0, pushed below the viewport (the columns "swap correctly" yet nothing is visible).
4. **The divider** — after the swap there must be a line between the right column and the conversation: they are different panes. The native line, however, **travels with the right column**: on `0.1.5`–`0.1.7` it is the panel's own `border-left`, and from `0.2.2` it is the Web shell dockkit's tab-host left border (`[data-dockkit-host="dock"][data-dockkit-column="0"] > section`, also `--dsw-alias-border-l4`). After the swap it lands on the **rail boundary**, stacking with the rail's own `border-right` (`-l3`) into one thick, darker line (measured: 16% + 12% alpha over each other). Fix in two steps: (1) make that travelling native line transparent while swapped (`border-left-color: transparent`, keeping its geometry), and (2) draw our own `-l4` line on the right column's right edge as the new divider, leaving the rail's `-l3` line alone — so each boundary has exactly one line of native weight. Nothing is drawn when the track is 0 (collapsed / floating).
5. **Drag direction** — the native handle is `setRightbar(base - dx)`, i.e. right-docked semantics; a left-docked column needs the opposite sign. With no width API available, the fix is at the event layer: intercept the handle's pointer events on the frame in the capture phase and re-dispatch them with `clientX` **mirrored about 0** — `DragHandle` only ever uses `clientX` deltas, so mirroring equals `dx → -dx`. When the toggle is off, events pass through untouched.
6. **Master toggle** — every layout rule hangs off `[data-dsh-swap-on]`; the toggle only adds/removes that one attribute. The button registers into `conversation.session.header.utilities` (a *list* slot, additive and right-aligned), which — because the conversation column is the rightmost one while swapped — is exactly the window's top-right corner, next to DSH's own right-sidebar expand button. **The default is off**: the plugin starts in DSH's native order, the button is the only way in, and the state is intentionally not persisted.

## Verification

1. The console logs `[dsh-column-swap] ready — tracks = <rail track> / <right track> (native order — click the header button to swap)`; **every button press logs one geometry line**: `[dsh-column-swap] swapped | rail <l>..<r> | sidebar <l>..<r> | conversation <l>..<r> | gap 0px | template <computed>` — `gap 0px` means the right column sits flush against the rail, and `template` must not be `none`. **The boundary audit stays silent when healthy**: each boundary is expected to carry exactly one visible border; when the counts differ (or the columns do not meet) it expands into the element stacks and border details (with `lines L=… R=… (expect 1 / 1)`), which is what to paste when reporting a problem.
2. The three columns sit at `row 1` with rects `rail[0..S]`, `right[S..S+R]`, `conversation[S+R..]`.
3. Dragging the divider tracks the pointer (right = wider), with the panel width following every frame.
4. Clicking the top-right button swaps the panes (the divider then drags with the natural direction); clicking again restores the native order and the native drag semantics.

## Known trade-offs

- **The bottom workbench follows the conversation column** (only visible with better-sidebar installed): its bottom panel is positioned from the conversation column's rect, so it moves with it.
- **`overflow: hidden` on the right column**: the default panel's own `border-left` used to be the divider; while swapped the column clips the panel so open/close animates as a clean wipe instead of sweeping across the rail. Cost: a tab dragged outside the column gets clipped (native menus/overlays are portaled to `document.body` and unaffected).
- **Narrow windows / floating mode** (right track = 0): the panel is pinned back to the viewport's right edge, preserving native overlay behaviour.
- The pointer mirror only applies while swapped.
- **Untested on macOS** (`[data-platform=darwin]`): that generation gives the conversation column a `border-left` and drops the rail's `border-right`, so while swapped the divider this plugin draws may stack with it as two 0.5px lines at the boundary — cosmetic only.

## License

MIT © 2026 lakersoul
