# Debugging

A few widget mistakes are silent by construction because they produce no error.

- Two widgets sharing an `ID`. `ID` is the identity key for focus, scroll
  offsets, and per-widget state, so the two collapse onto one identity.
- A widget whose auto-generated ID moved. An empty `ID` takes a generated key
  from the nearest ID-bearing ancestor, the widget kind, and the count of
  earlier same-kind siblings — a same-kind sibling appearing before it shifts
  every key after it. Set an explicit ID when code names the widget or when
  siblings can appear dynamically.
- An `OnMouseLeave` on a widget with no identity. Leave tracking is keyed by ID,
  so the callback never fires. This one survives `FocusDisabled: true` — opting
  out of focus does not opt out of needing an identity.

`gui.Debug(true)` — or `GOGUI_DEBUG=1` in the environment — audits every frame
for these and more, and writes findings to stderr, once per finding per window.
`gui.DebugCategories` enables each class independently:

```go
gui.Debug(true)
// gui: focused widget's auto-generated ID moved to another widget; set an
// explicit ID — see docs/specs/auto-widget-identity.md
```

Leave it off in production: the checks walk the whole layout tree each frame and
allocate while doing it.

For the mistakes that are visible in the source, `requiredid` reports them at
build time instead, naming the `Cfg` type:

```fish
go run github.com/go-gui-org/go-gui/tools/requiredid/cmd/requiredid ./...
```

`go vet -vettool=` and a golangci-lint custom plugin work equally well. The tool
is offered, not required — it is an internal tool whose rules may tighten
between releases, so nothing breaks if you never run it. An empty widget `ID` no
longer panics: the widget takes an auto-generated ID. `RequireID` stays exported
for widgets outside `gui`.

## Widgets that require an `ID`

`InputGroupCfg.ID` and `DataGridCfg.ID` are still required — the group scopes
its segment IDs from it, and the grid keys its state by it. Every other widget
takes an auto-generated ID when `ID` is empty (tagged `gui:"auto"`), joins the
tab order, and keeps its cursor, scroll offset, and state. Set an explicit ID
when code names the widget (`SetFocus`, `FindByID`, tests) or when a same-kind
sibling can appear before it.

IDs must be unique within a window. A decorative control that should never take
focus opts out instead of inventing an ID:

```go
gui.Button(gui.ButtonCfg{FocusDisabled: true, Disabled: true})
```

`FocusDisabled: true` satisfies the requirement for the widgets above. It does
not exempt a widget whose `ID` is tagged `gui:"required"` without the `focus`
option — those key state by `ID` regardless of focus.

## Full finding list

Beyond duplicates and moved auto-IDs, the sweep reports:

- a virtualized listbox that resolved to height 0
- a container setting both `Wrap` and `Overflow` (wrap wins)
- a fill gradient with more stops than the GPU shader limit (silently resampled)
- a window-level feature the platform refused (no ARGB visual, no compositor,
  refused opacity) — `DebugWindowDegraded`
- per-widget state stored under a bare leaf instead of the effective ID —
  `DebugUnresolvedKeys`
- a focus ID naming no widget in the frame — `DebugUnknownFocus`
- a shape whose stamp disagrees with its scope, or an ID-bearing shape with no
  stamp (a hand-built `Layout` spliced into a generated tree) —
  `DebugStampDrift`
- a callback that acted without `ctx.Consume()` while an ancestor also handles,
  and a link activation that opened nothing
- a frame that breaks a sizing rule (child outside a non-clipping parent, min
  above max, undistributed `Fill` space) — opt-in `DebugLayoutInvariants`
- a `Fixed` axis that discards a stated `Min`/`Max` — `DebugSizing` (in
  `DebugAll`)
- a state-set color below its contrast floor — `DebugLowContrast` (in
  `DebugAll`)

`DebugUnscopedIDs` is separate and opt-in (not part of `DebugAll`): an ID with
no ID-bearing ancestor, which cannot move into a second scope safely.
`DebugAutoIDs` is in `DebugAll`: a focused auto-generated key that moved, or an
app ID starting with the reserved `~`.

## Assertable forms

Two methods return the audit findings as data, for tests and CI:

- `TestDuplicateIDs()` — renders the window and returns duplicate-ID and
  missing-ID findings as strings. The assertable form of the stderr audit.
- `TestUnconsumedEvents()` — dispatches one synthetic event per consume-class
  callback and returns the findings.
- `TestFindings(mask)` — returns findings for any category mask, including
  opt-in ones.

See [Testing your app](Testing) for how `NewTestWindow` drives these.
