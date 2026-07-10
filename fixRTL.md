![Introduced in v0.2.0](https://img.shields.io/badge/Introduced_in-v0.2.0-blue) ![Major Update v1.2.0](https://img.shields.io/badge/Major_Update-v1.2.0-brightgreen)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

The main entry point of `rtl-text-tools`. It applies a comprehensive suite of RTL text transformations in a single call, ensuring your text is properly formatted for Right-to-Left languages like Persian, Arabic, Hebrew, and now **Urdu**. 

By default, it converts digits, fixes punctuation, repositions ellipses, and corrects bracket rendering. In **v1.2.0**, it was massively expanded to include deep, language-specific typographic normalizations (like fixing Arabic Alef variants, Persian Yeh/Kaf, Hebrew final forms, and Urdu Teh Marbuta). It automatically leaves purely LTR (Left-to-Right) text completely unchanged.

## 📝 Syntax

```typescript
fixRTL(text: string, options?: FixRTLOptions | Language): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to process and fix. |
| `options` | `FixRTLOptions` \| `Language` | *(Optional)* An object to configure specific transformations, or a shorthand string (`'persian'`, `'arabic'`, `'hebrew'`, `'urdu'`) to set the target language. |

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

// Urdu (Uses Persian digits and Arabic punctuation)
fixRTL("اردو, متن 123...", { lang: "urdu" });
// Output: "...اردو، متن ۱۲۳"

// Hebrew (Keeps standard Latin digits 0-9, skips punctuation conversion)
fixRTL("שלום 123", { lang: "hebrew" });
// Output: "שלום 123"
```

### Deep Language-Specific Normalization
In v1.2.0, you can enable advanced typographic fixes specific to your language. *(Your IDE will auto-suggest these options based on the `lang` you choose!)*

```typescript
// Arabic: Expand honorifics and use Quranic brackets
fixRTL("محمد ﷺ (صلى الله عليه وسلم)", { 
  lang: "arabic", 
  expandHonorifics: true, 
  toQuranicBrackets: true 
});
// Output: "محمد صلى الله عليه وسلم ﴿صلى الله عليه وسلم﴾"

// Persian: Fix decimal dots and remove diacritics for search indexing
fixRTL("قیمت: 12.50", { 
  lang: "persian", 
  fixPersianDecimal: true, 
  removeDiacritics: true 
});
// Output: "قیمت: ۱۲٫۵۰"
```

### Plain-Text / Email Contexts
Inject invisible Unicode bidi markers for environments where CSS `direction` cannot be applied:
```typescript
fixRTL("مرحبا", { addBidiMarkers: true });
// Output: "\u200F\u202Bمرحبا\u202C" 
// (Wrapped with RLM + RLE ... PDF for plain-text bidi rendering)
```

## ⚙️ Configuration Options (`FixRTLOptions`)

Thanks to TypeScript discriminated unions, your IDE will automatically suggest and validate options based on the `lang` you select! 

### Base Options (All Languages)
These options apply regardless of the selected language. **All core fixes are enabled by default** (except `addBidiMarkers`).

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `lang` | `'persian'` \| `'arabic'` \| `'hebrew'` \| `'urdu'` | `'persian'` | Target language. Controls digit sets and language-specific rules. |
| `convertDigits` | `boolean` | `true` | Convert Latin digits (0-9) to locale-appropriate digits. |
| `convertPunctuation` | `boolean` | `true` | Convert LTR punctuation (`, ; ?`) to RTL equivalents (`، ؛ ؟`). *(Automatically skipped for Hebrew to preserve Western punctuation).* |
| `fixEllipsis` | `boolean` | `true` | Move trailing ellipsis (`...` or `…`) to the start of the text. |
| `fixBrackets` | `boolean` | `true` | Fix reversed parentheses in RTL text by inserting invisible LRM/RLM marks. |
| `addBidiMarkers` | `boolean` | `false` | Wrap the result with Unicode bidi control characters (RLE/PDF). |

### 🇸🇦 Arabic Options (`lang: 'arabic'`)
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `normalizeArabicAlef` | `boolean` | `false` | Normalize all Alef variants (آ, أ, إ, ٱ) to plain Alef (ا). Great for search indexing. |
| `normalizeArabicYeh` | `boolean` | `false` | Normalize Alef Maqsura (ى) to standard Yeh (ي). |
| `expandHonorifics` | `boolean` | `false` | Expand Unicode ligatures (ﷺ, ﷽) into full searchable text. |
| `toQuranicBrackets`| `boolean` | `false` | Convert standard `()` to ornate Quranic brackets `﴿ ﴾`. |

### 🇮🇷 Persian Options (`lang: 'persian'`)
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `normalizePersianChars`| `boolean` | `true` | Fix Arabic Yeh/Kaf (ي/ك) to Persian Yeh/Kaf (ی/ک). **Highly recommended.** |
| `normalizeTehMarbuta`| `boolean` | `true` | Convert Arabic Teh Marbuta (ة) to Persian Heh (ه). **Highly recommended.** |
| `fixPersianDecimal` | `boolean` | `false` | Convert Latin decimal dots (`.`) to Persian Momayyez (`٫`). Smart: ignores IPs/versions. |
| `removeDiacritics` | `boolean` | `false` | Strip Arabic vowel marks (Fatha, Kasra, etc.). *Warning: Do not use for Quranic texts.* |

### 🇵🇰 Urdu Options (`lang: 'urdu'`)
*Note: Urdu automatically uses Persian digits (۰-۹) and Arabic punctuation (، ؛ ؟) when base options are enabled.*
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `normalizeTehMarbuta`| `boolean` | `true` | Convert Arabic Teh Marbuta (ة) to Urdu Heh Goal (ہ). **Highly recommended for Nastaliq fonts.** |
| `expandHonorifics` | `boolean` | `false` | Expand Unicode ligatures (ﷺ, ﷽) into full searchable text. |
| `removeDiacritics` | `boolean` | `false` | Strip diacritics including the unique Urdu Ghunna mark (٘). |

### 🇮🇱 Hebrew Options (`lang: 'hebrew'`)
*Note: Hebrew Final Forms (Sofit letters like ם, ן, ך) are **ALWAYS** fixed automatically for Hebrew because it is 100% safe and deterministic.*
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `normalizeHebrewTypography`| `boolean` | `false` | Normalize Maqaf hyphens (־) and Geresh/Gershayim quotes (׳, ״). |

## 🧠 How It Works (Under the Hood)

* **Strict Enforcement:** As of v1.1.0, `fixRTL` is strictly precise. It runs a quick `hasRTL()` check first. If no RTL characters are found, it immediately returns the original string, saving processing time.
* **Smart Language Routing:** The function executes specific normalization blocks based on the `lang` property. For example, if `lang: 'hebrew'`, it completely skips `convertPunctuation` to avoid ruining English contractions or code snippets mixed in the text.
* **TypeScript Intellisense:** The `FixRTLOptions` type is a discriminated union. If you type `lang: 'arabic'`, your IDE will hide Persian/Hebrew options and only show Arabic-specific options, preventing configuration errors.
* **Order of Operations:** The function applies transformations in a specific, optimized order: Language-Specific Normalizations → Digits → Punctuation → Brackets → Ellipsis → Bidi Markers.

## 📜 Version History
* **v1.2.0:** Massive overhaul! Added **Urdu** language support. Introduced deep, language-specific normalization options (Alef/Yeh/Honorifics for Arabic, Persian chars/decimals/Teh Marbuta for Persian, Maqaf/Quotes for Hebrew). Implemented strict TypeScript discriminated unions for `FixRTLOptions` to provide perfect IDE intellisense. Hebrew Final Forms (Sofit) are now always fixed automatically. Punctuation conversion is now smartly skipped for Hebrew.
* **v1.1.0:** Made `fixRTL` stricter and more precise to prevent over-processing. Added the `fixBrackets` option.
* **v0.2.0:** Introduced `fixRTL()` as the all-in-one function for punctuation, ellipsis, and digit conversion with language selection.