# Locales

Go-gui's locale system controls number formatting, date formatting, currency
display, date-picker conventions, and UI string translation. A single **active
locale** drives the whole framework. Widgets use it automatically.

---

## The Locale type

```go
type Locale struct {
    ID            string         // e.g. "en-US", "de-DE"
    Translations  map[string]string

    // Calendar names (0 = Jan/Sun .. 11 = Dec, 6 = Sat)
    MonthsShort   [12]string
    MonthsFull    [12]string
    WeekdaysShort [7]string
    WeekdaysMed   [7]string
    WeekdaysFull  [7]string

    // Built-in UI strings (dialogs, data grid, etc.)
    StrOK string
    StrYes string
    StrNo string
    StrCancel string
    StrSave string
    // ... many more Str* fields

    Date     DateFormat     // date patterns, first day of week, 24h clock
    Currency CurrencyFormat // symbol, code, position, decimal places
    Number   NumberFormat   // digit grouping, decimal/group separators
    TextDir  TextDirection  // TextDirLTR / TextDirRTL
}
```

The zero-value `Locale{}` uses en-US defaults (period decimal, comma grouping,
M/D/YYYY dates, USD currency).

---

## The active locale

The framework reads a process-global active locale for all locale-sensitive
widgets:

```go
// Set globally (before creating windows).
gui.SetLocale(lc)

// Read it back.
lc := gui.CurrentLocale()       // == gui.ActiveLocale

// Per-window override, e.g. from a locale picker.
if lc, ok := gui.LocaleGet("de-DE"); ok {
    w.SetLocale(lc)
}
w.SetLocaleID("de-DE")          // same, by ID — errors on unknown IDs

// Auto-detect from the OS / $LANG at startup.
gui.LocaleAutoDetect()
```

Translation lookups go through `gui.LocaleT(key)` (returns the key itself when
untranslated). Formatted strings for common UI patterns use `LocaleRowsFmt`,
`LocalePageFmt`, and `LocaleMatchesFmt`.

### Direction for one part of the window

The locale's `TextDir` is the direction of the whole window. To change it for
one part, set `TextDir` on a container (`Row`, `Column`, `Stack`, `Wrap`). The
direction applies to the container's whole subtree, as the HTML `dir` attribute
does. A container with no `TextDir` uses the nearest ancestor's, else the
locale's.

```go
gui.Row(gui.ContainerCfg{TextDir: gui.TextDirRTL, Content: arabicPanel})
```

---

## Number formatting

`NumberFormat` controls how numbers are displayed:

```go
type NumberFormat struct {
    GroupSizes []int // default [3]
    DecimalSep rune  // default '.'
    GroupSep   rune  // default ','
    MinusSign  rune  // default '-'
    PlusSign   rune  // default '+'
}
```

`NumericInput` applies the active locale automatically: decimal and group
separators come from `ActiveLocale.Number`, and its `NumericCurrency` /
`NumericPercent` modes use `ActiveLocale.Currency`. A locale value can be
converted to the numeric configuration with `lc.ToNumericLocale()` for custom
inputs.

---

## Date formatting

`DateFormat` controls date patterns and calendar conventions:

```go
type DateFormat struct {
    ShortDate      string // "M/D/YYYY" or "DD.MM.YYYY"
    LongDate       string // "MMMM D, YYYY" or "D. MMMM YYYY"
    MonthYear      string // "MMMM YYYY"
    FirstDayOfWeek uint8  // 0=Sunday, 1=Monday
    Use24H         bool
}
```

Format a date with `gui.LocaleFormatDate(t, format)`:

```go
lc, _ := gui.LocaleGet("de-DE")
s := gui.LocaleFormatDate(time.Now(), lc.Date.ShortDate)
// "14.06.2026"
```

Pattern tokens: `YYYY` (4-digit year), `MM` / `M` (month, zero-padded or not),
`DD` / `D` (day), `HH`, `mm`, `ss`. `MMMM` / `MMM` substitute the locale's full
or short month names. `InputDate` and `DatePicker` parse and mask per these same
tokens.

---

## Currency formatting

```go
type CurrencyFormat struct {
    Symbol   string               // "$", "€", "¥"
    Code     string               // "USD", "EUR", "JPY"
    Position NumericAffixPosition // AffixPrefix or AffixSuffix
    Spacing  bool                 // true adds a space between symbol and amount
    Decimals int                  // 2
}
```

Used by `NumericInput` in `NumericCurrency` mode for the active locale.

---

## Built-in locales

Go-gui ships preset locale data for:

| Locale ID | Language / Region                     |
| --------- | ------------------------------------- |
| `en-US`   | English (United States) — the default |
| `de-DE`   | German (Germany)                      |
| `es-ES`   | Spanish (Spain)                       |
| `fr-FR`   | French (France)                       |
| `he-IL`   | Hebrew (Israel)                       |
| `ja-JP`   | Japanese                              |
| `ko-KR`   | Korean                                |
| `pt-BR`   | Portuguese (Brazil)                   |
| `zh-CN`   | Chinese (Simplified)                  |
| `ar-SA`   | Arabic (Saudi Arabia)                 |
| `sk-SK`   | Slovak (Slovakia)                     |

---

## Registering and looking up locales

Presets auto-register at init. Add your own:

```go
gui.LocaleRegister(gui.Locale{
    ID: "en-GB",
    Date: gui.DateFormat{
        ShortDate:      "DD/MM/YYYY",
        LongDate:       "D MMMM YYYY",
        MonthYear:      "MMMM YYYY",
        FirstDayOfWeek: 1, // Monday
        Use24H:         false,
    },
    Currency: gui.CurrencyFormat{
        Symbol:   "£",
        Code:     "GBP",
        Position: gui.AffixPrefix,
        Decimals: 2,
    },
    TextDir: gui.TextDirLTR,
    // MonthsFull / MonthsShort / Weekdays* arrays and the
    // Str* UI strings are inherited from en-US only if copied —
    // a custom locale should copy gui.LocaleEnUS and override
    // the fields it needs instead of starting from zero.
})

lc, ok := gui.LocaleGet("en-GB")
```

`gui.LocaleRegisteredNames() []string` returns sorted IDs of all registered
locales. Use it to populate a locale picker.

---

## Loading locales from files

`gui.LocaleLoadDir(dir string) error` reads all `*.json` files from a directory
and registers each as a locale. File names must match locale IDs (for example,
`de-DE.json`).
