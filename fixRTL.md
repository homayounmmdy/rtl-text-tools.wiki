![Introduced in v0.2.0](https://img.shields.io/badge/Introduced_in-v0.2.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

The main entry point of `rtl-text-tools`. It applies a comprehensive suite of RTL text transformations in a single call, ensuring your text is properly formatted for Right-to-Left languages like Persian, Arabic, and Hebrew. 

By default, it converts digits, fixes punctuation, repositions ellipses, and corrects bracket rendering. It automatically leaves purely LTR (Left-to-Right) text completely unchanged.

## 📝 Syntax

```typescript
fixRTL(text: string, options?: FixRTLOptions | Language): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to process and fix. |
| `options` | `FixRTLOptions` \| `Language` | *(Optional)* An object to configure specific transformations, or a shorthand string (`'persian'`, `'arabic'`, `'hebrew'`) to set the target language. |

### Returns
* `string`: The processed string with all enabled fixes applied. 
* Returns the **original string unchanged** if it contains no RTL characters.

## 💡 Examples

### Basic Usage (Default: Persian)
```typescript
import { fixRTL } from 'rtl-text-tools';

fixRTL("مرحبا, رقم 123...");
// Output: "...مرحبا، رقم ۱۲۳"  
// (Persian digits, RTL punctuation, ellipsis moved to start)
```

### Switching Languages
```typescript
// Arabic (Uses Arabic-Indic digits)
fixRTL("مرحبا, رقم 123...", { lang: "arabic" });
// Output: "...مرحبا، رقم ١٢٣"

// Hebrew (Keeps standard Latin digits 0-9)
fixRTL("שלום 123", { lang: "hebrew" });
// Output: "שלום 123"
```

### Shorthand Syntax
You can pass the language directly as a string for quick usage:
```typescript
fixRTL("مرحبا, رقم 123...", "arabic");
// Output: "...مرحبا، رقم ١٢٣"
```

### Plain-Text / Email Contexts
Inject invisible Unicode bidi markers for environments where CSS `direction` cannot be applied:
```typescript
fixRTL("مرحبا", { addBidiMarkers: true });
// Output: "\u200F\u202Bمرحبا\u202C" 
// (Wrapped with RLM + RLE ... PDF for plain-text bidi rendering)
```

## ⚙️ Configuration Options (`FixRTLOptions`)

You can fine-tune exactly which transformations are applied by passing an options object. **All fixes are enabled by default** (except `addBidiMarkers`).

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `lang` | `'persian'` \| `'arabic'` \| `'hebrew'` | `'persian'` | Target language. Controls which digit set is used and how brackets are fixed. Hebrew keeps standard `0-9` digits. |
| `convertDigits` | `boolean` | `true` | Convert Latin digits (0-9) to locale-appropriate digits (Persian or Arabic-Indic). |
| `convertPunctuation` | `boolean` | `true` | Convert LTR punctuation (`, ; ?`) to RTL equivalents (`، ؛ ؟`). |
| `fixEllipsis` | `boolean` | `true` | Move trailing ellipsis (`...` or `…`) to the start of the text. |
| `fixBrackets` | `boolean` | `true` | Fix reversed parentheses in RTL text by inserting invisible LRM/RLM marks inside brackets. |
| `addBidiMarkers` | `boolean` | `false` | Wrap the result with Unicode bidi control characters (RLE/PDF). Useful for plain-text contexts. |

## 🧠 How It Works (Under the Hood)

* **Strict Enforcement:** As of v1.1.0, `fixRTL` is strictly precise. It runs a quick `hasRTL()` check first. If no RTL characters are found, it immediately returns the original string, saving processing time and preventing accidental modifications to English/LTR text.
* **Shorthand Support:** If you pass a string as the second argument (e.g., `fixRTL(text, 'arabic')`), it automatically maps it to `{ lang: 'arabic' }`.
* **Order of Operations:** The function applies transformations in a specific, optimized order: Digits → Punctuation → Brackets → Ellipsis → Bidi Markers.

## 📜 Version History
* **v1.1.0:** Made `fixRTL` stricter and more precise to prevent over-processing. Added the `fixBrackets` option.
* **v0.2.0:** Introduced `fixRTL()` as the all-in-one function for punctuation, ellipsis, and digit conversion with language selection.