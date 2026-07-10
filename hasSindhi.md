![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Detects if a given string contains **Sindhi** characters. Sindhi is written using the Arabic script but includes several unique letters that are not found in standard Arabic or Persian. This function specifically checks for those unique Sindhi characters to accurately identify the language.

## 📝 Syntax

```typescript
hasSindhi(text: string): boolean
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to check for Sindhi characters. |

### Returns
* `boolean` : Returns `true` if the text contains at least one Sindhi-specific character, otherwise `false`. Returns `false` for empty strings, `null`, or `undefined`.

## 💡 Examples

### Basic Usage
```typescript
import { hasSindhi } from 'rtl-text-tools';

hasSindhi("سلام");           // false (Standard Arabic characters only)
hasSindhi("ڀلي");            // true  (Contains ڀ - U+0680)
hasSindhi("ٺٽ");             // true  (Contains ٺ - U+067A)
hasSindhi("Hello");          // false (English/LTR)
hasSindhi("");               // false (Empty string)
```

### Differentiating Sindhi from Arabic/Persian
Because Sindhi shares most of its alphabet with Arabic and Persian, standard RTL detection isn't enough to identify it. Use `hasSindhi()` to apply Sindhi-specific UI or logic:
```typescript
import { hasRTL, hasSindhi } from 'rtl-text-tools';

const userInput = "ڀلي ڪري آيا";

if (hasSindhi(userInput)) {
  // Apply Sindhi-specific font or locale settings
  applySindhiLocale(); 
} else if (hasRTL(userInput)) {
  // Fallback to general Arabic/Persian RTL styles
  applyArabicStyles();
}
```

## 🌍 Supported Sindhi-Specific Characters

Sindhi uses the Arabic script but adds several unique letters to represent sounds not present in Arabic. This function checks for the following specific Unicode characters:

| Character | Name | Unicode Range |
|-----------|------|---------------|
| ٺ | Arabic Letter Tteheh | `\u067A` |
| ٿ | Arabic Letter Teh with Ring | `\u067F` |
| ڀ | Arabic Letter Beeh | `\u0680` |
| ڄ | Arabic Letter Ddal | `\u0684` |
| ڃ | Arabic Letter Nyeh | `\u0683` |
| ڇ | Arabic Letter Tcheheh | `\u0687` |

## ⚙️ Technical Details & Compatibility

* **IE11 Compatibility:** The underlying regular expression intentionally avoids the ES6 `u` (unicode) flag to ensure full compatibility with legacy browsers like IE11.
* **BMP Only:** It relies entirely on Basic Multilingual Plane (BMP) code points (`\uXXXX`), which work perfectly without the `u` flag.
* **Performance:** Like other detection functions in the library, the regex is optimized for fast execution, returning `true` the moment it finds the first matching Sindhi character without scanning the entire string.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns `false` without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `hasSindhi()` to detect Sindhi characters as part of the minor languages detection update.