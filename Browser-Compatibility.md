`rtl-text-tools` is built with maximum compatibility in mind. Whether you are building a modern React application or maintaining a legacy enterprise system, this library works out of the box without requiring any polyfills or transpilation tweaks.

## 🌐 Supported Browsers

The compiled output is strictly targeted at **ES5**, ensuring it runs natively in almost any JavaScript environment released in the last 15 years.

| Browser | Minimum Version | Notes |
|---------|-----------------|-------|
| **Chrome** | 4+ | Full support |
| **Firefox** | 3.5+ | Full support |
| **Safari** | 4+ | Full support |
| **Edge** | 12+ | Full support (Legacy Edge & Chromium) |
| **Internet Explorer** | **11+** | **Full support (ES5 compiled)** |
| **iOS Safari** | 3.2+ | Full support |
| **Android WebView** | 2.1+ | Full support |
| **Opera** | 10.5+ | Full support |

## ⚙️ How We Support Legacy Browsers (Under the Hood)

Many modern NPM packages accidentally break in older browsers by using ES6+ features. `rtl-text-tools` intentionally avoids these pitfalls. Here is how we guarantee IE11 and legacy browser compatibility:

### 1. Strict ES5 Output
The compiled code contains **no** `const`, `let`, arrow functions (`=>`), template literals (`` ` ``), or optional chaining (`?.`). It relies entirely on `var` and standard `function` declarations.

### 2. No `String.prototype.replaceAll()`
The `replaceAll()` method was introduced in ES2021 and will throw a fatal error in IE11 and older versions of Safari. Instead, `rtl-text-tools` uses standard `.replace()` with global regular expressions (e.g., `/\?/g`), which has been universally supported since the dawn of JavaScript.

### 3. No `u` (Unicode) Regex Flag
The ES6 `u` flag for regular expressions is not supported in IE11. To detect RTL characters, we use standard BMP (Basic Multilingual Plane) `\uXXXX` hex escapes. These work perfectly in all browsers without needing the `u` flag.

### 4. Structural Typing for DOM Elements
The `setDirAttribute()` function does not use `instanceof HTMLElement`. Instead, it uses TypeScript structural typing to check if the object simply has a `setAttribute` method. This prevents cross-frame DOM issues and allows the function to work safely in environments where the standard DOM classes aren't globally available.

## 📦 Zero Polyfills Required

Because the library only uses fundamental, universally supported JavaScript features (like `String.prototype.replace`, `String.prototype.slice`, `String.prototype.charAt`, and standard Regular Expressions), **you do not need to include `core-js`, `babel-polyfill`, or any other polyfill** to use this package in legacy environments.

## 🚀 Non-Browser Environments

Because the core text-processing functions are pure JavaScript and have **zero runtime dependencies**, they are completely environment-agnostic. 

| Environment | Support | Notes |
|-------------|---------|-------|
| **Node.js** | ✅ All versions | Works perfectly in Node 4+. Ideal for SSR (Next.js/Nuxt) or backend email generation. |
| **React Native / Expo** | ✅ Full support | Text processing works natively. Use `getRTLStyles()` objects directly in your `StyleSheet`. |
| **Web Workers** | ✅ Full support | Can be used off the main thread for heavy text processing without blocking the UI. |
| **Deno / Bun** | ✅ Full support | Fully compatible with modern alternative JS runtimes. |

*Note: The only function that requires a DOM-like environment is `setDirAttribute()`. If using Next.js or Nuxt, ensure you call it inside a `useEffect` or `onMounted` hook to avoid SSR hydration errors.*

## ⚠️ A Note on Font Rendering (Visual vs. Logical)

While the **JavaScript execution** of `rtl-text-tools` is 100% compatible with IE11 and older browsers, the **visual rendering** of complex scripts depends on the user's Operating System and browser text-shaping engine.

* **What the library does:** Fixes the *logical* order of characters, injects correct Unicode bidirectional markers, and ensures the browser's bidi algorithm processes the text correctly.
* **What the OS/Browser does:** Renders the actual glyphs (e.g., connecting Arabic letters, rendering N'Ko or Syriac characters). 

If you are supporting very old operating systems (like Windows XP or Android 2.1), users might see "tofu" (empty boxes) for less common RTL scripts like N'Ko or Mandaic simply because their OS lacks the fonts. For mainstream languages like Arabic, Persian, and Hebrew, rendering will be perfect across all supported browsers.

### 💡 Need Help with a Specific Environment?
If you are running into compatibility issues in a specific browser or framework, please check the **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** page or **[open an issue](https://github.com/homayounmmdy/rtl-text-tools/issues)** on GitHub with details about your environment!