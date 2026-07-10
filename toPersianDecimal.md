![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Converts standard Latin decimal dots (`.`) to the Persian Momayyez / Arabic Decimal Separator (`٫`). 

What makes this function special is its "smart" conversion: it ONLY replaces the dot if it is strictly part of a simple decimal number (e.g., `12.5`). It safely ignores and preserves IP addresses (e.g., `192.168.1.1`), version numbers (e.g., `1.2.0`), and file extensions, preventing unwanted text corruption.

## 📝 Syntax

```typescript
toPersianDecimal(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing decimal numbers to convert. |

### Returns
* `string` : Returns the text with decimal dots converted to the Persian Momayyez (`٫`). Returns the original string unchanged if it is empty, `null`, or contains no valid simple decimal numbers.

## 💡 Examples

### Basic Usage
```typescript
import { toPersianDecimal } from 'rtl-text-tools';

toPersianDecimal("Price: 12.5");      // "Price: 12٫5"
toPersianDecimal("Value is 99.99");   // "Value is 99٫99"
toPersianDecimal("No decimals here"); // "No decimals here"
```

### Smart Edge Cases (What it ignores)
The function is specifically designed to leave complex number sequences and strings with multiple dots untouched:
```typescript
import { toPersianDecimal } from 'rtl-text-tools';

// IP addresses are preserved (multiple dots)
toPersianDecimal("Server IP: 192.168.1.1"); 
// Output: "Server IP: 192.168.1.1"

// Version numbers are preserved (multiple dots)
toPersianDecimal("Update to version 1.2.0"); 
// Output: "Update to version 1.2.0"

// File extensions are preserved (no digits before the dot)
toPersianDecimal("Open file.js and style.css"); 
// Output: "Open file.js and style.css"
```

## ⚙️ Technical Details & Compatibility

* **Smart Regex Matching:** It uses a regular expression (`/\d[\d.]*\d/g`) to find sequences of digits and dots. It then counts the number of dots in the matched sequence.
* **Strict Conversion:** It only performs the replacement if the sequence contains **exactly one dot**. If there are multiple dots (like in an IP address or version number), it returns the original sequence untouched.
* **IE11 Compatibility:** The function uses standard `String.prototype.replace()` and avoids modern ES6+ features, ensuring full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `toPersianDecimal()` with smart decimal conversion that safely ignores IP addresses and version numbers to prevent unwanted conversions.