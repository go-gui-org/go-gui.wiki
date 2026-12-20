# Layouts

The layout system is go-gui's flex model. Every container is a `Row` or `Column`
at its core. The specialized containers (Splitter, DockPanel, and more) layer
behavior on top. Understanding sizing modes is the key to productive layout
work.

---

## Sizing modes

All containers accept a `Sizing` field that controls how width and height are
determined. The pattern is `Width×Height`:

| Mode         | Width                         | Height                        |
| ------------ | ----------------------------- | ----------------------------- |
| `FillFill`   | Fill parent                   | Fill parent                   |
| `FillFit`    | Fill parent                   | Shrink to fit children        |
| `FitFill`    | Shrink to fit children        | Fill parent                   |
| `FitFit`     | Shrink to fit children        | Shrink to fit children        |
| `FixedFixed` | Use explicit `Width`/`Height` | Use explicit `Width`/`Height` |
| `FixedFit`   | Use explicit `Width`          | Shrink to fit children        |
| `FillFixed`  | Fill parent                   | Use explicit `Height`         |

`FillFill` makes a container take all available space. `FitFit` makes it hug its
content. `FixedFixed` pins both dimensions explicitly — useful for the root
container at window size:

```go
gui.Column(gui.ContainerCfg{
    Width:  float32(ww),
    Height: float32(wh),
    Sizing: gui.FixedFixed,
})
```

### Sizing gotchas

Three behaviors that surprise people moving from CSS-like box models:

**A `FillFill` root tracks the window; a `FixedFixed` root does not.** The
layout pipeline seeds the root's min and max size from the window size every
frame, so a `FillFill` root always expands to fill the window and follows
resizes automatically. A `FixedFixed` root is pinned to the `Width`/`Height` you
gave it at creation and stays that size when the window resizes. Use `FillFill`
for the window root unless you want a fixed-size surface:

```go
gui.Column(gui.ContainerCfg{Sizing: gui.FillFill, Content: ...}) // tracks resize
gui.Column(gui.ContainerCfg{Sizing: gui.FixedFixed, Width: 400, Height: 300, ...})
```

**Spacing is fence-post and counts only visible children.** The gap between
children is `Spacing × (visibleChildren − 1)`. Children that are `Float`,
`OverDraw`, or a placeholder (`ShapeNone`) are excluded from the count, so a
floating overlay between two visible children does not consume a gap:

```go
// Two visible children, one floating overlay between them: 1 gap, not 2.
gui.Row(gui.ContainerCfg{
    Spacing: gui.SpacingSmall,
    Content: []gui.View{
        labelA,
        gui.WithTooltip(w, gui.WithTooltipCfg{...}), // Float — no gap consumed
        labelB,
    },
})
```

**Unset fields fall through to the theme; explicit values win.** Padding,
Radius, Spacing, and Border are theme-following roles: leave them unset and the
theme supplies the value. Name a role (`gui.SpacingSmall`, `gui.RadiusMedium`,
`gui.BorderThin`) to follow a custom theme, or a fixed value
(`gui.SpacingPx(8)`, `gui.PadAll(4)`, `gui.RadiusPx(4)`, `gui.BorderPx(1)`) to
pin geometry. `NoSpacing` / `NoRadius` / `NoBorder` / `gui.PaddingNone` spell an
explicit zero — a plain zero means "not specified". See [Theming](Theming) for
the full role tables.

---

## Row and Column

`gui.Row` and `gui.Column` are the fundamental containers. They arrange children
horizontally or vertically with configurable alignment and spacing.

```go
gui.Row(gui.ContainerCfg{
    Sizing:  gui.FillFit,
    Spacing: gui.SpacingSmall,
    VAlign:  gui.VAlignMiddle,
    Padding: gui.PadVH(4, 8), // vertical, horizontal
    Content: []gui.View{
        icon,
        label,
    },
})
```

`gui.Column` uses the same `ContainerCfg`. Only the axis changes.

**Alignment constants:**

- HAlign: `HAlignLeft`, `HAlignCenter`, `HAlignRight`
- VAlign: `VAlignTop`, `VAlignMiddle`, `VAlignBottom`

---

## Wrap

`gui.Wrap` flows children left-to-right and wraps to a new row when the
available width is exhausted — the same model as CSS `flex-wrap: wrap`.

```go
gui.Wrap(gui.ContainerCfg{
    Sizing:  gui.FillFit,
    Spacing: gui.SpacingSmall,
    Content: tagViews,  // []gui.View — wraps automatically
})
```

Useful for tag clouds, icon grids, and responsive button groups.
`gui.Wrap` is `Row` plus `ContainerCfg.Wrap: true`; the flag works on any
left-to-right container.

## Grid

`gui.Grid` lays views in rows and columns that line up. A `Row` or `Column`
sizes each child alone, so two rows line up only if their labels have the same
width. A `Grid` sizes a whole column at once, which suits forms and dashboards.

```go
gui.Grid(gui.GridCfg{
    ContainerCfg: gui.ContainerCfg{
        Sizing:  gui.FillFit,
        Spacing: gui.SpacingMedium,
        Content: []gui.View{
            gui.GridCell(gui.GridCellCfg{
                ColSpan: 2,
                Content: gui.Label("Contact", titleStyle),
            }),
            gui.Label("Name", labelStyle), nameInput,
            gui.Label("City", labelStyle), cityInput,
        },
    },
    Columns: []gui.GridTrack{gui.TrackFit(), gui.TrackFill()},
})
```

Each column and row is a track:

- `TrackFixed(px)` is a number of pixels.
- `TrackFit()` is as large as its largest cell. It is the default.
- `TrackFill()` takes a share of the space the other tracks leave. Fill tracks
  equalize, as Fill children of a Row do.

`GridTrack.MinSize` and `MaxSize` clamp a Fit or Fill track. `Rows` is optional:
a row with no entry is Fit.

Children flow row by row into the next free cell. `gui.GridCell` chooses a cell
with `Row` and `Column` (`gui.Some(n)`, 0-based) or spans cells with `RowSpan`
and `ColSpan`. It adds no layout node. A cell that spans tracks and needs more
than they give adds the excess to its Fit tracks, equally.

`Spacing` is the gap between columns, and between rows unless `RowSpacing` is
set. A Fit grid is the sum of its tracks, so it works inside a Fit `Column`. A
Fill or Fixed grid that is too small shrinks its Fill tracks, then its Fit
tracks, down to the minimum size of their cells. Past that it overflows. In an
RTL tree, column 0 is at the right. `Wrap` and `Overflow` do nothing on a grid;
`gui.Debug` reports them, and a cell outside the grid or over another.

### UniformGrid

`gui.UniformGrid` gives every cell the size of the largest child, as WPF's
`UniformGrid` does. Set `Columns`, `Rows`, or neither (the grid is square).
`FirstColumn` leaves cells blank before the first child. Children fill it row by
row. There are no spans and no `GridCell`. When both counts are set, children
past the last cell are not shown.

```go
gui.UniformGrid(gui.UniformGridCfg{
    ContainerCfg: gui.ContainerCfg{Sizing: gui.FitFit, Content: tiles},
    Columns:      4,
})
```

See `examples/grid/` and the Grid page of the showcase.

## Overflow containers

`ContainerCfg.Overflow: true` on a left-to-right container hides the
children that do not fit behind its last child, which acts as the trigger
(the tab-strip pattern). It is skipped on a `Scrollable` container, and the
container takes a generated ID when `ID` is empty, to key the hidden count.
`Wrap` and `Overflow` are contradictory strategies for the same condition:
setting both wastes the overflow — wrap wins, `Overflow` is ignored, and a
debug note says so (#380).

---

## Canvas

`gui.Canvas` places children at absolute coordinates. Each child positions
itself via `X`/`Y` on its `Shape`. Use this when precise pixel placement is
required.

```go
gui.Canvas(gui.ContainerCfg{
    Width:  400,
    Height: 300,
    Sizing: gui.FixedFixed,
    Content: []gui.View{
        labelAt(50, 40, "Origin marker"),
        iconAt(200, 150, gui.IconStar),
    },
})
```

For procedural drawing within a fixed area, see `DrawCanvas` in
[Display Widgets](Widgets-Display).

---

## Floating containers

`ContainerCfg.Float: true` takes the container out of flow — siblings lay
out as if it were absent — and positions it over the tree. `FloatAnchor`
is the point on the anchor it ties to (the nearest non-float ancestor, or
the window for a top-level float such as a dialog); `FloatTieOff` is which
point of the float itself sits on that anchor point (both zero:
top-left). `FloatOffsetX`/`FloatOffsetY` shift the tied position, and
`FloatAutoFlip` mirrors the float to the opposite side when it would cross
the window edge. Among floats, `FloatZIndex` stacks them: higher draws on
top, equal values keep declaration order.

---

## ExpandPanel

`gui.ExpandPanel(gui.ExpandPanelCfg{...})` is a collapsible accordion section.
The `Head` view is always visible. `Content` reveals when `Open` is true.

```go
gui.ExpandPanel(gui.ExpandPanelCfg{
    ID:   "details",
    Open: app.DetailsOpen,
    Head: gui.Label("Advanced options", t.TextStyleTitleSmall),
    Content: gui.Column(gui.ContainerCfg{
        Sizing:  gui.FillFit,
        Padding: gui.NoPadding, // the panel's PaddingContent insets the body
        Content: []gui.View{
            optionRows...,
        },
    }),
    OnToggle: func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).DetailsOpen = !gui.State[App](ctx.Window).DetailsOpen
    },
})
```

The panel does not flip itself: `OnToggle` runs on a click on the header, or on
Space or Enter with focus, and you change the state behind `Open`. Without
`OnToggle` the header does nothing. `Sizing` defaults to `FillFit`.

Stack multiple `ExpandPanel` widgets in a `Column` to build a full accordion. To
keep one panel open at a time, hold the open panel's ID in app state, set each
`Open` to `app.Open == id`, and set `app.Open` in `OnToggle`.

`DisclosureOpen` and `DisclosureClosed` (`gui.IconCfg`) replace the triangle at
the header's trailing edge, for example with `gui.IconMinus` and `gui.IconPlus`.

---

## Splitter

`gui.Splitter(gui.SplitterCfg{...})` divides space between two panes with a
draggable handle. `SplitterHorizontal` puts the panes side by side (first on the
left); `SplitterVertical` stacks them (first on top). `Ratio` is the first
pane's share of the space beside the handle.

```go
gui.Splitter(gui.SplitterCfg{
    ID:                  "editor-preview",
    Focusable:  true,
    Orientation:         gui.SplitterVertical,
    Sizing:              gui.FillFill,
    Ratio:               gui.SomeF(app.SplitRatio), // 0.0–1.0
    ShowCollapseButtons: true,
    Collapsed:           app.SplitCollapsed,
    OnChange: func(ratio float32, collapsed gui.SplitterCollapsed, ctx gui.EventCtx) {
        a := gui.State[App](ctx.Window)
        a.SplitRatio = ratio
        a.SplitCollapsed = collapsed
    },
    First: gui.SplitterPaneCfg{
        MinSize: 110,
        Content: []gui.View{editorView},
    },
    Second: gui.SplitterPaneCfg{
        MinSize: 90,
        Content: []gui.View{previewView},
    },
})
```

The ratio and collapsed state live in your own state struct — go-gui does not
own them. `OnChange` runs on each pointer move of a drag, so pass the values
back as `Ratio` and `Collapsed`, or the handle snaps back. It also runs for key
presses and collapse button clicks, and its ctx has no Layout.

`MinSize` and `MaxSize` (pixels, along the split axis) bound the ratio; a
`MaxSize` of 0 is no limit. A pane collapses only if `Collapsible` is set, to
`CollapsedSize` (0 is fully). `ShowCollapseButtons` adds a button on the handle
for each collapsible pane.

With `Focusable` and an `ID`, the arrows along the split axis move the handle by
`DragStep` (Shift: `DragStepLarge`), Home/End collapse the first/second pane,
and Enter or Space toggles the collapse. The Home/End/Enter keys need
`Collapsible` on the pane; they work without `ShowCollapseButtons`.

---

## SidePanel

`gui.SidePanel(gui.SidePanelCfg{...})` is an animated slide-out side panel. It
is typically placed as the first child of a `Row`, beside the main content area.

```go
gui.Row(gui.ContainerCfg{
    Sizing:  gui.FillFixed,
    Height:  500,
    Padding: gui.NoPadding,
    Content: []gui.View{
        gui.SidePanel(gui.SidePanelCfg{
            ID:    "nav",
            Open:  app.NavOpen,
            Width: 220,
            Content: []gui.View{navItems},
        }),
        mainContent,
    },
})
```

Flip `app.NavOpen` in any `OnClick` to animate open/close. The panel starts in
the state of `Open`, with no animation on the first frame. `Width` (default 250)
is the open width. The slide is a 300 ms tween by default. To use the spring
instead, set `TweenEasing` and leave `TweenDuration` at zero.

For a panel on the right, put it last in the `Row` and set
`Side: gui.PanelSideEnd`. Its content then stays at the outer edge while it
slides, so the panel slides in from the window edge. The side is logical: under
right-to-left text the end is the left side.

---

## Scrollable containers

Any `Row`/`Column` `ContainerCfg` clips and scrolls when `Scrollable: true` with
a bounded height. An empty `ID` takes an auto-generated one. Use this when the
content list is long but the available space is fixed.

```go
gui.Column(gui.ContainerCfg{
    ID:         "log-panel",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     240,
    Content:    logLineViews,
})
```

`Scrollable: true` registers the container with the scroll system so the
framework tracks its offset. `ContainerCfg.DragScroll` pans on content drag
(requires `Scrollable`); `OnMouseScroll` takes the wheel with no `Scrollable`
needed; `A11YValue` reports a custom range value to screen readers. See
[Focus and Scrolling](Focus-and-Scrolling) for programmatic scroll control.

`ContainerCfg.ScrollLinkX` makes a container that does not scroll follow the
sideways scroll of one that does. It names the scrolling container by its
effective ID. The linking container's children move sideways with that
container's content: a frozen header above a grid's rows uses it, so each header
stays above its column. Set `Clip` on the linking container, and give it the
same axis and side padding as the scrolling one. Keep both in the same layer,
for example both in the main tree or both in one dialog: a floating layer is
laid out after the main tree, so a main-tree container cannot follow a container
inside a popup. A wheel or trackpad scroll over it scrolls the linked container.
The offset is read after it was corrected for the frame, so the two never drift
apart, not even during a window resize.

```go
// linkedGrid puts a header above rows that scroll sideways. The build is
// deferred with ViewFunc, so EffID resolves "grid" in the scope the grid
// really sits in; resolved while the parent builds its content, it would
// miss the parent's ID.
func linkedGrid(header gui.View, rows []gui.View) gui.View {
    return gui.ViewFunc(func(w *gui.Window) gui.View {
        return gui.Column(gui.ContainerCfg{
            ID:     "grid",
            Sizing: gui.FillFill,
            Content: []gui.View{
                gui.Column(gui.ContainerCfg{
                    Sizing:      gui.FillFit,
                    Clip:        true,
                    ScrollLinkX: gui.ScopeID(w.EffID("grid"), "rows"),
                    Content:     []gui.View{header},
                }),
                gui.Column(gui.ContainerCfg{
                    ID:         "rows",
                    Scrollable: true,
                    Sizing:     gui.FillFill,
                    Content:    rows,
                }),
            },
        })
    })
}
```

`Window.ScrollWindow` keeps the first or last cells of a row in place while the
others scroll sideways. `Table` (`FreezeColumns`) and `DataGrid` (`Pin`) are
built with it. The scroll container states how wide a row is with
`ScrollExtentX`, and how narrow one can be with `ScrollExtentMin`. It then keeps
its rows in place, and each window moves its own content. Set `Border` when the
cells of a row overlap by a border.

```go
// frozenRows shows rows whose first cell stays in place. Each row is a
// 100px cell and 800px of cells that scroll.
func frozenRows(first []gui.View, rest [][]gui.View) gui.View {
    return gui.ViewFunc(func(w *gui.Window) gui.View {
        rows := make([]gui.View, 0, len(first))
        for i := range first {
            rows = append(rows, gui.Row(gui.ContainerCfg{
                Sizing:     gui.FillFit,
                MaxWidth:   900,
                Padding:    gui.NoPadding,
                Spacing:    gui.NoSpacing,
                SizeBorder: gui.NoBorder,
                Content: []gui.View{
                    first[i],
                    w.ScrollWindow(gui.ScrollWindowCfg{
                        ScrollID: w.EffID("rows"),
                        Content:  rest[i],
                        MinWidth: 80,
                        MaxWidth: 800,
                    }),
                },
            }))
        }
        return gui.Column(gui.ContainerCfg{
            ID:              "rows",
            Scrollable:      true,
            Sizing:          gui.FillFill,
            ScrollExtentX:   900,
            ScrollExtentMin: 180,
            Content:         rows,
        })
    })
}
```

A container whose content grows with the width it gets, such as rows that fill
it, would hold a parent of `Fit` width at that width: the parent measures the
grown content and stays wide. `FitWidth` sets the width the container counts as
when its parent measures it, so a `Fit` parent sizes to it. The container itself
still takes the width its `Sizing` gives it and shares a row with its `Fill`
siblings as before. Use it on a container that scrolls or clips, since content
wider than `FitWidth` otherwise spills over its neighbours. `DataGrid` sets it
on its body, so its flex columns do not widen a `Fit` parent.

(`OverflowPanel` is a different widget — a row that hides overflowing items
behind a dropdown menu — not the scroll container.)

The sizing rules are written down in `docs/specs/layout-sizing-rules.md` and
checked by the opt-in `DebugLayoutInvariants` category: children outside a
non-clipping parent's bounds, min above max, and undistributed `Fill` space are
reported, as is a `Fixed` axis that discards a stated `Min`/`Max`.

---

## DockPanel

`gui.DockPanel(gui.DockPanelCfg{...})` provides IDE-style dockable panels: areas
that can be split, merged, and rearranged by dragging tabs between them at
runtime.

The layout tree is a `*gui.DockNode` stored in your state. The framework calls
`OnLayoutChange` whenever the user rearranges panels so you can persist the new
arrangement.

```go
// initial layout: left sidebar + main split (editor on top, terminal below)
func initialLayout() *gui.DockNode {
    return gui.DockSplit("root", gui.DockSplitHorizontal, 0.2,
        gui.DockPanelGroup("left", []string{"explorer"}, "explorer"),
        gui.DockSplit("right", gui.DockSplitVertical, 0.75,
            gui.DockPanelGroup("editor-area", []string{"editor"}, "editor"),
            gui.DockPanelGroup("bottom", []string{"terminal"}, "terminal"),
        ),
    )
}

// in the view function
gui.DockPanel(gui.DockPanelCfg{
    ID:     "main-dock",
    Root:   app.DockRoot,
    Panels: dockPanels(),
    OnLayoutChange: func(root *gui.DockNode, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).DockRoot = root
    },
    OnPanelSelect: func(groupID, panelID string, ctx gui.EventCtx) {
        a := gui.State[App](ctx.Window)
        a.DockRoot = gui.DockTreeSelectPanel(a.DockRoot, groupID, panelID)
    },
})
```

`dockPanels()` returns `[]gui.DockPanelCfg`, each with an `ID` and a `View`
factory. The view factory is called each frame only for visible panels.

The tree is plain data: `DockTreeAddTab`, `DockTreeRemovePanel`,
`DockTreeSelectPanel`, `DockTreeMovePanel`, `DockTreeSplitAt` and
`DockTreeWrapRoot` return a new root, `DockTreeFindGroupByPanel`,
`DockTreeFindGroupByID` and `DockTreeCollectPanelNodes` look nodes up, and
`DockNodeSanitize` repairs a tree loaded with `json.Unmarshal` in place.

---

## RotatePanel

`gui.RotatePanel(gui.RotatePanelCfg{...})` rotates its single child by a
multiple of 90°. `QuarterTurns: 1` is 90° clockwise, `2` is 180°, `3` is 270°.

```go
gui.RotatePanel(gui.RotatePanelCfg{
    QuarterTurns: 1,
    Content: gui.Label("Rotated label", gui.CurrentTheme().TextStyleBody),
})
```

Useful for vertical axis labels in charts or sideways tab strips.
