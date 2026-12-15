# Locales

Go-gui's locale system controls number formatting, date formatting, currency
display, date-picker conventions, and UI string translation. A single **active
locale** drives the whole framework. Widgets use it automatically.

---

## The Locale type

```go
type Locale struct {
    ID            string         // e.g. "en-US", "de-DE"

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

A `Locale` is a plain value: changing your copy changes nothing else. A label,
month or weekday name, date pattern or number setting you leave out is English
once the locale is set or registered. The ID and the currency stay as you give
them: with no `Currency`, an amount shows as a whole number with no symbol.

---

## The active locale

An app has one active locale. Every window uses it, and a change redraws them
all:

```go
// Set it, at startup or later, from any goroutine.
gui.SetLocale(gui.LocaleDeDE)

// Set it by ID, e.g. from a locale picker. An unknown ID is an error.
err := gui.SetLocaleID("de-DE")

// Read it back. This is cheap: a view can call it every frame.
lc := gui.CurrentLocale()

// Auto-detect from the OS / $LANG at startup.
gui.LocaleAutoDetect()
```

`gui.CurrentLocale().T(key)` looks up one of the app's own texts, and returns
the key itself when there is none. The texts come from the `translations` block
of a JSON locale, or from code:

```go
de := gui.LocaleDeDE.WithTranslations(map[string]string{"Cart": "Warenkorb"})
gui.SetLocale(de)
label := de.T("Cart") // "Warenkorb"; T works on any locale
```

`WithTranslations` adds the texts to those the locale has.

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
    GroupSizes [2]int // default {3}
    DecimalSep rune   // default '.'
    GroupSep   rune   // default ','
    MinusSign  rune   // default '-'
    PlusSign   rune   // default '+'
}
```

`GroupSizes` holds the number of digits in the rightmost group and in every
group left of it. `{3}` gives 12,345,678, and `{3, 2}` gives 1,23,45,678.

A locale formats numbers for text that the app shows:

```go
loc := gui.CurrentLocale()
loc.FormatInt(1234567)            // 1,234,567 in en-US, 1.234.567 in de-DE
loc.FormatNumber(1234.5, 2, 2)    // 1,234.50: always two decimals
loc.FormatNumber(1234.5, 0, 4)    // 1,234.5: up to four decimals
gui.LocaleDeDE.FormatInt(1234567) // 1.234.567, whatever the app's locale is
```

`NumericInput` reads and writes numbers in this format too. To fix the format of
one field, set its `Number`:

```go
gui.NumericInput(gui.NumericInputCfg{
    ID:     "version",
    Number: gui.LocaleEnUS.Number,
})
```

---

## Date formatting

`DateFormat` controls date patterns and calendar conventions:

```go
type DateFormat struct {
    ShortDate      string // "M/D/YYYY" or "DD.MM.YYYY"
    LongDate       string // "MMMM D, YYYY" or "D. MMMM YYYY"
    MonthYear      string // "MMMM YYYY"
    FirstDayOfWeek time.Weekday // first column of a calendar
    Use24H         bool
}
```

Format a date with the locale's `FormatDate(t, pattern)`:

```go
lc, _ := gui.LocaleGet("de-DE")
s := lc.FormatDate(time.Now(), lc.Date.ShortDate)
// "14.06.2026"
```

Pattern tokens: `YYYY` (4-digit year), `MM` / `M` (month, zero-padded or not),
`DD` / `D` (day), `HH`, `mm`, `ss`. `MMMM` / `MMM` substitute the locale's full
or short month names. `InputDate` and `DatePicker` parse and mask per these same
tokens.

`DatePicker` and the calendar of `InputDate` start the week on the locale's
`FirstDayOfWeek`. To fix it for one calendar, set its own field:
`FirstDayOfWeek: gui.Some(time.Sunday)`.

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

Used by the locale's `FormatCurrency(v)`. `NumericInput` in `NumericCurrency` mode
does not use it: the symbol there comes from the field's own `CurrencyCfg`.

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
        FirstDayOfWeek: time.Monday,
        Use24H:         false,
    },
    Currency: gui.CurrencyFormat{
        Symbol:   "£",
        Code:     "GBP",
        Position: gui.AffixPrefix,
        Decimals: 2,
    },
    TextDir: gui.TextDirLTR,
    // Labels, month and weekday names, and number settings left
    // out here are the English ones.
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
