![Introduced in v1.0.0](https://img.shields.io/badge/Introduced_in-v1.0.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Sets the `dir="rtl"` and `lang` attributes on a DOM element. This is the most reliable and semantic approach for HTML documents because it activates the browser's built-in bidirectional algorithm and is properly respected by screen readers and search engines.

## 📝 Syntax

```typescript
setDirAttribute(element: HTMLElement, lang: string): void
```

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `element` | `HTMLElement` | The DOM element to configure. *(Note: It only requires the element to have a `setAttribute` method, so it also works with `SVGElement` or custom objects).* |
| `lang` | `string` | A BCP 47 language tag, such as `"ar"` (Arabic), `"fa"` (Persian), `"he"` (Hebrew), or `"ur"` (Urdu). |

### Returns
* `void` : This function modifies the element in place and does not return a value.

## 💡 Examples

### Basic Usage
```typescript
import { setDirAttribute } from 'rtl-text-tools';

const contentDiv = document.getElementById("content");
setDirAttribute(contentDiv, "ar");

// Resulting HTML:
// <div id="content" dir="rtl" lang="ar">
```

### Dynamic Language Switching
Use it to dynamically update the direction and language of your app when a user changes their locale:
```typescript
import { setDirAttribute } from 'rtl-text-tools';

function changeLanguage(newLang: string) {
  const rootElement = document.documentElement; // <html> tag
  
  if (newLang === 'ar' || newLang === 'fa' || newLang === 'he') {
    setDirAttribute(rootElement, newLang);
  } else {
    // Fallback for LTR languages
    rootElement.setAttribute("dir", "ltr");
    rootElement.setAttribute("lang", newLang);
  }
}
```

## ⚙️ Technical Details & Compatibility

* **Accessibility (a11y):** Setting the `lang` attribute is crucial for screen readers. It tells assistive technology which language pronunciation rules to use, ensuring the content is read aloud correctly.
* **Structural Typing (No DOM Lib Required):** Although the parameter is typed as `HTMLElement` for convenience, the function only relies on the `setAttribute` method. This means you **do not** need the `DOM` lib enabled in your `tsconfig.json` to use this function, and it will work perfectly with `SVGElement` or any structurally compatible custom objects.
* **Legacy Compatibility:** The `setAttribute` method is universally supported across all browsers, including Internet Explorer 6+.
* **Safe Execution:** If the `lang` parameter is falsy (e.g., `null`, `undefined`, or `""`), the function will still set `dir="rtl"` but will safely skip setting the `lang` attribute without throwing an error.

## 📜 Version History
* **v1.0.0:** Added `setDirAttribute` as a DOM helper for setting `dir` and `lang` attributes, utilizing structural typing so no DOM lib is required in your TypeScript configuration.