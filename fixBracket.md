![Introduced in v1.1.0](https://img.shields.io/badge/Introduced_in-v1.1.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Fixes reversed or visually flipped parentheses in RTL text. Due to the Unicode Bidirectional Algorithm, brackets often appear in the wrong order or look "reversed" when mixed with RTL text. 

This function solves the issue by inserting an invisible **LRM (Left-to-Right Mark, `\u200E`)** inside the brackets. This forces the browser to treat the brackets as LTR characters, ensuring they render correctly and wrap the content properly. While originally designed with Hebrew in mind, this technique works universally for **all RTL languages** (Arabic, Persian, Urdu, etc.).

## 📝 Syntax

```typescript
fixBrackets(text: string): string
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text containing brackets to fix. |

### Returns
* `string` : The text with invisible LRM marks injected inside the parentheses. Returns the original string unchanged if it is empty or `null`.

## 💡 Examples

### Basic Usage
```typescript
import { fixBrackets } from 'rtl-text-tools';

fixBrackets("Hello (world)"); 
// Output: "Hello (\u200Eworld\u200E)" 
// (Invisible LRM marks added inside the brackets)

fixBrackets("مرحبا (بالعالم)");
// Output: "مرحبا (\u200Eبالعالم\u200E)"
```

### Visual Result
In the browser, the output will look exactly the same to the user, but the brackets will now render in the correct direction without appearing flipped or detached from the text they are wrapping.

## ⚙️ Technical Details & Compatibility

* **How It Works:** It replaces every opening parenthesis `(` with `(\u200E` and every closing parenthesis `)` with `\u200E)`. The `\u200E` character is the Unicode Left-to-Right Mark (LRM). It is completely invisible but changes the directional context for the browser's rendering engine.
* **Universal Support:** Although the internal comments mention Hebrew, inserting an LRM inside brackets is a standard and highly effective technique for fixing bracket rendering in **all** RTL contexts, including Arabic and Persian.
* **IE11 Compatibility:** The function uses standard `String.prototype.replace()` with global regular expressions (`/\(/g` and `/\)/g`). It avoids modern string methods to ensure full compatibility with legacy browsers like IE11.
* **Safe Execution:** If the input is falsy (e.g., `null`, `undefined`, or `""`), it immediately returns the input without throwing an error.

## 📜 Version History
* **v1.1.0:** Added `fixBracket` to fix and convert brackets for general RTL contexts. Added as a default toggleable option (`fixBrackets`) inside the main `fixRTL()` function.