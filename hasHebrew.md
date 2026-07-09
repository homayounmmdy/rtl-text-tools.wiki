![Introduced in v1.1.0](https://img.shields.io/badge/Introduced_in-v1.1.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Detects if a given string specifically contains **Hebrew** characters. While `hasRTL()` checks for all Right-to-Left scripts (Arabic, Persian, Hebrew, etc.), this function is useful when you need to apply Hebrew-specific logic, such as different font rendering, specific bidirectional handling, or distinct UI layouts.

## 📝 Syntax

```typescript
hasHebrew(text: string): boolean
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to check for Hebrew characters. |

### Returns
* `boolean` : Returns `true` if the text contains at least one Hebrew character, otherwise `false`. Returns `false` for empty strings, `null`, or `undefined`.

## 💡 Examples

### Basic Usage
```typescript
import { hasHebrew } from 'rtl-text-tools';

hasHebrew("Hello");    // false (English/LTR)
hasHebrew("שלום");     // true  (Hebrew)
hasHebrew("مرحبا");    // false (Arabic/Persian - not Hebrew)
hasHebrew("123");      // false (Numbers only)
hasHebrew("");         // false (Empty string)
```

### Differentiating Hebrew from Arabic/Persian
Use it alongside `hasRTL()` to apply language-specific styles or logic:
```typescript
import { hasRTL, hasHebrew } from 'rtl-text-tools';

const userInput = "שלום עולם";

if (hasHebrew(userInput)) {
  // Apply Hebrew-specific font or layout
  applyHebrewStyles(); 
} else if (hasRTL(userInput)) {
  // Apply general Arabic/Persian RTL styles
  applyArabicStyles();
}
```

## 🌍 Supported Unicode Ranges

This function checks against the specific Unicode ranges for the Hebrew script:

| Script / Block | Unicode Range |
|----------------|---------------|
| Hebrew (Standard Block) | `\u0590-\u05FF` |
| Hebrew Presentation Forms | `\uFB1D-\uFB4F` |

## ⚙️ Technical Details & Compatibility

* **IE11 Compatibility:** The underlying regular expression intentionally avoids the ES6 `u` (unicode) flag to ensure full compatibility with legacy browsers like IE11.
* **BMP Only:** It relies entirely on Basic Multilingual Plane (BMP) code points (`\uXXXX`), which work perfectly without the `u` flag.
* **Performance:** Like `hasRTL()`, the regex is optimized for fast execution, returning `true` the moment it finds the first matching character without scanning the entire string.

### 📜 Version History
* **v1.1.0:** Added `hasHebrew` as a dedicated function to detect Hebrew characters specifically.