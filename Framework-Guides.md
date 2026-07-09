`rtl-text-tools` is framework-agnostic at its core all text processing functions are pure JavaScript and work anywhere. However, each framework has its own idiomatic patterns for applying styles, transforming text, and managing DOM attributes.

This guide shows you the **best practices** for integrating `rtl-text-tools` into React, Vue.js, Angular, and Vanilla JavaScript projects.

## ⚛️ React

React is the most common framework for `rtl-text-tools`. The library provides built-in helpers (`getRTLStyles()`) that work perfectly with React's inline style system.

### 1. Basic Text Transformation
Use `fixRTL()` directly inside your JSX to clean up user-generated content:

```tsx
import { fixRTL } from 'rtl-text-tools';

function UserComment({ text }) {
  return <p>{fixRTL(text)}</p>;
}
```

### 2. Applying RTL Styles
Use `getRTLStyles()` to apply direction to any container:

```tsx
import { getRTLStyles } from 'rtl-text-tools';

function ArabicCard({ children }) {
  return (
    <div style={getRTLStyles()} className="card">
      {children}
    </div>
  );
}
```

### 3. Conditional Rendering Based on Language
Detect the text direction and conditionally apply classes or styles:

```tsx
import { hasRTL, fixRTL } from 'rtl-text-tools';

function MessageBubble({ text }) {
  const isRTL = hasRTL(text);
  
  return (
    <div 
      className={`bubble ${isRTL ? 'bubble-rtl' : 'bubble-ltr'}`}
      style={{ textAlign: isRTL ? 'right' : 'left' }}
    >
      {fixRTL(text)}
    </div>
  );
}
```

### 4. Next.js / SSR Considerations
All text functions are SSR-safe. However, `setDirAttribute()` requires the DOM, so wrap it in `useEffect`:

```tsx
'use client';
import { useEffect } from 'react';
import { setDirAttribute } from 'rtl-text-tools';

function LocaleProvider({ lang, children }) {
  useEffect(() => {
    if (lang === 'ar' || lang === 'fa' || lang === 'he') {
      setDirAttribute(document.documentElement, lang);
    }
  }, [lang]);
  
  return <>{children}</>;
}
```

## 💚 Vue.js

In Vue, you can leverage **custom directives**, **filters** (Vue 2), or **composables** (Vue 3) to integrate the library cleanly into your templates.

### Vue 3: Composable Approach
Create a reusable composable for RTL detection and styling:

```typescript
// composables/useRTL.ts
import { computed } from 'vue';
import { hasRTL, fixRTL, getRTLStyles } from 'rtl-text-tools';

export function useRTL(text: Ref<string>) {
  const isRTL = computed(() => hasRTL(text.value));
  const fixedText = computed(() => fixRTL(text.value));
  const rtlStyles = getRTLStyles();
  
  return { isRTL, fixedText, rtlStyles };
}
```

```vue
<!-- MyComponent.vue -->
<script setup>
import { ref } from 'vue';
import { useRTL } from './composables/useRTL';

const message = ref('مرحبا, رقم 123...');
const { isRTL, fixedText, rtlStyles } = useRTL(message);
</script>

<template>
  <div :style="rtlStyles" :class="{ 'text-right': isRTL }">
    {{ fixedText }}
  </div>
</template>
```

### Vue 2: Filter Approach
Register a global filter for easy template usage:

```javascript
// main.js
import { fixRTL } from 'rtl-text-tools';

Vue.filter('rtl', (value, lang = 'persian') => {
  return fixRTL(value, { lang });
});
```

```vue
<template>
  <p>{{ userComment | rtl('arabic') }}</p>
</template>
```

### Vue 3: Custom Directive
Create a directive to automatically set `dir` and `lang` on any element:

```javascript
// directives/rtl.js
import { setDirAttribute } from 'rtl-text-tools';

export const vRtl = {
  mounted(el, binding) {
    setDirAttribute(el, binding.value || 'ar');
  },
  updated(el, binding) {
    setDirAttribute(el, binding.value || 'ar');
  }
};
```

```vue
<template>
  <div v-rtl="'fa'">محتوای فارسی</div>
</template>
```

## 🔴 Angular

Angular developers can use **custom pipes** for text transformation and **property binding** for direction attributes.

### 1. Custom Pipe for Text Transformation
Create a pipe to use `fixRTL` directly in templates:

```typescript
// fix-rtl.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';
import { fixRTL, Language } from 'rtl-text-tools';

@Pipe({ name: 'fixRtl', standalone: true })
export class FixRtlPipe implements PipeTransform {
  transform(value: string, lang: Language = 'persian'): string {
    return fixRTL(value, { lang });
  }
}
```

```html
<!-- component.html -->
<p>{{ userComment | fixRtl:'arabic' }}</p>
```

### 2. Direction Binding
Use Angular's property binding to set direction based on content:

```typescript
// component.ts
import { Component } from '@angular/core';
import { hasRTL } from 'rtl-text-tools';

@Component({
  selector: 'app-message',
  template: `
    <div [dir]="isRTL ? 'rtl' : 'ltr'" 
         [lang]="isRTL ? 'ar' : 'en'"
         [class.text-right]="isRTL">
      {{ message }}
    </div>
  `
})
export class MessageComponent {
  message = 'مرحبا بالعالم';
  isRTL = hasRTL(this.message);
}
```

### 3. Service for Global Locale Management
Create a service to manage the app's direction globally:

```typescript
// locale.service.ts
import { Injectable } from '@angular/core';
import { setDirAttribute } from 'rtl-text-tools';

@Injectable({ providedIn: 'root' })
export class LocaleService {
  setLocale(lang: string) {
    if (['ar', 'fa', 'he', 'ur'].includes(lang)) {
      setDirAttribute(document.documentElement, lang);
    } else {
      document.documentElement.setAttribute('dir', 'ltr');
      document.documentElement.setAttribute('lang', lang);
    }
  }
}
```

## 🟨 Vanilla JavaScript

For traditional web projects without a framework, `rtl-text-tools` provides direct DOM helpers and style utilities.

### 1. Setting Direction on Page Load
Apply RTL direction to the entire document or specific containers:

```javascript
import { setDirAttribute, getRTLStyles } from 'rtl-text-tools';

// Set direction on the entire document
setDirAttribute(document.documentElement, 'ar');

// Or apply to specific containers
const containers = document.querySelectorAll('.rtl-content');
containers.forEach(el => {
  Object.assign(el.style, getRTLStyles());
});
```

### 2. Processing Dynamic Content
Handle user-generated content as it's added to the page:

```javascript
import { fixRTL, hasRTL } from 'rtl-text-tools';

function renderComment(text) {
  const commentEl = document.createElement('div');
  commentEl.className = 'comment';
  
  // Apply RTL styles if needed
  if (hasRTL(text)) {
    Object.assign(commentEl.style, getRTLStyles());
  }
  
  // Fix and insert the text
  commentEl.textContent = fixRTL(text);
  document.getElementById('comments').appendChild(commentEl);
}
```

### 3. Handling Form Inputs in Real-Time
Fix text as users type in input fields:

```javascript
import { fixRTL } from 'rtl-text-tools';

const input = document.getElementById('arabic-input');

input.addEventListener('blur', function() {
  // Apply fixes when the user finishes typing
  this.value = fixRTL(this.value, { lang: 'arabic' });
});
```

### 4. Language Switcher
Build a simple language switcher for multi-language sites:

```javascript
import { setDirAttribute } from 'rtl-text-tools';

const RTL_LANGUAGES = ['ar', 'fa', 'he', 'ur', 'ku', 'ps'];

function switchLanguage(lang) {
  if (RTL_LANGUAGES.includes(lang)) {
    setDirAttribute(document.documentElement, lang);
  } else {
    document.documentElement.setAttribute('dir', 'ltr');
    document.documentElement.setAttribute('lang', lang);
  }
  
  // Save preference
  localStorage.setItem('lang', lang);
}

// Initialize on page load
document.addEventListener('DOMContentLoaded', () => {
  const savedLang = localStorage.getItem('lang') || 'en';
  switchLanguage(savedLang);
});
```

## 📊 Quick Comparison

| Framework | Text Transformation | Direction Handling | Best For |
|-----------|---------------------|-------------------|----------|
| **React** | `{fixRTL(text)}` in JSX | `style={getRTLStyles()}` | Component-based UIs |
| **Vue.js** | Composables / Filters | Custom `v-rtl` directive | Template-heavy apps |
| **Angular** | Custom Pipes | `[dir]` property binding | Enterprise applications |
| **Vanilla JS** | Direct function calls | `setDirAttribute()` | Simple websites, legacy projects |

## 💡 General Tips for All Frameworks

1. **Process text at the boundary**: Apply `fixRTL()` as close to the data source as possible (API response, database read) to avoid re-processing on every render.
2. **Cache results**: If you're calling `fixRTL()` on the same text multiple times, cache the result to improve performance.
3. **Use `hasRTL()` for conditional logic**: Don't apply RTL styles blindly check if the content actually needs it first.
4. **Combine with CSS**: Use `getRTLStyles()` alongside your existing CSS classes for a hybrid approach.

### 💡 Missing Your Framework?
If you're using a framework not listed here (Svelte, Solid, Qwik, etc.), the core text functions will still work perfectly! Feel free to **[open an issue](https://github.com/homayounmmdy/rtl-text-tools/issues)** with your integration example, and we'll add it to this guide.