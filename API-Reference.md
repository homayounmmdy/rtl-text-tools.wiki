Welcome to the **API Reference** for `rtl-text-tools`. 

This section provides comprehensive documentation for every function available in the library. Click on any function name to view its detailed parameters, return types, and usage examples.

## 🧩 Core Functions

The main entry points for text detection, normalization, and all-in-one processing.

* **[hasRTL()](./hasRTL)** — Detect if text contains Right-to-Left characters.
* **[hasHebrew()](./hasHebrew)** — Specifically detect Hebrew characters.
* **[fixRTL()](./fixRTL)** — The main function that applies all RTL text fixes at once. *(Features strict TypeScript intellisense that adapts options based on the selected language).*

## 🔍 Language Detection

Detect specific RTL languages and regional scripts beyond standard Arabic and Hebrew.

* **[hasKurdish()](./hasKurdish)** — Detect Kurdish (Sorani/Kurmanji) characters.
* **[hasPashto()](./hasPashto)** — Detect Pashto characters.
* **[hasSindhi()](./hasSindhi)** — Detect Sindhi characters.
* **[hasUyghur()](./hasUyghur)** — Detect Uyghur characters.
* **[hasPunjabi()](./hasPunjabi)** — Detect Punjabi (Shahmukhi) characters.

## 🔢 Digit Conversion

Utilities for converting standard Latin numerals (0-9) into localized digit formats, including smart decimal handling.

* **[toArabicDigits()](./toArabicDigits)** — Convert to Arabic-Indic numerals (`٠–٩`).
* **[toPersianDigits()](./toPersianDigits)** — Convert to Extended Persian numerals (`۰–۹`).
* **[toPersianDecimal()](./toPersianDecimal)** — Smart decimal conversion that safely ignores IP addresses and version numbers (e.g., `192.168.1.1`, `1.2.0`) to prevent unwanted conversions.

## 🔣 Punctuation & Brackets

Tools for fixing, converting, and repositioning punctuation marks and brackets for proper RTL rendering.

* **[convertPunctuation()](./convertPunctuation)** — Convert `, ; ?` to RTL equivalents `، ؛ ؟`. *(Smart: Automatically skips Hebrew text to preserve Western punctuation).*
* **[fixBracket()](./fixBracket)** — Convert and fix brackets for general RTL or specific Arabic contexts.
* **[moveEllipsis()](./moveEllipsis)** — Move trailing `...` or `…` to the start of RTL text.
* **[toQuranicBrackets()](./toQuranicBrackets)** — Convert standard brackets to Quranic brackets `﴿ ﴾` for Arabic text.

## 🌍 Language-Specific Normalizers

Deep normalization utilities tailored for the unique typographic rules of specific RTL languages.

### 🇸🇦 Arabic
* **[normalizeArabicAlef()](./normalizeArabicAlef)** — Normalize various forms of Alef to the standard Alef.
* **[normalizeArabicYeh()](./normalizeArabicYeh)** — Normalize Persian/Urdu Yeh to Arabic Yeh.
* **[expandArabicHonorifics()](./expandArabicHonorifics)** — Expand common Arabic honorifics (e.g., PBUH, SWT).

### 🇮🇷 Persian
* **[normalizePersianChars()](./normalizePersianChars)** — Fix common Persian character typos (e.g., Arabic Kaf/Yeh to Persian).
* **[normalizeTehMarbuta()](./normalizeTehMarbuta)** — Convert Arabic Teh Marbuta to Persian Heh (`ه`).
* **[removePersianDiacritics()](./removePersianDiacritics)** — Strip Persian-specific diacritics (Fatha, Kasra, etc.).

### 🇮🇱 Hebrew
* **[normalizeMaqaf()](./normalizeMaqaf)** — Normalize Hebrew hyphens (Maqaf) to the correct Unicode character.
* **[fixHebrewFinalForms()](./fixHebrewFinalForms)** — Ensure correct usage of Hebrew final letter forms (ך, ם, ן, etc.).
* **[normalizeHebrewQuotes()](./normalizeHebrewQuotes)** — Convert standard quotes to proper Hebrew quotation marks.

### 🇵🇰 Urdu
* **[normalizeUrduTehMarbuta()](./normalizeUrduTehMarbuta)** — Normalize Teh Marbuta for Urdu context.
* **[expandUrduHonorifics()](./expandUrduHonorifics)** — Expand common Urdu honorifics and abbreviations.
* **[removeUrduDiacritics()](./removeUrduDiacritics)** — Strip Urdu-specific diacritics.

## 🎨 Bidi & Styling

Helpers for managing bidirectional (bidi) text rendering in plain-text contexts, applying CSS styles, and manipulating DOM attributes.

* **[wrapRTL()](./wrapRTL)** — Wrap text with Unicode bidi control characters to force RTL rendering.
* **[wrapLTR()](./wrapLTR)** — Wrap text with Unicode bidi control characters to force LTR rendering.
* **[getRTLStyles()](./getRTLStyles)** — Get a ready-to-use `{ direction, unicodeBidi }` style object for RTL.
* **[getLTRStyles()](./getLTRStyles)** — Get a ready-to-use `{ direction, unicodeBidi }` style object for LTR.
* **[setDirAttribute()](./setDirAttribute)** — Set `dir` and `lang` attributes directly on DOM elements.

### 💡 Need Help?
If you can't find what you're looking for in the API documentation, check out the **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** page or **[open an issue](https://github.com/homayounmmdy/rtl-text-tools/issues)** on GitHub.