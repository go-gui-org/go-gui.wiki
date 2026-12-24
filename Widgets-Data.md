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

Column widths are measured from each cell's `Value` and `RichText`, not from
`Content`, so set `Value` on a `Content` cell. `ColumnWidthMin` is the narrowest
a column goes. The table has no column sort; use DataGrid for
sorting. `TableCfg.SizeBorder` is a plain `float32` applied as-is (`0` = no
borders), unlike other widgets where it is a `gui.Border`.

`Selected` holds the selected indices of `Data` (the header row is 0). The app
owns it: `OnSelect` reports a new map and the row index, on a row click and on
Enter or Space for a `Focusable` table, and you pass it back as `Selected`.
Without `MultiSelect` a click selects that row alone; with it a click toggles
the row. A click on a selected row clears it. `SizeBorder` has no theme default,
so `BorderStyle` draws nothing until `SizeBorder` is above 0.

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
unsaved change. With a `DataSource`, unsaved changes stay when the page changes
and when a save fails, see [Saving changes](#saving-changes).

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

### Key `DataGridCfg` fields

`Selection`, `Query`, `PageIndex`, `ColumnOrder` and the hidden/expanded ID
sets are controlled state: the grid reads them and reports changes through
`OnSelectionChange`, `OnQueryChange`, `OnPageChange`,
`OnColumnOrderChange`, `OnHiddenColumnsChange` and
`OnDetailExpandedChange`. Store the reported value and pass it back, or the
next frame resets it.

Paging splits by data kind. A `Rows` grid pages with `PageSize` (0 shows all
rows). A `DataSource` grid fetches `PageLimit` rows at a time (0 falls back
to `PageSize`, then 100), pages by `PaginationKind` (none, cursor, offset),
starts at `Cursor` for cursor paging, and takes its total from the source's
row count alone (`RowCount` is for `Rows`). `Loading` and
`LoadError` drive the loading and error bands; a source grid sets both from
its fetch state.

Column capabilities are opt-in bools: `Sortable`, `Filterable`, `Editable`,
`Resizable` and `Reorderable` are off until set. `Filterable` also needs
`OnQueryChange`, and `Reorderable` also needs `OnColumnOrderChange`, else
the control renders disabled. Unset `Width` takes 120, `MinWidth` 60 and
`MaxWidth` 600, except that a `Flex` column with no `MaxWidth` grows without
limit. `FrozenTopRowIDs` holds rows in a frozen band above the scrolling
body.

CRUD callbacks: `OnRowsChange` runs only after a toolbar save commits and
receives the full updated rows; a failed save runs `OnCRUDError` with the
message instead, and a cancelled save runs neither. A grid with `Rows` must
store the rows it gets, or it goes back to the old ones.
`datagrid.GetCRUDStats(w, id)` tells at any time what is not saved yet. `OnCellEdit` runs on a
committed cell edit (Enter or blur), never on an Escape-cancelled one.
`OnRowActivate` runs on Enter over the active row. `OnCopyRows` returns
`(text, true)` to copy its text, or `(_, false)` to copy the selected rows
as tab-separated values. `AllowCreate` and `AllowDelete` (both default
true) gate the toolbar's Add and delete buttons, which also need
`ShowCRUDToolbar`.

### Async data sources

Back a `DataGrid` with an asynchronous data source — paged server results, a
database, or any custom backend.

`DataGrid` takes its data from one of three fields on `DataGridCfg`. If more
than one is set, `DataSource` wins over `RowsData`, and `RowsData` over `Rows`.

| Tier | Field        | Type                  | When to use                                                                                         |
| ---- | ------------ | --------------------- | --------------------------------------------------------------------------------------------------- |
| 1    | `RowsData`   | `[]map[string]string` | Prototypes, tiny datasets. Columns auto-generated from first row's keys. Capped at 100,000 entries. |
| 2    | `Rows`       | `[]GridRow`           | Explicit row IDs, full control over cell values. All rows held in memory.                           |
| 3    | `DataSource` | `DataGridDataSource`  | Paged/remote data. Loading, filtering, sorting and saving all happen in the source.          |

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
  whether row counts are known, which CRUD operations are available). The grid
  calls it when it first appears, after each save, and when it gets another
  source.

- **`FetchData()`** — called from a background goroutine. Receives the page
  request, query state (filters, sorts, quick-filter), and an abort signal.
  Returns a page of rows.

- **`MutateData()`** — called from a background goroutine, once each time the
  user presses Save in a grid with `ShowCRUDToolbar`. Receives everything the
  user added, changed and deleted. See [Saving changes](#saving-changes).

Supporting types:

```go
type GridDataCapabilities struct {
    SupportsCursorPagination bool
    SupportsOffsetPagination bool
    RowCountKnown            bool
    SupportsCreate           bool
    SupportsUpdate           bool
    SupportsDelete           bool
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

type GridMutationRequest struct {
    Signal     *GridAbortSignal
    Query      GridQueryState
    GridID     string
    NewRows    []GridRow      // rows the user added, with temporary IDs
    Edits      []GridCellEdit // the changed cells
    EditedRows []GridRow      // the rows of Edits as a whole
    DeletedIDs []string
    RequestID  uint64
}

type GridMutationResult struct {
    Created []GridRow // NewRows in the same order, with their real IDs
}
```

Pages by position are called offset in these names: `SupportsOffsetPagination`,
`GridOffsetPageReq`, `GridPaginationOffset`.

#### Quick start: InMemoryDataSource

For prototypes and small-to-medium datasets, `InMemoryDataSource` provides
filtering, sorting, cursor/offset pagination, and full CRUD without writing a
custom source.

```go
import (
    "fmt"
    "strconv"

    "github.com/go-gui-org/go-gui/gui"
    "github.com/go-gui-org/go-gui/gui/datagrid"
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
    src.LatencyMs = 80 // wait before each answer, to try out a slow source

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

`NewInMemoryDataSource` turns everything on: pages by cursor and by offset, and
the row count. In an `&InMemoryDataSource{...}` of your own, `SupportsCursor`,
`SupportsOffset` and `RowCountKnown` are off until you set them. Without one of
the first two, the grid shows `Error`.

`InMemoryDataSource` applies `Query.Filters`, `Query.Sorts`, and
`Query.QuickFilter` automatically. Filters ignore case, for every alphabet: `äp`
finds `Äpfel`, but `ap` does not. A save changes the in-memory slice. Its cursors
are positions: `i:50` starts at position 50. Any other cursor is an error. Set
`LatencyMs` > 0 to simulate async latency for development; set it to 0 in
production.

#### Custom data source

Implement `DataGridDataSource` directly when the data lives in a remote API,
database, or any custom store. A source that pages by offset:

```go
// ticketServer is the app's client for its server.
type ticketServer interface {
    // Tickets returns up to count tickets from position first on, and
    // how many tickets match the query in all.
    Tickets(first, count int, query datagrid.GridQueryState) (rows []datagrid.GridRow, total int, err error)
}

type ticketSource struct{ Server ticketServer }

func (s ticketSource) Capabilities() datagrid.GridDataCapabilities {
    return datagrid.GridDataCapabilities{
        SupportsOffsetPagination: true,
        RowCountKnown:            true,
    }
}

func (s ticketSource) FetchData(req datagrid.GridDataRequest) (datagrid.GridDataResult, error) {
    page, ok := req.Page.(datagrid.GridOffsetPageReq)
    if !ok {
        return datagrid.GridDataResult{}, errors.New("tickets: not a page by position")
    }
    rows, total, err := s.Server.Tickets(page.StartIndex, page.EndIndex-page.StartIndex, req.Query)
    if err != nil {
        return datagrid.GridDataResult{}, err
    }
    return datagrid.GridDataResult{Rows: rows, RowCount: total}, nil
}

func (s ticketSource) MutateData(datagrid.GridMutationRequest) (datagrid.GridMutationResult, error) {
    return datagrid.GridMutationResult{}, errors.New("tickets: read only")
}
```

A source that pages by cursor. A cursor is a mark your server gives out; the
grid only sends it back:

```go
// messageServer is the app's client for its server.
type messageServer interface {
    // Messages returns up to count messages from a cursor on; "" is the
    // first page. next and prev are the cursors of the pages around it,
    // or "" at the end and at the start.
    Messages(cursor string, count int, query datagrid.GridQueryState) (rows []datagrid.GridRow, next, prev string, err error)
}

type messageSource struct{ Server messageServer }

func (s messageSource) Capabilities() datagrid.GridDataCapabilities {
    return datagrid.GridDataCapabilities{SupportsCursorPagination: true}
}

func (s messageSource) FetchData(req datagrid.GridDataRequest) (datagrid.GridDataResult, error) {
    page, ok := req.Page.(datagrid.GridCursorPageReq)
    if !ok {
        return datagrid.GridDataResult{}, errors.New("messages: not a page by cursor")
    }
    rows, next, prev, err := s.Server.Messages(page.Cursor, page.Limit, req.Query)
    if err != nil {
        return datagrid.GridDataResult{}, err
    }
    return datagrid.GridDataResult{
        Rows:       rows,
        NextCursor: next,
        PrevCursor: prev,
        RowCount:   -1, // This server does not count its messages.
    }, nil
}

func (s messageSource) MutateData(datagrid.GridMutationRequest) (datagrid.GridMutationResult, error) {
    return datagrid.GridMutationResult{}, errors.New("messages: read only")
}
```

What to watch for:

- **Support at least one of the two ways to page.** A source that supports
  neither gets no request: the grid shows `Error`, and `LoadError()` names the
  two fields.
- **A source without pages** sets `SupportsOffsetPagination` and returns all its
  rows for each request, with `RowCount`. The grid shows them on one page, with
  ▶ greyed out. Without `RowCount`, the bar shows `?` as the total. If all rows fit in memory, `NewInMemoryDataSource` is simpler:
  it pages, searches and sorts them for you.
- **Set `RowCount` to -1** when you do not know the total. The page bar then
  shows `Rows 51-100/?` by offset, and only `Page 2` by cursor. By offset,
  ▶ then goes by `HasMore` alone: set it to true while a next page exists. Left at 0, it
  says that there are no rows: by offset, the bar shows `Rows 1-50/0`, and the
  next button stays off.
- **By cursor, set `NextCursor` and `PrevCursor`.** Without them, the next or
  the previous button stays off. `HasMore` is not enough.
- **Return an error** when a page cannot be loaded.
- **Check `req.Signal.IsAborted()`** during long work, and stop when it is true.

#### GridOrmDataSource

`GridOrmDataSource` stands between the grid and your SQL. `BuildSQL` turns the
user's search, filters and sorting into SQL, with `?` in place of the values.
Sorts and filters on columns that do not allow them are left out. You write the
rest of the query and run it.

You tell the source how your query finds a page by the function you set:

| You set           | You receive          | You return                                 |
| ----------------- | -------------------- | ------------------------------------------ |
| `FetchByPosition` | `Offset` and `Limit` | The rows                                   |
| `FetchByCursor`   | `Cursor` and `Limit` | The rows, and the next and previous cursor |

The grid asks only in a way you have a function for. With both, `PaginationKind`
picks one. With none, `NewGridOrmDataSource` returns an error.

By position:

```go
// peopleDB runs the app's SQL.
type peopleDB interface {
    // Rows runs a query that selects id and full_name.
    Rows(query string, args ...any) ([]datagrid.GridRow, error)
    // Count runs a query that counts rows.
    Count(query string, args ...any) (int, error)
}

// peopleByPosition finds a page with LIMIT and OFFSET.
type peopleByPosition struct {
    db  peopleDB
    src *datagrid.GridOrmDataSource
}

func newPeopleByPosition(db peopleDB) (*datagrid.GridOrmDataSource, error) {
    p := &peopleByPosition{db: db}
    var err error
    p.src, err = datagrid.NewGridOrmDataSource(datagrid.GridOrmDataSource{
        Columns: []datagrid.GridOrmColumnSpec{
            {ID: "name", DBField: "full_name", Sortable: true, QuickFilter: true, CaseInsensitive: true},
        },
        RowCountKnown:   true,
        FetchByPosition: p.fetch, // I find a page by its position.
    })
    return p.src, err
}

func (p *peopleByPosition) fetch(spec datagrid.GridOrmPositionSpec, _ *gui.GridAbortSignal) (datagrid.GridOrmPositionPage, error) {
    parts, err := p.src.BuildSQL(spec.Query) // What does the user search and sort?
    if err != nil {
        return datagrid.GridOrmPositionPage{}, err
    }
    where, order := "", "id"
    if parts.WhereSQL != "" {
        where = " WHERE " + parts.WhereSQL
    }
    if parts.OrderSQL != "" {
        order = parts.OrderSQL + ", id" // id keeps equal names in a fixed order
    }

    rows, err := p.db.Rows("SELECT id, full_name FROM people"+where+" ORDER BY "+order+" LIMIT ? OFFSET ?",
        append(parts.Params, spec.Limit, spec.Offset)...)
    if err != nil {
        return datagrid.GridOrmPositionPage{}, err
    }
    total, err := p.db.Count("SELECT count(*) FROM people"+where, parts.Params...)
    return datagrid.GridOrmPositionPage{Rows: rows, RowCount: total}, err
}
```

By cursor. A cursor is a marker that only you make and only you read. Here it is
the ID of the first row on the page:

```go
// peopleByCursor finds a page by the ID of its first row.
type peopleByCursor struct {
    db  peopleDB // as above
    src *datagrid.GridOrmDataSource
}

func newPeopleByCursor(db peopleDB) (*datagrid.GridOrmDataSource, error) {
    p := &peopleByCursor{db: db}
    var err error
    p.src, err = datagrid.NewGridOrmDataSource(datagrid.GridOrmDataSource{
        Columns: []datagrid.GridOrmColumnSpec{
            // Not Sortable: the marker is an ID, so the order is by ID.
            {ID: "name", DBField: "full_name", QuickFilter: true, CaseInsensitive: true},
        },
        FetchByCursor: p.fetch, // I find a page by my marker.
    })
    return p.src, err
}

func (p *peopleByCursor) fetch(spec datagrid.GridOrmCursorSpec, _ *gui.GridAbortSignal) (datagrid.GridOrmCursorPage, error) {
    parts, err := p.src.BuildSQL(spec.Query) // What does the user search?
    if err != nil {
        return datagrid.GridOrmCursorPage{}, err
    }
    where := " WHERE "
    if parts.WhereSQL != "" {
        where += parts.WhereSQL + " AND "
    }
    firstID := spec.Cursor // our marker, for example "640"
    if firstID == "" {
        firstID = "0" // the first page: our IDs start at 1
    }

    // The page, and one row more: that is where the next page starts.
    rows, err := p.db.Rows("SELECT id, full_name FROM people"+where+"id >= ? ORDER BY id LIMIT ?",
        append(parts.Params, firstID, spec.Limit+1)...)
    if err != nil {
        return datagrid.GridOrmCursorPage{}, err
    }
    // Walk back one page: the last row is where the page before starts.
    before, err := p.db.Rows("SELECT id, full_name FROM people"+where+"id < ? ORDER BY id DESC LIMIT ?",
        append(parts.Params, firstID, spec.Limit)...)
    if err != nil {
        return datagrid.GridOrmCursorPage{}, err
    }

    page := datagrid.GridOrmCursorPage{Rows: rows, RowCount: -1} // We do not count them.
    if len(rows) > spec.Limit {
        page.NextCursor = rows[spec.Limit].ID
        page.Rows = rows[:spec.Limit]
    }
    if len(before) > 0 {
        page.PrevCursor = before[len(before)-1].ID
    }
    return page, nil
}
```

In this example, the user can search but not sort. The list is always in the
order of the IDs, so the ID is enough as a cursor. A cursor needs the values the
list is sorted by. If the user should also sort by name, put the name and the ID
into it, and write `WHERE (full_name, id) >= (?, ?) ORDER BY full_name, id`.

`parts.WhereSQL` and `parts.OrderSQL` come without the words `WHERE` and
`ORDER BY`, and are empty when there is nothing to filter or sort. `parts.Params`
holds the values for the `?` in `WhereSQL`. Put your own values behind them.

The SQL is complete but simple. For a large table, create an index on the columns
the user can sort by, together with the ID, and do not count all rows for each
page.

To save changes, set `Save` to a function like the `MutateData` in
[Saving changes](#saving-changes), and say with `SupportsCreate`,
`SupportsUpdate` and `SupportsDelete` what it can save. List every column of the
grid in `Columns`, or the source refuses new rows.

`GridOrmColumnSpec` fields:

| Field             | Type       | Description                                                                       |
| ----------------- | ---------- | --------------------------------------------------------------------------------- |
| `ID`              | `string`   | Matches `GridColumnCfg.ID` in the grid config.                                    |
| `DBField`         | `string`   | The database column name (used in SQL).                                           |
| `AllowedOps`      | `[]string` | Subset of `contains`, `equals`, `starts_with`, `ends_with`. Defaults to all four. |
| `QuickFilter`     | `bool`     | `BuildSQL` searches this column for the quick filter.                             |
| `Filterable`      | `bool`     | Filters on this column reach the query. Others are dropped.                       |
| `Sortable`        | `bool`     | Sorts on this column reach the query. Others are dropped.                         |
| `CaseInsensitive` | `bool`     | Wrap comparisons in `LOWER()`. SQLite's own `lower` changes only A–Z.             |

#### Saving changes

With `ShowCRUDToolbar`, the user can add, change and delete rows. Nothing reaches
the source before Save. The user can go to other pages, search and sort in
between: the grid keeps the changes by the `ID` of the row. Save sends the changes
of all pages, Cancel drops them all, and Delete takes the selected rows of all
pages.

What the source cannot save, the user cannot change: without `SupportsCreate`,
Add and the Insert key are off. Without `SupportsDelete`, Delete only drops new
rows that are not saved yet. Without `SupportsUpdate`, only the cells of new rows
can be edited. A row without an `ID` can be neither changed nor deleted. Do not
use IDs that begin with `__draft_` or `__src_`: the grid makes such IDs itself.

When the user presses Save, the grid calls `MutateData` once, with everything.
**Save all of it, or save nothing and return an error.** With a database, use one
transaction:

```go
// customerTx is one database transaction.
type customerTx interface {
    // Insert adds a row and returns the ID the database gave it.
    Insert(query string, args ...any) (int, error)
    // Exec runs a query that changes or deletes rows.
    Exec(query string, args ...any) error
}

// customerTable shows the customers. Its FetchData is left out here.
type customerTable struct {
    // InTx runs save in a transaction. If save returns an error, the
    // database takes everything back.
    InTx func(save func(tx customerTx) error) error
}

func (s customerTable) Capabilities() datagrid.GridDataCapabilities {
    return datagrid.GridDataCapabilities{
        SupportsCursorPagination: true,
        SupportsCreate:           true, // I can save new rows.
        SupportsUpdate:           true, // I can save changed rows.
        SupportsDelete:           true, // I can delete rows.
    }
}

func (s customerTable) MutateData(req datagrid.GridMutationRequest) (datagrid.GridMutationResult, error) {
    var result datagrid.GridMutationResult
    err := s.InTx(func(tx customerTx) error {
        for _, row := range req.NewRows {
            id, err := tx.Insert("INSERT INTO customers (name) VALUES (?)", row.Cells["name"])
            if err != nil {
                return err
            }
            row.ID = strconv.Itoa(id) // replaces the grid's temporary ID
            result.Created = append(result.Created, row)
        }
        for _, edit := range req.Edits {
            if edit.ColID != "name" {
                return fmt.Errorf("customers: cannot change %q", edit.ColID)
            }
            if err := tx.Exec("UPDATE customers SET name = ? WHERE id = ?", edit.Value, edit.RowID); err != nil {
                return err
            }
        }
        for _, id := range req.DeletedIDs {
            if err := tx.Exec("DELETE FROM customers WHERE id = ?", id); err != nil {
                return err
            }
        }
        return nil
    })
    return result, err
}
```

Return the new rows in `Created`, in the same order and with their real IDs. A row
missing there counts as saved, but the grid shows `Save failed`, because it does
not know the row's ID. For changed and deleted rows, it is enough to return no
error. After a save, the grid loads the page again.

If you return an error, the grid calls `OnCRUDError` with its text and keeps all
changes, so the user can correct them and press Save again. Until the next
change, the toolbar shows both, for example `Save failed | Draft 0 Dirty 1 Delete 0`.
The grid cannot tell which rows were wrong, so name them in your text. To show
it, for example in a banner above the grid, read
`datagrid.GetCRUDStats(w, "my-grid").SaveError` while the view builds: the grid
keeps the text until Cancel, the next change or a save, and the banner goes with
it. The text is yours to shape: an app that wants to mark the refused rows can
put their IDs in it as JSON and read them back.

#### Pagination

`DataGridCfg.PaginationKind` picks how the grid asks for a page, and `PageLimit`
how many rows it has (default: `PageSize`, else 100).

**Offset-based (`GridPaginationOffset`)**

- The grid sends `GridOffsetPageReq{StartIndex, EndIndex}`.
- The page bar has a Jump field that goes to a row when the user presses Enter.
  It needs `OnSelectionChange` and a known row count.
- Simple to implement, but can miss or repeat rows if data changes between
  pages.

**Cursor-based (`GridPaginationCursor`)**

- The grid sends `GridCursorPageReq{Cursor, Limit}`.
- Each page returns a `NextCursor` and a `PrevCursor`.
- Good for data that grows while someone pages: a cursor that names a row neither
  repeats nor skips one.

`Capabilities()` says which of the two the source can do. If it cannot do the one
you pick, the grid takes the other one. If you pick none, the grid takes offset
when the source can.

The grid tells the app each page it goes to: by offset `OnPageChange` gets the
page (from 0), by cursor `OnCursorChange` gets the cursor (`""` is the first
page). The app stores it and gives it back in `PageIndex` or `Cursor`. A value
the app changes moves the grid; the value the grid told it does not. `PageIndex`
counts in pages of `PageLimit`. A search, filter or sort goes to the first page
and tells the app. Ctrl+Page Up/Down and Alt+Home/End page the grid too; by
cursor, Alt+End does nothing.

#### Paging rows the app holds

With `Rows`, the app keeps the page number, so its own buttons can change it too:

```go
const carsPerPage = 20

// carsApp is the app's own state. Page is the page shown, from 0.
type carsApp struct {
    Cars []datagrid.GridRow
    Page int
}

func carsPage(w *gui.Window) gui.View {
    app := gui.State[carsApp](w)
    lastPage := max(0, (len(app.Cars)-1)/carsPerPage)
    return gui.Column(gui.ContainerCfg{
        Sizing: gui.FillFill,
        Content: []gui.View{
            datagrid.New(w, datagrid.DataGridCfg{
                ID:     "cars",
                Sizing: gui.FillFill,
                Columns: []datagrid.GridColumnCfg{
                    {ID: "model", Title: "Model"},
                },
                Rows:      app.Cars,
                PageSize:  carsPerPage,
                PageIndex: app.Page,
                OnPageChange: func(page int, ctx gui.EventCtx) {
                    gui.State[carsApp](ctx.Window).Page = page
                },
            }),
            // A control of the app's own changes the same field.
            gui.Button(gui.ButtonCfg{
                ID:       "last-page",
                Disabled: app.Page >= lastPage,
                Content:  []gui.View{gui.Text(gui.TextCfg{Text: "Last page"})},
                OnClick: func(ctx gui.EventCtx) {
                    gui.State[carsApp](ctx.Window).Page = lastPage
                    ctx.Consume()
                },
            }),
        },
    })
}
```

#### Abort signals and staleness

The grid gives up a request when the user searches, filters, sorts or uses Jump
before it is done. The page buttons are off while a page loads. Your data source
should stop its work then:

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

**Loading** — while a page loads, the page bar shows `Loading...`, and the rows
of the page before stay, with their numbers. Read the state to change other
parts of the UI:

```go
stats := datagrid.GetSourceStats(w, "my-grid")
if stats.Loading {
    // Show a global loading indicator, disable submit buttons, etc.
}
```

**Errors** — when `FetchData()` returns an `error`, the page bar shows `Error` and
a `Retry` button, and the rows of the page before stay, with their numbers. ◀
and ▶ count from them, and `Retry` loads the page that failed. The grid does not
show the error's own text, which may name tables or servers. Read it with
`GetSourceStats()`, or get it in `OnLoadError(text, ctx)`, which runs once for
each fetch that fails: also when a retry fails with the same text, and not for a
fetch that a newer one replaced. An error from `MutateData()` goes to
`OnCRUDError`.

```go
stats := datagrid.GetSourceStats(w, "my-grid")
if stats.LoadError() != "" {
    // Show a toast or banner.
}
```

**Row count** — by offset, the page bar shows the rows of the page and the total:
`Rows 101-150/4,200`, or `Rows 101-150/?` when the total is not known. By cursor,
it shows the page: `Page 3/84`, or `Page 3`. The grid counts the pages itself.
When it is not sure of the page, for example after rows were deleted, it shows
only the total until the user is back on the first page.

**Your own page bar** — `ShowPager: new(false)` hides the page bar, with `Rows`
or a `DataSource`. The grid still pages: the keys work, and it goes where
`PageIndex` or `Cursor` says. Your own buttons call
`datagrid.SourceNextPage(w, "my-grid")` and `SourcePrevPage`, which do what ▶
and ◀ do: they go on from the rows shown, by position or by cursor, and the grid
reports the new page to `OnPageChange` or `OnCursorChange`. `stats.CanNext` and
`stats.CanPrev` say whether they would move now (false while a page loads).
`datagrid.RetrySource(w, "my-grid")` loads a failed page again; without an
error it does nothing. To show where the user is, read the bar's numbers:
`stats.FirstRow` and `stats.LastRow` by position (with `stats.RowCount` as the
total), `stats.Page` and `stats.PageCount` by cursor; 0 means not known.

The ID for `GetSourceStats()` is the effective ID of the grid: `my-grid`, or
`detail:my-grid` in a container with the ID `detail`.

**State of the save** — `GetCRUDStats()` tells what the CRUD toolbar has not
saved yet, for a grid with `Rows` or a `DataSource`:

```go
stats := datagrid.GetCRUDStats(w, "my-grid")
stats.Saving    // a save runs
stats.SaveError // why the last save failed, until Cancel, a change or a save
stats.New       // added rows not saved yet
stats.Changed   // existing rows with unsaved changes, new rows not counted
stats.Deleted   // deleted rows not saved yet
```

Each unsaved row counts once, so `New`, `Changed` or `Deleted` above 0 means
unsaved changes, for example to ask before the window closes. The toolbar
counts a new row as dirty too: its Draft, Dirty and Delete are `New`,
`New` + `Changed` and `Deleted`. Read it while the view builds, also above the grid:
when the grid changes the state while it builds, it asks for one more frame.
`OnCRUDError` and `OnRowsChange` tell the moment a save fails or works, for a
log or a sound.

#### Data that changes outside the grid

The grid loads its page again after a save. It cannot see other changes: a
rollback, SQL your app ran itself, or another program. Tell it with
`ReloadSource()`, for example from a Refresh button:

```go
datagrid.ReloadSource(w, "my-grid")
```

The grid stays on its page. The selection and unsaved changes stay too: the grid
finds their rows by `ID`, so give every row one. After a page that failed to
load, it asks for that page, as `RetrySource()` does. While a save runs, the
grid loads nothing, and the reload waits until the save has ended.

Call it when the data has changed, not while the view builds, or the grid loads
again on each frame. Another `DataSource` is not a way to reload: the grid then
starts over and drops the unsaved changes.

#### Showing other data

Make a source once and keep it in the app's state. To show other data, give the
grid another `DataSource`. The grid starts over: it asks the new source what it
can do and loads its first page. The old rows go at once, and so do unsaved
changes and the selection. The grid compares the new source with the old one.
Keep a source as a pointer: Go cannot compare a struct that holds a function or a
map, and the grid then does not notice the change.

To change the pagination mode, change only `PaginationKind`, with a source that
supports both.

#### Reference example

Full working example:
[`examples/data_grid_data_source/main.go`](https://github.com/go-gui-org/go-gui/tree/main/examples/data_grid_data_source)
— 50,000 rows, cursor/offset pagination toggle, simulated latency, editable
columns, inline CRUD. The showcase page Data Grid Paging lets you try out each
part of the page bar.

#### Checklist

- [ ] `Capabilities()` accurately reflects pagination and CRUD support.
- [ ] `FetchData()` checks `req.Signal.IsAborted()` before and during work.
- [ ] `RowCount` is -1 when the total is genuinely unknown.
- [ ] Cursors are stable opaque strings that survive data changes.
- [ ] `NextCursor` is empty on the last page, and `PrevCursor` on the first.
- [ ] `MutateData()` saves `NewRows`, `Edits` and `DeletedIDs` together, or
      nothing.
- [ ] `MutateData()` returns the new rows with their real IDs in `Created`.
- [ ] `MutateData()` checks the column IDs in `Edits`.
- [ ] Every row has an `ID` of its own.
- [ ] The source is a pointer, so the grid notices when it changes.
- [ ] The app shows why a save failed, from `GetCRUDStats().SaveError`.
- [ ] `GetSourceStats()` and `GetCRUDStats()` are called only from the main
      goroutine (they read from `StateMap` without a lock).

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

`OnSelect` runs with the node ID on a click and on Enter or Space; a click on a
row with children also toggles it, and the arrow keys only move focus. The tree
keeps the focused row and the open nodes in the window, so every node starts
closed and there is no selected-node field. A node ID must be unique in the
tree; an empty `ID` takes `Text`.

A `Lazy` node with no `Nodes` calls `OnLazyLoad(treeID, nodeID, w)` when it
opens and shows a "Loading" row. Set its `Nodes` on a later frame and call
`w.InvalidateLayout()`. With `Reorderable` and `OnReorder`, a row can be dragged
(or moved with Alt+arrow) among its siblings. `OnReorder` gets the moved ID and
the ID it now goes before (`""` for the end); the app changes `Nodes`.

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
