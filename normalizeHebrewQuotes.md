![Introduced in v1.2.0](https://img.shields.io/badge/Introduced_in-v1.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Normalizes standard single (`'`) and double (`"`) quotes to their proper Hebrew typographic equivalents: **Geresh** (`׳`) and **Gershayim** (`״`). 

This function is highly context-aware. It ONLY replaces quotes if they are adjacent to Hebrew letters, spaces, or string boundaries. This ensures that English contractions (like "don't"), mixed-language text, and code snippets remain completely untouched and unbroken.

## 📝 Syntax

```typescript
normalizeHebrewQuotes(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing standard quotes to normalize to Hebrew punctuation. |

### Returns
* `string` : Returns the text with valid quotes converted to Geresh and Gershayim. Returns the original string unchanged if it is empty, `null`, or contains no valid Hebrew quote contexts.

## 💡 Examples

### Basic Usage
```typescript
import { normalizeHebrewQuotes } from 'rtl-text-tools';

// Single quotes around a Hebrew word -> Geresh
normalizeHebrewQuotes("הוא אמר 'שלום'"); 
// Output: "הוא אמר ׳שלום׳"

// Double quotes around a Hebrew word -> Gershayim
normalizeHebrewQuotes("המילה \"דוגמה\" היא יפה"); 
// Output: "המילה ״דוגמה״ היא יפה"
```

### Smart Edge Cases (What it ignores)
The function specifically checks for Hebrew characters around the quotes. If the surrounding text is English, numbers, or code, it leaves the standard quotes alone:
```typescript
import { normalizeHebrewQuotes } from 'rtl-text-tools';

// English contractions are preserved
normalizeHebrewQuotes("don't stop"); 
// Output: "don't stop"

// Code snippets and strings are preserved
normalizeHebrewQuotes("const x = 'hello';"); 
// Output: "const x = 'hello';"

// Mixed text: only the Hebrew part is affected
normalizeHebrewQuotes("He said 'שלום' but I said 'no'"); 
// Output: "He said ׳שלום׳ but I said 'no'"
```

## 🌍 Character Mapping

This function targets standard ASCII quotes and replaces them with their Hebrew equivalents when in the correct context:

| Original Character | Name | Replaced With | Hebrew Name | Unicode |
|--------------------|------|---------------|-------------|---------|
| `'` | Single Quote | ׳ | Geresh | `\u05F3` |
| `"` | Double Quote | ״ | Gershayim | `\u05F4` |

## ⚙️ Technical Details & Compatibility

* **Context-Aware Regex:** The function uses a series of regular expressions with capture groups to check for Hebrew characters (`\u05D0-\u05EA` and Yiddish ligatures `\u05F0-\u05F2`), spaces, or string boundaries (`^` / `$`) immediately before and after the quotes.
* **Safe for Mixed Content:** Because it requires a Hebrew character, space, or boundary on both sides of the quote, it is impossible for this function to accidentally break an English contraction, an email address, or a JavaScript string.
* **IE11 Compatibility:** The function uses standard `String.prototype.replace()` with capture groups, avoiding modern ES6+ features like lookbehind assertions to ensure full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.2.0:** Added `normalizeHebrewQuotes()` as part of the Hebrew language enhancements for deep typographic normalization.