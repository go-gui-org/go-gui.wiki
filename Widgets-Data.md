# Data Widgets

Data widgets display and manipulate structured datasets. Go-gui's data layer is
built for production scale: DataGrid virtualizes rendering so a million-row
table uses the same resources as a ten-row one.

---

## Table

`gui.Table(gui.TableCfg{...})` renders a static data table. It is the right
choice for smaller datasets where every row is always visible.

Set `RawData` for plain string data. The first row is the header:

```go
gui.Table(gui.TableCfg{
    ID: "results",
    RawData: [][]string{
        {"Name", "Score", "Date"},
        {"Alice", "95", "2026-01-04"},
        {"Bob", "87", "2026-01-05"},
    },
    ColumnAlignments: []gui.HorizontalAlign{
        gui.HAlignStart, gui.HAlignEnd, gui.HAlignStart,
    },
    Sizing: gui.FillFit,
})
```

For per-cell control (alignment, text style, rich text, click handlers), set
`Data` to `[]gui.TableRowCfg`. Each row holds `[]gui.TableCellCfg`; mark header
cells with `HeadCell: true`. When `RawData` is set, `Data` is ignored.
`gui.TableCfgFromData([][]string)` builds a `TableCfg` from string rows,
`gui.TableCfgFromCSV(string)` parses CSV text into one, and `gui.TH(value)` /
`gui.TD(value)` build a header or data cell for hand-written rows.

Column widths are measured from the content. `ColumnWidthDefault` and
`ColumnWidthMin` bound them. The table has no column sort; use DataGrid for
sorting. `TableCfg.SizeBorder` is a plain `float32` applied as-is (`0` = no
borders), unlike other widgets where it is a `gui.Border`.

A table takes the width its `Sizing` gives it; the default is `FillFit`, the
width of its parent. When the columns are wider, the table scrolls sideways on
its own and shows a horizontal scrollbar. With `FreezeHeader: true` the header
stays at the top but moves sideways with the rows, so each header stays above
its column, and the vertical scrollbar stays at the table's right edge. A wheel
or trackpad scroll over the header scrolls the rows. A `Fit` width grows the
table to its columns instead, so it never scrolls sideways. `Scrollbar` applies
to both scrollbars.

`FreezeColumns: n` keeps the first n columns in place while the others scroll
sideways: the left-most ones, or the right-most under RTL. It counts data
columns, and the row header (`RowHeader: true`) stays with them.
`FreezeRowHeader: true` keeps the row header in place on its own. Both are off
by default and work with or without `FreezeHeader`. Without cell borders a thin
line marks the edge of the frozen part. A count that covers every column
freezes none. A table too narrow for its frozen columns scrolls them away first,
so every column can be reached.

---

## DataGrid

`datagrid.New(w, datagrid.DataGridCfg{...})` is the high-capability data grid.
It virtualizes row rendering — only visible rows are laid out and drawn — so it
handles large datasets without manual tuning.

Feature summary:

- Virtual rows (only visible rows rendered)
- Multi-column sort
- Per-column filters
- Row selection (single or multi)
- Inline cell editing
- Pagination
- Export to CSV, TSV, XLSX, PDF
- Async data sources

The grid takes focus by default like every other input control;
`FocusDisabled: true` opts out. `DataGridCfg.ID` is required. Selected rows fill
from `ColorsRow.Selected` (hover derives one lightness step from it); sort and
filter values construct with the `GridSortAsc` constant, the `GridSortDir` type,
and `GridFilter`.

```go
datagrid.New(w, datagrid.DataGridCfg{
    ID:    "orders",
    Sizing: gui.FillFill,
    Columns: []datagrid.GridColumnCfg{
        {
            ID:       "order_id",
            Title:    "Order #",
            Width:    gui.SomeF(100),
            Sortable: true,
        },
        {
            ID:         "customer",
            Title:      "Customer",
            Width:      gui.SomeF(200),
            Flex:       1,
            Sortable:   true,
            Filterable: true,
        },
        {
            ID:       "total",
            Title:    "Total",
            Width:    gui.SomeF(100),
            Align:    gui.HAlignEnd,
            Sortable: true,
        },
    },
    Rows: app.OrderRows, // []datagrid.GridRow
    OnSelectionChange: func(sel datagrid.GridSelection, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).SelectedOrders = sel.SelectedRowIDs
    },
})
```

The factory is `datagrid.New(w, ...)` from the `gui/datagrid` package. It takes
the window because the grid needs window services for async operations.

Like a table, a grid takes the width its `Sizing` gives it (default `FillFill`)
and scrolls sideways when its columns are wider. The header, the filter row and
the frozen top rows stay at the top and move sideways with the rows;
`FreezeHeader: new(false)` lets the header and the filter row scroll away
instead. The toolbar does not move. A `Fit` width grows the grid to its columns
instead.

A column with `Flex` above 0 grows into the width the columns leave free, so a
wide grid shows no empty space after its last column. Flex columns share that
width in proportion to their `Flex`. `Width` is the narrowest a flex column
gets: the grid scrolls sideways only when the widths do not fit. A flex column
has no upper limit unless `MaxWidth` sets one; a double-click auto-fit still
stops at 600, as for other columns. When the user resizes a flex column by
hand, it keeps that width and stops growing. A `Fit` grid, or a grid inside a
container of `Fit` width, shares the width its toolbar, a pager, `MinWidth` or a
wider neighbour give it past its columns; the shares do not make it any wider.

`ShowQuickFilter`, `ShowColumnChooser` and `ShowCRUDToolbar` share one toolbar
line above the header; when they do not fit, the CRUD buttons move to a second
line. The Columns button opens a popup with one switch per column, in the
theme's popover look; it scrolls past `ColumnChooserMaxHeight` (default 320).
`SizeBorderFilter` sets the border of the filter row's inputs; `gui.NoBorder`
shows plain cells. An app can build its own toolbar from the controlled `Query`
and `HiddenColumnIDs` instead (`examples/data_grid_toolbar/`).

A column with `Pin: datagrid.GridColumnPinLeft` stays at the start of the grid
while the others scroll sideways, and one with `GridColumnPinRight` stays at its
end. Under RTL the start is the right edge. The header, the filter row, the
frozen top rows and the data rows keep their pinned cells, and a group header
stays in view. Set `OnColumnPinChange` to show a pin button in the header of a
hovered column; the app stores the new value and sets it as `Pin`. A grid too
narrow for its pinned columns scrolls them away first.

A row with an `Editable` column goes into edit mode on a double-click on an
editable cell, or on F2 for the selected row. Each change is written as it is
made, to `OnCellEdit` or to the CRUD working copy. An editor looks like the cell
it replaces: it uses the font and size of the cell's text and its padding, and
fits the column. A right-aligned column is edited from the left. Enter keeps
what was entered
and ends the edit; a select keeps Enter for its list. Escape puts back the value
the cell had when the edit started and ends the edit; an open list or calendar
closes first. The edit also ends when the focus leaves the row's editors. Escape
takes back only the cell it is pressed in: the CRUD Cancel button drops every
unsaved change.

### Editors

`Editor` on a `datagrid.GridColumnCfg` picks the editor an `Editable` column
opens on its cells. Every editor reads the cell's stored value and writes a
string back.

| Editor                         | What the user gets           | Reads                                    | Writes                                  |
| ------------------------------ | ---------------------------- | ---------------------------------------- | --------------------------------------- |
| `GridCellEditorText` (default) | A text field                 | The cell's text                          | The text as typed                       |
| `GridCellEditorSelect`         | A list of `EditorOptions`    | The cell's value, selected in the list   | The option picked                       |
| `GridCellEditorDate`           | A date field with a calendar | `M/D/YYYY`, `YYYY-MM-DD` or RFC 3339     | `M/D/YYYY`                              |
| `GridCellEditorCheckbox`       | A checkbox                   | Checked for `EditorTrueValue`, see below | `EditorTrueValue` or `EditorFalseValue` |

A select with no `EditorOptions` lists only the cell's current value. The date
field shows the locale's short date with leading zeros, `03/04/2023` in English
and `04.03.2023` in German. A row the CRUD toolbar's Add button adds starts with
each column's `DefaultValue`.

A checkbox writes `true` and `false` unless `EditorTrueValue` and
`EditorFalseValue` say otherwise. A cell shows checked when it holds
`EditorTrueValue`, unchecked when it holds `EditorFalseValue`, ignoring case and
surrounding spaces. Any other value shows checked when it is `1`, `true`, `yes`,
`y` or `on`.

A column with `Editor: datagrid.GridCellEditorDate` is a date column, also when
it is not `Editable`. Its date editor writes `M/D/YYYY`, and the grid shows each
date in the locale's short date: `3/4/2023` in English, `4.3.2023` in German.
Group headers and the double-click auto-fit use the shown date too. Rows group
by day, so one date stored in two spellings, such as `3/4/2023` and
`2023-03-04`, or with a time, is one group. A value that is not a date shows as
stored. Every date column and its editor use the active locale's short date: a
column has no date format of its own. With an `InMemoryDataSource`, the grid's
filter and sort treat the column as dates:

- **Filter.** The filter row and the quick filter find a date by its stored
  value or by its shown date, with or without leading zeros. In German, `04.03`
  and `4.3` both find `3/4/2023`. It is a text match, so `4.3` also finds
  `14.3.2023`. A `GridFilter` with `Op: "equals"` whose text is a shown date
  finds that day only, however the cell stores it. In French, `3/4/2023` then
  finds April 3, not March 4 stored as `3/4/2023`.
- **Sort.** Dates sort by day. Values that are not dates, empty cells included,
  come after all dates. Descending reverses the whole order.

The grid never changes the stored value: `CellFormat`, copy and export see it as
stored, such as `2023-03-04`. An edit sends `OnCellEdit` the editor's
`M/D/YYYY`. A grid given plain `Rows` leaves filtering and sorting to the
app. To match what the cells show, take `loc := gui.CurrentLocale()` and format
a date with `loc.FormatDate(t, loc.Date.ShortDate)`. The ORM data source filters
and sorts as the database stores the dates.

### Async data sources

Back a `DataGrid` with an asynchronous data source — paged server results, a
database, or any custom backend.

`DataGrid` accepts data through three mutually-exclusive fields on
`DataGridCfg`. Priority: `DataSource` > `RowsData` > `Rows`.

| Tier | Field        | Type                  | When to use                                                                                         |
| ---- | ------------ | --------------------- | --------------------------------------------------------------------------------------------------- |
| 1    | `RowsData`   | `[]map[string]string` | Prototypes, tiny datasets. Columns auto-generated from first row's keys. Capped at 100,000 entries. |
| 2    | `Rows`       | `[]GridRow`           | Explicit row IDs, full control over cell values. All rows held in memory.                           |
| 3    | `DataSource` | `DataGridDataSource`  | Paged/remote data. Lazy loading, filtering, sorting, and CRUD all happen outside the grid.          |

The rest of this section covers tier 3.

#### The DataGridDataSource interface

```go
// File: gui/datagrid/data_source.go

type DataGridDataSource interface {
    Capabilities() GridDataCapabilities
    FetchData(req GridDataRequest) (GridDataResult, error)
    MutateData(req GridMutationRequest) (GridMutationResult, error)
}
```

Three methods:

- **`Capabilities()`** — declares what the source supports (pagination style,
  whether row counts are known, which CRUD operations are available). Called on
  the main goroutine before every fetch.

- **`FetchData()`** — called from a background goroutine. Receives the page
  request, query state (filters, sorts, quick-filter), and an abort signal.
  Returns a page of rows.

- **`MutateData()`** — called from a background goroutine when the user creates,
  updates, or deletes rows via the CRUD toolbar or inline editing. Receives the
  mutation kind, affected rows, cell edits, and an abort signal.

Supporting types:

```go
type GridDataCapabilities struct {
    SupportsCursorPagination bool
    SupportsOffsetPagination bool
    SupportsNumberedPages    bool
    RowCountKnown            bool
    SupportsCreate           bool
    SupportsUpdate           bool
    SupportsDelete           bool
    SupportsBatchDelete      bool
}

type GridDataRequest struct {
    Page      GridPageRequest      // cursor or offset
    Signal    *GridAbortSignal     // check IsAborted() to stop work
    Query     GridQueryState       // filters + sorts + quick-filter
    GridID    string
    RequestID uint64               // monotonically increasing
}

type GridDataResult struct {
    NextCursor    string
    PrevCursor    string
    Rows          []GridRow
    RowCount      int               // -1 when unknown
    ReceivedCount int
    HasMore       bool
}
```

#### Quick start: InMemoryDataSource

For prototypes and small-to-medium datasets, `InMemoryDataSource` provides
filtering, sorting, cursor/offset pagination, and full CRUD without writing a
custom source.

```go
import (
    "github.com/go-gui-org/go-gui/gui"
    datagrid "github.com/go-gui-org/go-gui/gui/datagrid"
)

type App struct {
    Source datagrid.DataGridDataSource
}

func makeApp() *App {
    // Build row data once.
    rows := make([]datagrid.GridRow, 500)
    for i := range rows {
        rows[i] = datagrid.GridRow{
            ID:    fmt.Sprintf("row-%d", i),
            Cells: map[string]string{
                "name":  fmt.Sprintf("Item %d", i),
                "score": strconv.Itoa(i * 7 % 100),
            },
        }
    }

    src := datagrid.NewInMemoryDataSource(rows)
    src.DefaultLimit = 100     // rows per page (default 100)
    src.SupportsCursor = true  // cursor-based pagination (default)
    src.SupportsOffset = false // disable offset pagination
    src.LatencyMs = 80         // simulate network latency (0 = real production use)

    return &App{Source: src}
}
```

Wire it into the grid:

```go
func mainView(w *gui.Window) gui.View {
    app := gui.State[App](w)
    return datagrid.New(w, datagrid.DataGridCfg{
        ID:             "my-grid",
        Columns:        columns,
        DataSource:     app.Source,
        PaginationKind: datagrid.GridPaginationCursor,
        PageLimit:      100,
    })
}
```

`InMemoryDataSource` applies `Query.Filters`, `Query.Sorts`, and
`Query.QuickFilter` automatically. Filters ignore case, for every alphabet: `äp`
finds `Äpfel`, but `ap` does not. Mutations (create, update, delete) modify the
in-memory slice. Set `LatencyMs` > 0 to simulate async latency for development;
set it to 0 in production.

#### Custom data source

Implement `DataGridDataSource` directly when the data lives in a remote API,
database, or any custom store.

```go
type RESTDataSource struct {
    BaseURL string
}

func (s *RESTDataSource) Capabilities() datagrid.GridDataCapabilities {
    return datagrid.GridDataCapabilities{
        SupportsCursorPagination: true,
        RowCountKnown:            true,
        SupportsUpdate:           true,
    }
}

func (s *RESTDataSource) FetchData(
    req datagrid.GridDataRequest,
) (datagrid.GridDataResult, error) {
    // 1. Poll the abort signal so the grid can cancel stale requests.
    if req.Signal.IsAborted() {
        return datagrid.GridDataResult{}, errors.New("aborted")
    }

    // 2. Build the API request from req.Query and req.Page.
    cursor := ""
    if cp, ok := req.Page.(datagrid.GridCursorPageReq); ok {
        cursor = cp.Cursor
    }
    // ... HTTP call to s.BaseURL with cursor, filters, sorts ...

    // 3. Return the page.
    return datagrid.GridDataResult{
        Rows:          rows,
        NextCursor:    resp.NextCursor,
        RowCount:      resp.TotalCount,
        ReceivedCount: len(rows),
        HasMore:       resp.NextCursor != "",
    }, nil
}

func (s *RESTDataSource) MutateData(
    req datagrid.GridMutationRequest,
) (datagrid.GridMutationResult, error) {
    if req.Signal.IsAborted() {
        return datagrid.GridMutationResult{}, errors.New("aborted")
    }
    switch req.Kind {
    case datagrid.GridMutationUpdate:
        // ... HTTP PATCH with req.Edits ...
    case datagrid.GridMutationCreate:
        // ... HTTP POST with req.Rows ...
    case datagrid.GridMutationDelete:
        // ... HTTP DELETE with req.RowIDs ...
    }
    return datagrid.GridMutationResult{RowCount: newTotal}, nil
}
```

Key rules for `FetchData`:

- **Check `req.Signal.IsAborted()`** before expensive work and periodically
  during long operations. The grid cancels stale requests when the user pages
  quickly or changes filters.
- **`req.Page` is a sealed interface.** Type-switch on `GridCursorPageReq` (has
  `Cursor` and `Limit`) or `GridOffsetPageReq` (has `StartIndex` and
  `EndIndex`). Fall back to a default first page when neither matches.
- **`RowCount` = -1** when the total is unknown. The grid shows "?" in the
  status bar.
- **Return a proper `NextCursor`** for cursor pagination so the "next page"
  button works.

#### GridOrmDataSource

For SQL-backed grids, `GridOrmDataSource` wraps user-provided callback functions
with column validation, query normalization, and abort handling.

```go
src := &datagrid.GridOrmDataSource{
    Columns: []datagrid.GridOrmColumnSpec{
        {
            ID:              "name",
            DBField:         "full_name",
            QuickFilter:     true,
            Filterable:      true,
            Sortable:        true,
            CaseInsensitive: true,
        },
        {
            ID:      "score",
            DBField: "score",
            AllowedOps: []string{
                "equals", "contains",
            },
            Sortable: true,
        },
    },
    FetchFn: func(
        spec datagrid.GridOrmQuerySpec,
        signal *gg.GridAbortSignal,
    ) (datagrid.GridOrmPage, error) {
        if signal.IsAborted() {
            return datagrid.GridOrmPage{}, errors.New("aborted")
        }
        // Build and execute SQL from spec:
        //   spec.QuickFilter  → WHERE ... ILIKE
        //   spec.Filters      → WHERE clauses
        //   spec.Sorts        → ORDER BY
        //   spec.Limit/Offset → LIMIT / OFFSET
        //   spec.Cursor       → WHERE id > cursor
        rows, err := db.Query(buildQuery(spec))
        // ...
        return datagrid.GridOrmPage{
            Rows:     rows,
            RowCount: total,
        }, nil
    },
    CreateFn: func(
        rows []datagrid.GridRow,
        signal *gg.GridAbortSignal,
    ) ([]datagrid.GridRow, error) {
        // INSERT INTO ... RETURNING id
        return inserted, nil
    },
    UpdateFn: func(
        rows []datagrid.GridRow,
        edits []datagrid.GridCellEdit,
        signal *gg.GridAbortSignal,
    ) ([]datagrid.GridRow, error) {
        // UPDATE ... SET ... WHERE id = ?
        return updated, nil
    },
    DeleteFn: func(
        rowID string,
        signal *gg.GridAbortSignal,
    ) (string, error) {
        // DELETE ... WHERE id = ?
        return rowID, nil
    },
    DefaultLimit:   100,
    RowCountKnown:  true,
    SupportsOffset: true,
}
```

`GridOrmColumnSpec` fields:

| Field             | Type       | Description                                                                       |
| ----------------- | ---------- | --------------------------------------------------------------------------------- |
| `ID`              | `string`   | Matches `GridColumnCfg.ID` in the grid config.                                    |
| `DBField`         | `string`   | The database column name (used in SQL).                                           |
| `AllowedOps`      | `[]string` | Subset of `contains`, `equals`, `starts_with`, `ends_with`. Defaults to all four. |
| `QuickFilter`     | `bool`     | Include this column in quick-filter (full-text) searches.                         |
| `Filterable`      | `bool`     | Allow per-column filter UI.                                                       |
| `Sortable`        | `bool`     | Allow sorting on this column.                                                     |
| `CaseInsensitive` | `bool`     | Wrap comparisons in `LOWER()`. SQLite's own `lower` changes only A–Z.             |

Callback signatures:

```go
type GridOrmFetchFn func(
    spec GridOrmQuerySpec,
    signal *GridAbortSignal,
) (GridOrmPage, error)

type GridOrmCreateFn func(
    rows []GridRow,
    signal *GridAbortSignal,
) ([]GridRow, error)

type GridOrmUpdateFn func(
    rows []GridRow, edits []GridCellEdit,
    signal *GridAbortSignal,
) ([]GridRow, error)

type GridOrmDeleteFn func(
    rowID string,
    signal *GridAbortSignal,
) (string, error)

type GridOrmDeleteManyFn func(
    rowIDs []string,
    signal *GridAbortSignal,
) ([]string, error)
```

#### Pagination

Two pagination modes, selected by `DataGridCfg.PaginationKind`:

**Cursor-based (`GridPaginationCursor`)**

- `GridDataCapabilities.SupportsCursorPagination` must be `true`.
- Each page returns a `NextCursor` and `PrevCursor` (opaque strings).
- The grid sends `GridCursorPageReq{Cursor, Limit}`.
- Best for large, append-only datasets. Cursors survive insertions/deletions
  better than offsets.

**Offset-based (`GridPaginationOffset`)**

- `GridDataCapabilities.SupportsOffsetPagination` must be `true`.
- The grid sends `GridOffsetPageReq{StartIndex, EndIndex}`.
- `SupportsNumberedPages` enables numbered page buttons (1, 2, 3, …) in addition
  to prev/next arrows.
- Simpler to implement but can miss or duplicate rows if data changes between
  pages.

The grid validates `PaginationKind` against `Capabilities()` and falls back to
what the source supports.

#### Abort signals and staleness

The grid automatically cancels in-flight requests when the user changes pages,
filters, or sorts before the previous request completes. Your data source must
cooperate:

```go
func (s *MySource) FetchData(
    req datagrid.GridDataRequest,
) (datagrid.GridDataResult, error) {
    // Check before starting work.
    if req.Signal.IsAborted() {
        return datagrid.GridDataResult{}, errors.New("aborted")
    }

    // Poll during long operations. InMemoryDataSource polls every 20ms.
    for i, chunk := range chunks {
        if i%10 == 0 && req.Signal.IsAborted() {
            return datagrid.GridDataResult{}, errors.New("aborted")
        }
        process(chunk)
    }
    // ...
}
```

The grid also drops stale responses — if a newer request was issued while this
one was in flight, the result is discarded even if the source didn't check the
signal.

`GetSourceStats()` exposes cancellation and staleness counters:

```go
stats := datagrid.GetSourceStats(w, "my-grid")
fmt.Printf("requests=%d cancelled=%d stale=%d\n",
    stats.RequestCount, stats.CancelledCount, stats.StaleDropCount)
```

#### Loading and error states

**Loading indicator** — `DataGridCfg.Loading` is set automatically by the grid
when a source request is in flight. The grid renders a spinner in the status
bar. You can also read it to disable other UI:

```go
stats := datagrid.GetSourceStats(w, "my-grid")
if stats.Loading {
    // Show a global loading indicator, disable submit buttons, etc.
}
```

**Error display** — return an `error` from `FetchData()` or `MutateData()`. The
grid displays the error message in the status bar and keeps the last successful
page visible. Read it back via `GetSourceStats()`:

```go
stats := datagrid.GetSourceStats(w, "my-grid")
if stats.LoadError() != "" {
    // Show a toast or banner.
}
```

**Row count** — when `RowCountKnown` is `true`, the grid shows "Page 3 of 42
(4,200 rows)". When `false`, it shows "Page 3 (200 rows)" with a "?" placeholder
for the total.

#### Source rebuilds

When toggling pagination mode or switching data sets, create a new source and
assign it to `DataGridCfg.DataSource`. The grid detects the change and issues a
fresh fetch:

```go
app.Source = &datagrid.InMemoryDataSource{
    Rows:           app.AllRows,
    DefaultLimit:   220,
    SupportsCursor: !app.UseOffset,
}
```

The old source's in-flight requests are aborted automatically.

#### Reference example

Full working example:
[`examples/data_grid_data_source/main.go`](https://github.com/go-gui-org/go-gui/tree/master/examples/data_grid_data_source)
— 50,000 rows, cursor/offset pagination toggle, simulated latency, editable
columns, inline CRUD.

#### Checklist

- [ ] `Capabilities()` accurately reflects pagination and CRUD support.
- [ ] `FetchData()` checks `req.Signal.IsAborted()` before and during work.
- [ ] `RowCount` is -1 when the total is genuinely unknown.
- [ ] Cursors are stable opaque strings that survive data changes.
- [ ] `NextCursor` is empty on the last page.
- [ ] `MutateData()` handles all three mutation kinds (`GridMutationCreate`,
      `GridMutationUpdate`, `GridMutationDelete`).
- [ ] Mutation callbacks validate column IDs against the grid config.
- [ ] Source rebuilds create a new `DataGridDataSource` instance — don't mutate
      the old one.
- [ ] `OnCRUDError` callback is wired for user-visible error feedback.
- [ ] `GetSourceStats()` is called only from the main goroutine (it reads from
      `StateMap` without a lock).

---

## Tree

`gui.Tree(gui.TreeCfg{...})` renders a collapsible hierarchical tree. Nodes can
carry icons. The tree supports virtualization for large datasets and simulated
lazy loading (load children on first expand).

```go
gui.Tree(gui.TreeCfg{
    ID:     "file-tree",
    Sizing: gui.FillFit,
    Nodes: []gui.TreeNodeCfg{
        {
            Text: "src",
            Icon: gui.IconFolder,
            Nodes: []gui.TreeNodeCfg{
                {Text: "main.go",  Icon: gui.IconFile},
                {Text: "state.go", Icon: gui.IconFile},
            },
        },
        {
            Text: "docs",
            Icon: gui.IconFolder,
            Nodes: []gui.TreeNodeCfg{
                {Text: "README.md", Icon: gui.IconFile},
            },
        },
    },
    OnSelect: func(id string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).SelectedFile = id
    },
})
```

For a virtualized tree that handles thousands of nodes, bound the height — trees
always scroll, no opt-in flag:

```go
gui.Tree(gui.TreeCfg{
    ID:        "large-tree",
    MaxHeight: 400,
    Sizing:    gui.FillFit,
    Nodes:     buildLargeTree(),
    OnSelect:  onSelect,
})
```

`DisclosureOpen` and `DisclosureClosed` (`gui.IconCfg`) replace the expand
arrows, and `DisclosureHidden` drops the arrow column:

```go
gui.Tree(gui.TreeCfg{
    ID:               "files",
    DisclosureOpen:   gui.IconCfg{Glyph: gui.IconMinus},
    DisclosureClosed: gui.IconCfg{Glyph: gui.IconPlus},
    Nodes:            nodes,
})
```

---

## DatePicker and DatePickerRoller

See [Input Widgets — DatePicker](Widgets-Input#datepicker) for configuration
details. `DatePicker` and `DatePickerRoller` are catalogued in the Data category
because they produce structured `time.Time` values rather than raw strings.

---

## Form

`gui.Form(gui.FormCfg{...})` groups input fields, checks them with validators
and submits them. It keeps each field's state (touched, dirty, pending). It
validates a field when the user edits it, when focus leaves it and on submit,
and it submits on Enter or from a button.

The app registers each field every frame with `gui.FormRegisterFieldByID`, and
gives the field's widget the field's ID. The widget's callbacks only store what
the user types. The form finds the widget and works out edits and blur itself.
`FormFieldAdapterCfg.WidgetID` names the widget when its ID is not the field's
ID.

```go
// signupApp is the app's own state. The form never changes it.
type signupApp struct {
	Email    string
	Password string
	Message  string
}

func signupView(w *gui.Window) gui.View {
	app := gui.State[signupApp](w)

	// Register every field each frame, with its current value. The
	// form finds each field's widget by its ID and validates the field
	// when the user edits it, when focus leaves it and on submit.
	gui.FormRegisterFieldByID(w, "signup", gui.FormFieldAdapterCfg{
		FieldID:        "email",
		Value:          app.Email,
		SyncValidators: []gui.FormSyncValidator{validateEmail},
	})
	gui.FormRegisterFieldByID(w, "signup", gui.FormFieldAdapterCfg{
		FieldID:        "password",
		Value:          app.Password,
		SyncValidators: []gui.FormSyncValidator{validatePassword},
	})

	return gui.Form(gui.FormCfg{
		ID: "signup",
		OnSubmit: func(e gui.FormSubmitEvent, ctx gui.EventCtx) {
			gui.State[signupApp](ctx.Window).Message = "Welcome, " + e.Values["email"]
		},
		OnReset: resetSignup, // see "Submit and Reset"
		Content: []gui.View{
			gui.Input(gui.InputCfg{
				ID:   "email", // the field's ID
				Text: app.Email,
				OnTextChanged: func(s string, ctx gui.EventCtx) {
					gui.State[signupApp](ctx.Window).Email = s
				},
			}),
			fieldIssues(w, "signup", "email"), // see "Showing Validation Results"
			gui.Input(gui.InputCfg{
				ID:         "password",
				Text:       app.Password,
				IsPassword: true,
				OnTextChanged: func(s string, ctx gui.EventCtx) {
					gui.State[signupApp](ctx.Window).Password = s
				},
			}),
			fieldIssues(w, "signup", "password"),
			gui.Button(gui.ButtonCfg{
				ID:      "signup-submit",
				Content: []gui.View{gui.Text(gui.TextCfg{Text: "Sign up"})},
				OnClick: func(ctx gui.EventCtx) {
					gui.FormRequestSubmit(ctx.Window, "signup")
					ctx.Consume()
				},
			}),
			gui.Text(gui.TextCfg{Text: app.Message}),
		},
	})
}
```

`validateEmail`, `validatePassword`, `fieldIssues` and `resetSignup` are in the
showcase's forms guide (`examples/showcase/docs/widget_forms.md`, the Forms page
in the showcase), with async validators, cross-field rules, warnings and slots.
Every example there is compiled and tested.

**Reading results.** The form calls nothing when it validates. It stores the
results and redraws the window, and the view reads them every frame:
`w.FormFieldErrors(formID, fieldID)`, `w.FormFieldState(formID, fieldID)`,
`w.FormSummary(formID)` and `w.FormPendingState(formID)`. `ErrorSlot`,
`SummarySlot` and `PendingSlot` let the form add views for them after its
content.

**Submit and reset.** `gui.FormRequestSubmit(w, formID)` validates every field.
While async validators run, the submit waits for them; an edit makes it start
over. Then the form calls `OnSubmit`, unless an error blocks it. Enter in a
single-line Input inside the form does the same. An async validator runs again
only when its field's value changes. An accepted submit plays the theme's
Success cue, a rejected one its Error cue. `gui.FormRequestReset(w, formID)`
puts every field back to its initial value. `OnReset` must copy
`FormResetEvent.Values` into the app's state, because go-gui cannot change it.
Both callbacks run after the frame, so they may call window functions such as
`SetView`.

**Field lifetime.** A field that a frame does not register is dropped, with its
touched state and issues. The form reads `InitialValue` only when the field is
first registered, so a later change of it has no effect.

**Disabled and hidden forms.** A `Disabled` form validates nothing and ignores a
submit or reset. An `Invisible` form takes no space and builds no widgets; its
fields keep their state, and a submit or reset requested meanwhile runs when the
form shows again.

**Focus.** The form's widgets resolve under `form:<form ID>`. Read the effective
ID for `SetFocus` with `w.ResolveID`. A leaf that another form uses too resolves
to both IDs, so give the widget a leaf of its own and link it to the field with
`WidgetID`.

`FormCfg` fields:

| Field                                                               | Purpose                                                                                                    |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ID`                                                                | Required. Names the form for `FormRegisterFieldByID`, `FormRequestSubmit` and `FormRequestReset`           |
| `Content`                                                           | The form's fields and buttons                                                                              |
| `OnSubmit`                                                          | Called after a submit that is not blocked                                                                  |
| `OnReset`                                                           | Called after reset; copies the initial values into the app's state                                         |
| `ErrorSlot`                                                         | Builds the issues of one field; called once per field with issues                                          |
| `SummarySlot`                                                       | Builds a summary of the form; called every frame                                                           |
| `PendingSlot`                                                       | Builds the line for fields whose async validators run; called every frame                                  |
| `ValidateOn`                                                        | `FormValidateOnChange`, `FormValidateOnBlur`, `FormValidateOnBlurSubmit` (default), `FormValidateOnSubmit` |
| `AllowInvalidSubmit`                                                | Submit even with errors                                                                                    |
| `AllowPendingSubmit`                                                | Submit without waiting for async validators                                                                |
| `NoSubmitOnEnter`                                                   | Enter in a field does not submit                                                                           |
| `Disabled`                                                          | Disables every widget in the form; submit and reset are ignored                                            |
| `Invisible`                                                         | Hides the form and its content; takes no space                                                             |
| `Sound`, `SoundDisabled`                                            | Cue for an accepted submit (zero takes the theme's); silence both submit cues                              |
| `Sizing`                                                            | Axis sizing; unset is `FillFit`                                                                            |
| `Width`, `Height`, `MinWidth`, `MaxWidth`, `MinHeight`, `MaxHeight` | Size and limits                                                                                            |
| `Padding`, `Spacing`, `SizeBorder`, `Radius`                        | Unset takes the theme's container style                                                                    |
| `Color`, `ColorBorder`                                              | Background and border color; unset draws none                                                              |

`FormFieldAdapterCfg` fields:

| Field                | Purpose                                                           |
| -------------------- | ----------------------------------------------------------------- |
| `FieldID`            | Required. Names the field in states, snapshots and events         |
| `WidgetID`           | ID of the widget that edits the field; empty means `FieldID`      |
| `Value`              | Current value, from the app's state                               |
| `InitialValue`       | Value that dirty is measured against and reset goes back to       |
| `HasInitialValue`    | Set it to use `InitialValue`; otherwise the first `Value` is used |
| `SyncValidators`     | Quick checks, on the UI thread                                    |
| `AsyncValidators`    | Slow checks, on their own goroutine                               |
| `ValidateOnOverride` | Mode of this field; unset takes the form's mode                   |

`FormOnFieldEvent`, which apps called from each widget's callbacks, is
deprecated: the form detects edits and blur itself.
