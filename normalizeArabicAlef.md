![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Normalizes all variations of the Arabic letter Alef to the plain, standard Alef (`ا`). This is an essential utility for building search engines, text comparison algorithms, and indexing systems, where different Alef forms (آ, أ, إ, ٱ) are typically treated as identical characters.

## 📝 Syntax

```typescript
normalizeArabicAlef(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The Arabic text containing Alef variations to normalize. |

### Returns
* `string` : Returns the text with all Alef variants converted to the plain Alef (`ا`). Returns the original string unchanged if it is empty, `null`, or contains no Alef variants.

## 💡 Examples

### Basic Usage
```typescript
import { normalizeArabicAlef } from 'rtl-text-tools';

normalizeArabicAlef("القرآن");    // "القران" (Alef with Madda -> plain Alef)
normalizeArabicAlef("أحمد");      // "احمد" (Alef with Hamza Above -> plain Alef)
normalizeArabicAlef("إبراهيم");   // "ابراهيم" (Alef with Hamza Below -> plain Alef)
normalizeArabicAlef("ٱسم");       // "اسم" (Alef Wasla -> plain Alef)
```

### Search and Text Comparison
When building a search feature, users might type a word without the correct diacritics or Alef variations. Normalizing both the database text and the user's query ensures accurate matches:
```typescript
import { normalizeArabicAlef } from 'rtl-text-tools';

const databaseText = "إبراهيم";
const userQuery = "ابراهيم";

const normalizedDB = normalizeArabicAlef(databaseText);   // "ابراهيم"
const normalizedQuery = normalizeArabicAlef(userQuery);   // "ابراهيم"

if (normalizedDB === normalizedQuery) {
  console.log("Match found!"); // This will now successfully match
}
```

## 🌍 Character Mapping

This function specifically targets the following Unicode characters and replaces them with the standard Alef (`\u0627`):

| Original Character | Name | Unicode | Replaced With |
|--------------------|------|---------|---------------|
| آ | Alef with Madda Above | `\u0622` | ا (`\u0627`) |
| أ | Alef with Hamza Above | `\u0623` | ا (`\u0627`) |
| إ | Alef with Hamza Below | `\u0625` | ا (`\u0627`) |
| ٱ | Alef Wasla | `\u0671` | ا (`\u0627`) |

## ⚙️ Technical Details & Compatibility

* **Chained Replacements:** The function uses a chain of standard `String.prototype.replace()` methods with global regular expressions to ensure every instance of the targeted characters is replaced.
* **IE11 Compatibility:** It avoids modern string methods and the ES6 `u` regex flag, ensuring full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `normalizeArabicAlef()` as part of the Arabic language enhancements for deep text normalization.