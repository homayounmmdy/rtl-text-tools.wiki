![Introduced in v1.0.0](https://img.shields.io/badge/Introduced_in-v1.0.0-blue)

> ⚠️ **Version Recommendation:** 
> Always install and use the **latest version** of `rtl-text-tools` (`npm install rtl-text-tools@latest`). While this specific feature was introduced in an earlier version, the latest release includes crucial bug fixes, better edge-case handling, and improved legacy browser compatibility. Avoid pinning your project to an old version just to use this function.

Returns a ready-to-use CSS style object to trigger proper RTL (Right-to-Left) rendering on any container element. This is a pure utility function that returns `{ direction: 'rtl', unicodeBidi: 'embed' }`, making it incredibly easy to apply RTL layout in React inline styles or Vanilla JavaScript without manually typing out the CSS properties.

## 📝 Syntax

```typescript
getRTLStyles(): { direction: string; unicodeBidi: string }
```

### Parameters
*None.*

### Returns
* `object` — An object containing the CSS properties required for RTL layout:
  ```typescript
  {
    direction: 'rtl',
    unicodeBidi: 'embed'
  }
  ```

## 💡 Examples

### React Inline Styles
The most common use case is applying it directly to a React component's `style` prop:
```tsx
import { getRTLStyles } from 'rtl-text-tools';

function ArabicText({ children }) {
  return (
    <div style={getRTLStyles()}>
      {children}
    </div>
  );
}
```

### Vanilla JavaScript
You can easily apply these styles to any DOM element using `Object.assign` or by setting properties individually:
```javascript
import { getRTLStyles } from 'rtl-text-tools';

const element = document.getElementById('my-rtl-container');

// Using Object.assign
Object.assign(element.style, getRTLStyles());

// Or setting manually
const styles = getRTLStyles();
element.style.direction = styles.direction;
element.style.unicodeBidi = styles.unicodeBidi;
```

## ⚙️ Technical Details & Compatibility

* **Pure Function:** This function has no side effects and takes no arguments. It simply returns a static object, making it extremely fast and predictable.
* **Legacy Compatibility:** The CSS properties `direction` and `unicode-bidi` have been supported in Internet Explorer since IE6. This means the returned styles will work flawlessly across all browsers, from legacy IE to modern Chrome, Firefox, and Safari.
* **Why `unicodeBidi: 'embed'`?** The `embed` value creates a new embedding level, ensuring that the content inside the container is treated as strictly RTL, which prevents punctuation and mixed-direction text from visually breaking.

## 📜 Version History
* **v1.0.0:** Added `getRTLStyles` (and `getLTRStyles`) to provide ready-to-use CSS style objects for React and vanilla JS.