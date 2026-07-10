![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Normalizes standard English hyphens (`-`) to the proper Hebrew hyphen, known as **Maqaf** (`־`). 

In Hebrew typography, the Maqaf is a unique character that connects words (similar to a hyphen but visually attached to the letters). This function is "smart": it ONLY replaces standard hyphens if they are strictly located between two Hebrew letters. This ensures that English compound words, URLs, and phone numbers remain completely untouched.

## 📝 Syntax

```typescript
normalizeMaqaf(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing standard hyphens to normalize to Hebrew Maqaf. |

### Returns
* `string` : Returns the text with valid hyphens converted to Maqaf (`־`). Returns the original string unchanged if it is empty, `null`, or contains no valid Hebrew hyphenations.

## 💡 Examples

### Basic Usage
```typescript
import { normalizeMaqaf } from 'rtl-text-tools';

// Standard hyphen between Hebrew letters -> Maqaf
normalizeMaqaf("בית-ספר");       // "בית־ספר" (School)
normalizeMaqaf("ארץ-ישראל");     // "ארץ־ישראל" (Eretz Yisrael)

// Already correct Maqaf remains unchanged
normalizeMaqaf("בית־ספר");       // "בית־ספר"
```

### Smart Edge Cases (What it ignores)
The function specifically looks for Hebrew characters on *both* sides of the hyphen. If the surrounding text is English, numbers, or symbols, it leaves the standard hyphen alone:
```typescript
import { normalizeMaqaf } from 'rtl-text-tools';

// English compound words are preserved
normalizeMaqaf("well-known fact"); 
// Output: "well-known fact"

// URLs and domains are preserved
normalizeMaqaf("https://example-site.com"); 
// Output: "https://example-site.com"

// Phone numbers are preserved
normalizeMaqaf("050-123-4567"); 
// Output: "050-123-4567"

// Mixed text: only the Hebrew part is affected
normalizeMaqaf("This is a בית-ספר and a well-known fact"); 
// Output: "This is a בית־ספר and a well-known fact"
```

## ⚙️ Technical Details & Compatibility

* **Smart Regex Matching:** It uses a regular expression with capture groups (`$1` and `$2`) to check for Hebrew characters (Alef-Tav `\u05D0-\u05EA` and Yiddish ligatures `\u05F0-\u05F2`) immediately before and after the hyphen.
* **Context-Aware:** Because it requires a Hebrew character on both sides, it is impossible for this function to accidentally break an English URL, an email address, or a numeric sequence.
* **IE11 Compatibility:** The function uses standard `String.prototype.replace()` with capture groups, avoiding modern ES6+ features to ensure full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `normalizeMaqaf()` as part of the Hebrew language enhancements for deep typographic normalization.