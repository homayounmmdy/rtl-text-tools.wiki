Welcome to the **API Reference** for `rtl-text-tools`. 

This section provides comprehensive documentation for every function available in the library. Click on any function name to view its detailed parameters, return types, and usage examples.

## 🧩 Core Functions

The main entry points for text detection, normalization, and all-in-one processing.

* **[hasRTL()](./hasRTL)** — Detect if text contains Right-to-Left characters.
* **[hasHebrew()](./hasHebrew)** — Specifically detect Hebrew characters.
* **[normalizeDirection()](./normalizeDirection)** — Fix mixed RTL/LTR text readability issues.
* **[fixRTL()](./fixRTL)** — The main function that applies all RTL text fixes at once.

## 🔢 Digit Conversion

Utilities for converting standard Latin numerals (0-9) into localized digit formats.

* **[toArabicDigits()](./toArabicDigits)** — Convert to Arabic-Indic numerals (`٠–٩`).
* **[toPersianDigits()](./toPersianDigits)** — Convert to Extended Persian numerals (`۰–۹`).

## 🔣 Punctuation & Brackets

Tools for fixing, converting, and repositioning punctuation marks and brackets for proper RTL rendering.

* **[convertPunctuation()](./convertPunctuation)** — Convert `, ; ?` to RTL equivalents `، ؛ ؟`.
* **[fixBracket()](./fixBracket)** — Convert and fix brackets for general RTL or specific Arabic contexts.
* **[moveEllipsis()](./moveEllipsis)** — Move trailing `...` or `…` to the start of RTL text.

## 🎨 Bidi & Styling

Helpers for managing bidirectional (bidi) text rendering in plain-text contexts, applying CSS styles, and manipulating DOM attributes.

* **[wrapRTL()](./wrapRTL)** — Wrap text with Unicode bidi control characters to force RTL rendering.
* **[wrapLTR()](./wrapLTR)** — Wrap text with Unicode bidi control characters to force LTR rendering.
* **[getRTLStyles()](./getRTLStyles)** — Get a ready-to-use `{ direction, unicodeBidi }` style object for RTL.
* **[getLTRStyles()](./getLTRStyles)** — Get a ready-to-use `{ direction, unicodeBidi }` style object for LTR.
* **[setDirAttribute()](./setDirAttribute)** — Set `dir` and `lang` attributes directly on DOM elements.


### 💡 Need Help?
If you can't find what you're looking for in the API documentation, check out the **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** page or **[open an issue](https://github.com/homayounmmdy/rtl-text-tools/issues)** on GitHub.