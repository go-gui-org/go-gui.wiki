# Navigation Widgets

Navigation widgets give users structural orientation — where they are, how to
move between sections, and how to invoke commands.

---

## Breadcrumb

`gui.Breadcrumb(gui.BreadcrumbCfg{...})` renders a navigational trail of
clickable segments. `Selected` marks the current crumb (the last enabled one
when unset or unknown); it has its own text style, but every enabled crumb, the
selected one too, calls `OnSelect` when clicked.

```go
gui.Breadcrumb(gui.BreadcrumbCfg{
    ID: "nav",
    Items: []gui.BreadcrumbItemCfg{
        gui.NewBreadcrumbItem("home", "Home", nil),
        gui.NewBreadcrumbItem("docs", "Docs", nil),
        gui.NewBreadcrumbItem("api",  "API Reference", nil),
    },
    Selected: app.BreadcrumbSelected,
    OnSelect: func(id string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).BreadcrumbSelected = id
    },
})
```

The control keeps no state: set `Selected` in `OnSelect`. Crumbs after the
selected one stay in the trail. With `Focusable` and an `ID`, Left, Right, Home
and End move to a crumb and Enter and Space call `OnSelect` again. An item's
`Content` shows in a panel under the trail while it is selected.

---

## TabBar

`gui.TabBar(gui.TabBarCfg{...})` renders a row of tabs. It draws no content: the
app builds the view for the selected tab. The tab strip is one tab stop, and can
be made reorderable by drag-and-drop.

```go
gui.TabBar(gui.TabBarCfg{
    ID: "main-tabs",
    Items: []gui.TabBarItem{
        {ID: "overview", Label: "Overview"},
        {ID: "settings", Label: "Settings"},
    },
    Selected: app.ActiveTab,
    OnSelect: func(id string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).ActiveTab = id
    },
})
```

`Variant` selects the look: `TabUnderline` (the default), `TabLifted` (folder
tabs that open into the content below) or `TabBoxed` (filled boxes). `TabWidth`
sets the tab widths: `TabWidthContent` (the default), `TabWidthEqual` (all as
wide as the widest) or `TabWidthStretch` (the tabs share the strip). `Overflow`
sets what happens when the tabs do not fit: `TabScroll` (the default), `TabMenu`
(a menu of the rest; the selected tab stays) or `TabShrink` (narrower tabs, down
to `MinTabWidth`). With `TabMenu`, Alt+Down opens the menu and Escape closes it.
`Leading` and `Trailing` put your views at the two ends of the bar, such as a
"new tab" button. They stay in place when the tabs scroll or overflow.

`TabControl` was an earlier design and is not recommended. It is kept for
compatibility. Use `TabBar` instead. If you meet it: `Selected` holds the tab ID
and the control keeps no state, so set it in `OnSelect`. An empty or unknown
`Selected`, or a disabled tab, shows the first enabled tab. Only the selected
tab's `Content` is built. The keys (arrows, Home, End, Enter, Space) need
`Focusable` and an `ID`.

To allow drag-to-reorder:

```go
gui.TabBar(gui.TabBarCfg{
    // ...
    Reorderable: true,
    OnReorder: func(movedID, beforeID string, ctx gui.EventCtx) {
        a := gui.State[App](ctx.Window)
        from, to := gui.ReorderIndices(tabIDs(a.Tabs), movedID, beforeID)
        if from >= 0 {
            sliceMove(&a.Tabs, from, to)
        }
    },
})
```

---

## Menubar

`gui.Menubar(w, gui.MenubarCfg{...})` renders an application menu bar from a
flat `Items []gui.MenuItemCfg` list. Submenus nest via the `Submenu` field.

Menu items bind to the window's command registry: set `CommandID` to the
registered command's ID and the item inherits its label, shortcut hint, and
enable/disable state automatically. For standalone behavior, set `Action`
directly on the item:

```go
gui.Menubar(w, gui.MenubarCfg{
    ID: "main-menu",
    Items: []gui.MenuItemCfg{
        {ID: "file", Text: "File", Submenu: []gui.MenuItemCfg{
            {ID: "file.new", Text: "New", CommandID: "file.new"},
            {ID: "file.open", Text: "Open", CommandID: "file.open"},
            gui.MenuSeparator(),
            {ID: "file.quit", Text: "Quit", CommandID: "app.quit"},
        }},
    },
})
```

Items can be nested: set `Submenu` on a `MenuItemCfg` to create a submenu.

Check and radio items: `gui.MenuItemCheck(id, text, checked)` and
`gui.MenuItemRadio(id, text, checked)`. A menu that holds one gives every item a
gutter, and a checked item shows a check mark or a dot. The app owns `Checked`:
flip it in the item's `Action` and build the items from that state. A pick
closes the menu. The native macOS menubar does not show the mark yet.

Choosing an item runs its `Action`, then `MenubarCfg.Action` with the item's
`ID`; neither gets a `Layout`. A click on an item with a `Submenu` opens it and
calls the actions too, and the menu stays open; a leaf item closes it. Item IDs
must be unique across the whole tree, or `Menubar` panics. There is no
`Disabled` field on an item: an item bound to a `CommandID` is disabled while
the command's `CanExecute` returns false. The bar is focusable: Left/Right move
along it, Up/Down move in a submenu, Enter and Space choose, Escape closes.
`Radius` is not read; use `RadiusBorder` for the bar and `RadiusSubmenu` for the
panes.

---

## ContextMenu

`gui.ContextMenu(w, gui.ContextMenuCfg{...})` wraps any view and attaches a
right-click menu to it.

```go
gui.ContextMenu(w, gui.ContextMenuCfg{
    ID: "row-ctx",
    Items: []gui.MenuItemCfg{
        {ID: "row.edit", Text: "Edit", Action: func(item *gui.MenuItemCfg, ctx gui.EventCtx) {
            onEdit(ctx)
        }},
        {ID: "row.delete", Text: "Delete", Action: func(item *gui.MenuItemCfg, ctx gui.EventCtx) {
            onDelete(ctx)
        }},
    },
    Content: []gui.View{
        rowView,
    },
})
```

Menu items take `Action func(*gui.MenuItemCfg, gui.EventCtx)` for standalone
behavior, or `CommandID` to bind to the window's command registry (inheriting
label, shortcut hint, and enable/disable state).

A right press on the content opens the menu at the pointer; any other press
closes it. `OnAnyClick` runs first on a press of any button, and if it consumes
the event the menu does not open. `ContextMenuCfg.Action` runs with the chosen
item's ID, after the item's own `Action`. `Padding`, `Width`, `Height`,
`Sizing`, `HAlign` and `VAlign` shape the wrapper around `Content`, not the
menu. Item IDs must be unique across the tree.

---

## SidePanel

`gui.SidePanel(gui.SidePanelCfg{...})` is an animated slide-out panel — the
equivalent of a navigation drawer. It is controlled by an `Open bool` field in
your state. The content is laid out once, at the open width, and the moving box
only reveals it, so wrapped text does not re-wrap while the panel slides.

```go
gui.Row(gui.ContainerCfg{
    Sizing:  gui.FillFixed,
    Height:  400,
    Padding: gui.NoPadding,
    Content: []gui.View{
        gui.SidePanel(gui.SidePanelCfg{
            ID:    "nav-sidebar",
            Open:  app.SidePanelOpen,
            Width: 220,
            Content: []gui.View{
                gui.Label("Navigation", gui.TextStyle{}),
                // nav items...
            },
        }),
        gui.Column(gui.ContainerCfg{
            Sizing:  gui.FillFill,
            Content: []gui.View{mainContent},
        }),
    },
})
```

Toggle the sidebar by flipping `app.SidePanelOpen` in an `OnClick` callback. The
animation runs automatically.

---

## CommandPalette

`gui.CommandPalette(gui.CommandPaletteCfg{...})` opens a fuzzy-search palette
over the registered command registry. It integrates with go-gui's keyboard
command system (see [Advanced](Advanced)) and is typically triggered via a
keyboard shortcut.

```go
gui.CommandPalette(gui.CommandPaletteCfg{
    ID:    "palette",
    Items: app.PaletteItems, // []gui.CommandPaletteItem
    OnAction: func(id string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).PaletteSelection = id
    },
})
```

Control it with `gui.CommandPaletteToggle(id, w)`,
`gui.CommandPaletteShow(id, w)`, `gui.CommandPaletteDismiss(id, w)` and
`gui.CommandPaletteIsVisible(id, w)`. A menu item or shortcut that opens the
palette calls `Show`; `Toggle` flips whatever state it finds.

---

## Menu

There is no standalone `gui.Menu` factory — the columnar menu is built
internally by `Menubar` and `ContextMenu` from their `Items`. To show a popup
menu, use `ContextMenu` (right-click trigger) or a `Menubar` with `Items`
directly:

```go
gui.Menubar(w, gui.MenubarCfg{
    ID: "file-menu",
    Items: []gui.MenuItemCfg{
        {ID: "file.new", Text: "New", CommandID: "file.new"},
        {ID: "file.open", Text: "Open", CommandID: "file.open"},
        gui.MenuSeparator(),
        {ID: "file.exit", Text: "Exit", CommandID: "file.exit"},
    },
})
```

`MenuItemCfg` binds to commands via `CommandID` (inheriting label, shortcut
hint, and enable/disable state) or takes a custom
`Action func(*MenuItemCfg, gui.EventCtx)`. `gui.MenuSeparator()` inserts a
separator line between groups of items. Submenus are built with the `Submenu`
field.

For native OS menus, see the native menu backend (`gui/backend/nativemenu/`).
For right-click convenience, see [ContextMenu](#contextmenu).
