![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Detects if a given string contains **Kurdish (Sorani)** characters. Kurdish is written using the Arabic script but includes several unique letters that are not found in standard Arabic or Persian. This function specifically checks for those unique Kurdish characters to accurately identify the language.

## 📝 Syntax

```typescript
hasKurdish(text: string): boolean
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to check for Kurdish characters. |

### Returns
* `boolean` : Returns `true` if the text contains at least one Kurdish-specific character, otherwise `false`. Returns `false` for empty strings, `null`, or `undefined`.


## 💡 Examples

### Basic Usage
```typescript
import { hasKurdish } from 'rtl-text-tools';

hasKurdish("بەخێربێیت");       // false (Standard Arabic/Persian characters only)
hasKurdish("سڵاو، چۆنیت؟");     // true  (Contains ڵ - U+06B5)
hasKurdish("ڤۆلی");             // true  (Contains ڤ - U+06A4)
hasKurdish("Hello");            // false (English/LTR)
hasKurdish("");                 // false (Empty string)
```

### Differentiating Kurdish from Arabic/Persian
Because Kurdish shares most of its alphabet with Arabic and Persian, standard RTL detection isn't enough to identify it. Use `hasKurdish()` to apply Kurdish-specific UI or logic:
```typescript
import { hasRTL, hasKurdish } from 'rtl-text-tools';

const userInput = "بەخێربێیت بۆ ڤۆلی";

if (hasKurdish(userInput)) {
  // Apply Kurdish-specific font or locale settings
  applyKurdishLocale(); 
} else if (hasRTL(userInput)) {
  // Fallback to general Arabic/Persian RTL styles
  applyArabicStyles();
}
```

## 🌍 Supported Kurdish-Specific Characters

Kurdish (Sorani) uses the Arabic script but adds several unique letters to represent sounds not present in Arabic. This function checks for the following specific Unicode characters:

| Character | Name | Unicode Range |
|-----------|------|---------------|
| ڤ | Arabic Letter Veh | `\u06A4` |
| ڧ | Arabic Letter Keheh | `\u06A7` |
| ڵ | Arabic Letter Lam with Dot Below | `\u06B5` |
| ڕ | Arabic Letter Reh with Dot Below | `\u0695` |
| ۆ | Arabic Letter OE | `\u06C6` |
| ێ | Arabic Letter E | `\u06CE` |

## ⚙️ Technical Details & Compatibility

* **IE11 Compatibility:** The underlying regular expression intentionally avoids the ES6 `u` (unicode) flag to ensure full compatibility with legacy browsers like IE11.
* **BMP Only:** It relies entirely on Basic Multilingual Plane (BMP) code points (`\uXXXX`), which work perfectly without the `u` flag.
* **Performance:** Like other detection functions in the library, the regex is optimized for fast execution, returning `true` the moment it finds the first matching Kurdish character without scanning the entire string.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns `false` without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `hasKurdish()` to detect Kurdish (Sorani) characters as part of the minor languages detection update.