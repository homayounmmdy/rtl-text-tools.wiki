![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Normalizes Arabic letters that are commonly mistyped instead of their Persian equivalents. Arabic keyboards often output Arabic Yeh (`ي`) instead of Persian Yeh (`ی`), and Arabic Kaf (`ك`) instead of Persian Kaf (`ک`). 

This causes significant rendering issues in Iranian fonts where the Arabic letters look completely out of place, have different dot placements, or break cursive connections. This function ensures consistent, correct, and beautiful Persian typography.

## 📝 Syntax

```typescript
normalizePersianChars(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing Arabic characters to normalize to Persian. |

### Returns
* `string` : Returns the text with Arabic Yeh and Kaf converted to their Persian equivalents. Returns the original string unchanged if it is empty, `null`, or contains no target characters.

## 💡 Examples

### Basic Usage
```typescript
import { normalizePersianChars } from 'rtl-text-tools';

// Arabic Yeh (ي) -> Persian Yeh (ی)
normalizePersianChars("ايران");   // "ایران"

// Arabic Kaf (ك) -> Persian Kaf (ک)
normalizePersianChars("كتاب");    // "کتاب"

// Combined
normalizePersianChars("علي كتب كتاب"); // "علی کتب کتاب"
```

### Fixing Font Rendering Issues
If you are using a premium Persian font (like IranSans, Vazirmatn, etc.), Arabic characters will often look visually disconnected or have the wrong number of dots. Run user-generated content through this function before rendering:
```typescript
import { normalizePersianChars, fixRTL } from 'rtl-text-tools';

const userComment = "اين يك متن عربي است"; // Typed with Arabic keyboard

// Fix the characters, then apply standard RTL fixes
const cleanText = fixRTL(normalizePersianChars(userComment));
// Output: "این یک متن عربی است" (Now renders perfectly with Persian fonts)
```

## 🌍 Character Mapping

This function specifically targets the following Arabic characters and replaces them with their Persian equivalents:

| Original Character | Name | Unicode | Replaced With | Persian Name |
|--------------------|------|---------|---------------|--------------|
| ي | Arabic Yeh | `\u064A` | ی (`\u06CC`) | Persian Yeh |
| ك | Arabic Kaf | `\u0643` | ک (`\u06A9`) | Persian Kaf |

## ⚙️ Technical Details & Compatibility

* **Chained Replacements:** The function uses a chain of standard `String.prototype.replace()` methods with global regular expressions to ensure every instance of the targeted characters is replaced.
* **Typography Preservation:** By converting these characters, you ensure that the text will correctly connect and render according to Persian typographic rules, which is crucial for professional UI design in Iran.
* **IE11 Compatibility:** It avoids modern string methods and the ES6 `u` regex flag, ensuring full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `normalizePersianChars()` as part of the Persian language enhancements to fix common keyboard mistyping and font rendering issues.