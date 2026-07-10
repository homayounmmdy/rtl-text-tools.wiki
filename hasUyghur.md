![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Detects if a given string contains **Uyghur** characters. Uyghur is written using the Arabic script but includes several unique vowels and letters that are not found in standard Arabic or Persian. This function specifically checks for those unique Uyghur characters to accurately identify the language.

## 📝 Syntax

```typescript
hasUyghur(text: string): boolean
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to check for Uyghur characters. |

### Returns
* `boolean` : Returns `true` if the text contains at least one Uyghur-specific character, otherwise `false`. Returns `false` for empty strings, `null`, or `undefined`.

## 💡 Examples

### Basic Usage
```typescript
import { hasUyghur } from 'rtl-text-tools';

hasUyghur("سلام");           // false (Standard Arabic characters only)
hasUyghur("ياخشى");          // true  (Contains ى - wait, let's use ۋ - U+06CB)
hasUyghur("ئۇيغۇر");         // true  (Contains ۇ - U+06C7 and ۈ - U+06C8)
hasUyghur("Hello");          // false (English/LTR)
hasUyghur("");               // false (Empty string)
```

### Differentiating Uyghur from Arabic/Persian
Because Uyghur shares most of its alphabet with Arabic and Persian, standard RTL detection isn't enough to identify it. Use `hasUyghur()` to apply Uyghur-specific UI or logic:
```typescript
import { hasRTL, hasUyghur } from 'rtl-text-tools';

const userInput = "ئۇيغۇر تىلى";

if (hasUyghur(userInput)) {
  // Apply Uyghur-specific font or locale settings
  applyUyghurLocale(); 
} else if (hasRTL(userInput)) {
  // Fallback to general Arabic/Persian RTL styles
  applyArabicStyles();
}
```

## 🌍 Supported Uyghur-Specific Characters

Uyghur uses the Arabic script but adds several unique letters to represent specific vowels and sounds not present in Arabic. This function checks for the following specific Unicode characters:

| Character | Name | Unicode Range |
|-----------|------|---------------|
| ې | Arabic Letter E | `\u06D0` |
| ۇ | Arabic Letter U | `\u06C7` |
| ۆ | Arabic Letter OE | `\u06C6` |
| ۈ | Arabic Letter Yu | `\u06C8` |
| ۋ | Arabic Letter Ve | `\u06CB` |
| ھ | Arabic Letter Heh Doachashmee | `\u06BE` |

## ⚙️ Technical Details & Compatibility

* **IE11 Compatibility:** The underlying regular expression intentionally avoids the ES6 `u` (unicode) flag to ensure full compatibility with legacy browsers like IE11.
* **BMP Only:** It relies entirely on Basic Multilingual Plane (BMP) code points (`\uXXXX`), which work perfectly without the `u` flag.
* **Performance:** Like other detection functions in the library, the regex is optimized for fast execution, returning `true` the moment it finds the first matching Uyghur character without scanning the entire string.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns `false` without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `hasUyghur()` to detect Uyghur characters as part of the minor languages detection update.