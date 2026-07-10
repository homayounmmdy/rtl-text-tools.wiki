![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Converts the Arabic Teh Marbuta (`ة`) to the Persian Heh (`ه`). 

In Persian, words that end with an "eh" sound (like رساله or نامه) must use the standard Heh. The Teh Marbuta is strictly an Arabic character; using it in Persian text breaks cursive font rendering, causes visual inconsistencies, and confuses Persian spellcheckers. This function ensures your Persian text is typographically correct.

## 📝 Syntax

```typescript
normalizeTehMarbuta(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing Arabic Teh Marbuta to normalize to Persian Heh. |

### Returns
* `string` : Returns the text with all instances of Teh Marbuta (`ة`) converted to the standard Heh (`ه`). Returns the original string unchanged if it is empty, `null`, or contains no Teh Marbuta.

## 💡 Examples

### Basic Usage
```typescript
import { normalizeTehMarbuta } from 'rtl-text-tools';

// Arabic Teh Marbuta (ة) -> Persian Heh (ه)
normalizeTehMarbuta("رسالة");   // "رساله"
normalizeTehMarbuta("شجرة");    // "شجره"
normalizeTehMarbuta("عائلة");   // "عائله"

// Already correct Persian text remains unchanged
normalizeTehMarbuta("نامه");    // "نامه"
```

### Fixing Font Rendering and Spellchecking
When processing user-generated content or importing data from Arabic sources, Teh Marbuta might slip into Persian text. This causes premium Persian fonts (like Vazirmatn or IranSans) to render the character incorrectly or disconnect it from the previous letter.
```typescript
import { normalizeTehMarbuta, fixRTL } from 'rtl-text-tools';

const rawPersianText = "این یک رسالة مهم است"; // Contains Arabic ة

// Normalize the character, then apply standard RTL fixes
const cleanText = fixRTL(normalizeTehMarbuta(rawPersianText));
// Output: "این یک رساله مهم است" (Now renders perfectly and passes spellcheck)
```

## 🌍 Character Mapping

This function specifically targets the following Arabic character and replaces it with the standard Persian Heh:

| Original Character | Name | Unicode | Replaced With | Persian Name |
|--------------------|------|---------|---------------|--------------|
| ة | Teh Marbuta | `\u0629` | ه (`\u0647`) | Heh / Doachashmee |

## ⚙️ Technical Details & Compatibility

* **Direct Replacement:** The function uses a standard `String.prototype.replace()` method with a global regular expression (`/\u0629/g`) to ensure every instance of the targeted character is replaced.
* **Typography Preservation:** By converting this character, you ensure that the text will correctly connect and render according to Persian typographic rules, which is crucial for professional UI design and accurate text processing in Iran.
* **IE11 Compatibility:** It avoids modern string methods and the ES6 `u` regex flag, ensuring full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `normalizeTehMarbuta()` as part of the Persian language enhancements to fix common Arabic character intrusions and improve font rendering.