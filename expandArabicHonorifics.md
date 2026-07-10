![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Expands Unicode Islamic honorific ligatures into their full, readable text forms. 

Many fonts and operating systems do not render these specialized ligatures correctly, often resulting in empty boxes (tofu) or broken text. This function replaces them with the actual, universally renderable, and searchable Arabic text, ensuring your content displays perfectly across all devices and fonts.

## 📝 Syntax

```typescript
expandArabicHonorifics(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing Islamic honorific ligatures to expand. |

### Returns
* `string` : Returns the text with all supported ligatures expanded into their full Arabic text forms. Returns the original string unchanged if it is empty, `null`, or contains no ligatures.

## 💡 Examples

### Basic Usage
```typescript
import { expandArabicHonorifics } from 'rtl-text-tools';

expandArabicHonorifics("محمد ﷺ"); 
// Output: "محمد صلى الله عليه وسلم"

expandArabicHonorifics("﷽"); 
// Output: "بسم الله الرحمن الرحيم"

expandArabicHonorifics("الرحمن ﷻ"); 
// Output: "الرحمن جل جلاله"
```

### Fixing Broken UI Rendering
If you are pulling data from a database or an API where users have typed these ligatures, they might look like missing characters on your website. Run the text through this function before rendering:
```typescript
import { expandArabicHonorifics, fixRTL } from 'rtl-text-tools';

const rawTextFromDB = "قال رسول الله ﷺ";

// Expand ligatures first, then apply standard RTL fixes
const safeText = fixRTL(expandArabicHonorifics(rawTextFromDB));
// Output: "قال رسول الله صلى الله عليه وسلم" (with digits/punctuation fixed)
```

## 🌍 Character Mapping

This function specifically targets the following Unicode ligatures and replaces them with their full Arabic text equivalents:

| Original Character | Name | Unicode | Replaced With (Full Text) |
|--------------------|------|---------|---------------------------|
| ﷺ |ligature Sallallahou Alayhe Wasallam | `\uFDFA` | صلى الله عليه وسلم |
| ﷻ | Ligature Jallajalalouhou | `\uFDFB` | جل جلاله |
| ﷽ | Ligature Bismillah Ar-Rahman Ar-Raheem | `\uFDFD` | بسم الله الرحمن الرحيم |
| ﷴ | Ligature Mohammad | `\uFDF4` | محمد |

## ⚙️ Technical Details & Compatibility

* **Chained Replacements:** The function uses a chain of standard `String.prototype.replace()` methods with global regular expressions to ensure every instance of the targeted ligatures is expanded.
* **Searchability:** By converting a single ligature character into multiple standard characters, the text becomes fully searchable and indexable by standard search engines and database queries.
* **IE11 Compatibility:** It avoids modern string methods and the ES6 `u` regex flag, ensuring full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `expandArabicHonorifics()` as part of the Arabic language enhancements to fix font rendering issues and improve text searchability.