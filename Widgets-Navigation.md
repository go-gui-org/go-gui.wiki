# Navigation Widgets

Navigation widgets give users structural orientation — where they are, how to
move between sections, and how to invoke commands.

---

## Breadcrumb

`gui.Breadcrumb(gui.BreadcrumbCfg{...})` renders a navigational trail of
clickable segments. The last item is typically the current location and rendered
non-clickably.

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

---

## TabControl

`gui.TabControl(gui.TabControlCfg{...})` renders a row of tabs above a content
panel. Tabs are keyboard-accessible and can be made reorderable by
drag-and-drop.

```go
gui.TabControl(gui.TabControlCfg{
    ID:       "main-tabs",
    Focusable:  true,
    Sizing:   gui.FillFit,
    Items: []gui.TabItemCfg{
        gui.NewTabItem("overview", "Overview", []gui.View{
            gui.Label("Overview content", gui.TextStyle{}),
        }),
        gui.NewTabItem("settings", "Settings", []gui.View{
            gui.Label("Settings content", gui.TextStyle{}),
        }),
    },
    Selected: app.ActiveTab,
    OnSelect: func(id string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).ActiveTab = id
    },
})
```

To allow drag-to-reorder:

```go
gui.TabControl(gui.TabControlCfg{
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

`gui.Menubar(w, gui.MenubarCfg{...})` renders an application menu bar. Each
entry is a `Menu` with nested `MenuItem` values.

Menu items bind to the window's command registry: set `CommandID` to the
registered command's ID and the item inherits its label, shortcut hint, and
enable/disable state automatically. For standalone behavior, set `Action`
directly on the item:

```go
gui.Menubar(w, gui.MenubarCfg{
    Menus: []gui.MenuCfg{
        {
            Label: "File",
            Items: []gui.MenuItemCfg{
                {ID: "file.new",  Text: "New",  CommandID: "file.new"},
                {ID: "file.open", Text: "Open", CommandID: "file.open"},
                gui.MenuSeparator(),
                {ID: "file.quit", Text: "Quit", CommandID: "app.quit"},
            },
        },
    },
})
```

Items can be nested: set `Submenu` on a `MenuItemCfg` to create a submenu.

---

## ContextMenu

`gui.ContextMenu(w, gui.ContextMenuCfg{...})` wraps any view and attaches a
right-click menu to it.

```go
gui.ContextMenu(w, gui.ContextMenuCfg{
    ID: "row-ctx",
    Items: []gui.MenuItemCfg{
        {Label: "Edit",   OnClick: onEdit},
        {Label: "Delete", OnClick: onDelete},
    },
    Content: []gui.View{
        rowView,
    },
})
```

---

## Sidebar

`w.Sidebar(gui.SidebarCfg{...})` is an animated slide-out panel — the equivalent
of a navigation drawer. It is controlled by an `Open bool` field in your state.

```go
gui.Row(gui.ContainerCfg{
    Sizing:  gui.FillFixed,
    Height:  400,
    Padding: gui.NoPadding,
    Content: []gui.View{
        w.Sidebar(gui.SidebarCfg{
            ID:    "nav-sidebar",
            Open:  app.SidebarOpen,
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

Toggle the sidebar by flipping `app.SidebarOpen` in an `OnClick` callback. The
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

Control it with `gui.CommandPaletteToggle(id, w)`, `gui.CommandPaletteShow(id, w)`,
`gui.CommandPaletteDismiss(id, w)` and `gui.CommandPaletteIsVisible(id, w)`. A
menu item or shortcut that opens the palette calls `Show`; `Toggle` flips
whatever state it finds.

---

## Menu

`gui.Menu(gui.MenuCfg{...})` renders a standalone popup menu. It contains
`MenuItem` children and can be shown programmatically or attached to a
right-click trigger via `ContextMenu`.

```go
gui.Menu(gui.MenuCfg{
    ID: "file-menu",
    Items: []gui.MenuItemCfg{
        {ID: "file.new",  Text: "New",  CommandID: "file.new"},
        {ID: "file.open", Text: "Open", CommandID: "file.open"},
        gui.MenuSeparator(),
        {ID: "file.exit", Text: "Exit", CommandID: "file.exit"},
    },
})
```

`MenuItem` binds to commands via `CommandID` (inheriting label, shortcut hint,
and enable/disable state) or takes a custom
`Action func(*MenuItemCfg, gui.EventCtx)`. `gui.MenuSeparator()` inserts a
separator line between groups of items. Submenus are built with the `Submenu`
field.

For native OS menus, see the native menu backend (`gui/backend/nativemenu/`).
For right-click convenience, see [ContextMenu](#contextmenu).
