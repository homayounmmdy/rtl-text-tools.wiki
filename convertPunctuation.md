![Introduced in v0.2.0](https://img.shields.io/badge/Introduced_in-v0.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Converts standard LTR (Left-to-Right) punctuation marks into their proper RTL (Right-to-Left) equivalents. It replaces all occurrences of `,`, `;`, and `?` with `،`, `؛`, and `؟` respectively. 

To prevent accidental modifications to English or other LTR text, this function **only applies the conversion if the text actually contains RTL characters**.

## 📝 Syntax

```typescript
convertPunctuation(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to convert punctuation in. |

### Returns
* `string` : The text with RTL-appropriate punctuation marks. 
* Returns the **original string unchanged** if it is empty, `null`, or contains no RTL characters.

### Punctuation Mapping
| LTR Character | RTL Equivalent | Name |
|---------------|----------------|------|
| `,` | `،` | Arabic Comma (U+060C) |
| `;` | `؛` | Arabic Semicolon (U+061B) |
| `?` | `؟` | Arabic Question Mark (U+061F) |

## 💡 Examples

### Basic Usage
```typescript
import { convertPunctuation } from 'rtl-text-tools';

convertPunctuation("مرحبا, كيف حالك?");   
// Output: "مرحبا، كيف حالك؟"

convertPunctuation("نعم؛ لا، ربما؟");   
// Output: "نعم؛ لا، ربما؟"
```

### Safe for LTR Text
If the text does not contain any RTL characters, it is returned completely unchanged:
```typescript
import { convertPunctuation } from 'rtl-text-tools';

convertPunctuation("Hello, world?");      
// Output: "Hello, world?" (No RTL characters = unchanged)

convertPunctuation("Price: 100;");
// Output: "Price: 100;" (No RTL characters = unchanged)
```

## ⚙️ Technical Details & Compatibility

* **IE11 Compatibility:** The function uses an array of global regular expressions (`/\?/g`, `/,/g`, `/;/g`) in a loop to replace all occurrences. This is the IE11-safe way to replace multiple instances, as `String.prototype.replaceAll()` is not available in IE11 or older versions of Safari.
* **Smart Detection:** It runs a quick `hasRTL()` check before processing. If no RTL characters are found, it immediately returns the original string, saving processing time and ensuring English text is never accidentally altered.
* **Global Replacement:** It replaces **all** occurrences of the punctuation marks in the string, not just the first one.

## 📜 Version History
* **v1.0.0:** Fixed a bug where the function only replaced the **first** occurrence of each punctuation mark (added the missing `/g` global flag to the regular expressions).
* **v0.2.0:** Added `convertPunctuation()` to convert LTR punctuation to RTL equivalents.