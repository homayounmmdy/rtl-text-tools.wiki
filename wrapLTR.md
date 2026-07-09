![Introduced in v1.0.0](https://img.shields.io/badge/Introduced_in-v1.0.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Wraps text with invisible Unicode bidirectional (bidi) control characters to force LTR (Left-to-Right) rendering. This is incredibly useful for embedding LTR content—such as URLs, email addresses, code snippets, or standard numbers inside an RTL paragraph. 

Without these markers, LTR text embedded in RTL content can visually break, causing punctuation to jump to the wrong side or the text to appear reversed.

## 📝 Syntax

```typescript
wrapLTR(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The LTR text to wrap with bidi control characters. |

### Returns
* `string` : The text wrapped with LTR bidi markers. 
* Returns the original string unchanged if it is empty, `null`, or `undefined`.

## 💡 Examples

### Basic Usage
```typescript
import { wrapLTR } from 'rtl-text-tools';

wrapLTR("https://example.com"); 
// Output: "\u200E\u202Ahttps://example.com\u202C"
// (Visually looks exactly like the URL, but is forced to render LTR)
```

### Embedding Inside RTL Text
When you have a URL or an English phrase inside an Arabic or Persian sentence, wrapping the LTR parts ensures the sentence flows correctly:
```typescript
import { wrapLTR } from 'rtl-text-tools';

const rtlSentence = "برای اطلاعات بیشتر به سایت ما مراجعه کنید: " + wrapLTR("https://example.com");

// Without wrapLTR, the URL might cause the colon or surrounding text to visually flip.
// With wrapLTR, the URL is isolated and renders perfectly left-to-right.
```

### Combining with `wrapRTL`
If you are building a complex plain-text string, you can mix both wrappers to isolate different directional parts:
```typescript
import { wrapRTL, wrapLTR } from 'rtl-text-tools';

const complexText = wrapRTL("مرحبا، کد پیگیری شما " + wrapLTR("12345") + " است.");
```

## ⚙️ Technical Details & Compatibility

* **How It Works:** It prepends the Left-to-Right Mark (`LRM`, `\u200E`) and Left-to-Right Embedding (`LRE`, `\u202A`) characters, and appends the Pop Directional Formatting (`PDF`, `\u202C`) character. These are zero-width, invisible characters that instruct the Unicode Bidirectional Algorithm to treat the enclosed text as strictly LTR, isolating it from the surrounding RTL context.
* **Legacy Compatibility:** The `LRE`/`PDF` control characters are widely supported (IE8+) and are the most reliable way to force correct bidi rendering in older browsers or environments (like plain text emails) that lack CSS support.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.0.0:** Added `wrapLTR` to provide Unicode bidi markers for plain-text contexts and safe LTR embedding.