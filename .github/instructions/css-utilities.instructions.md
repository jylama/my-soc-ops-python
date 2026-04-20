---
description: CSS utility classes and styling practices for this Python/Jinja2 project.
---

# CSS Styling Practices

## Overview
This project uses custom CSS utility classes (similar to Tailwind) defined in `app/static/css/app.css`, themed around a cozy cat café aesthetic. All colors use CSS variables from `:root`.

## Available Utilities

### Layout
```css
.flex, .flex-col, .flex-1
.grid, .grid-cols-5
.items-center, .justify-center, .justify-between
```

### Spacing
```css
/* Padding */
.p-1, .p-2, .p-3, .p-4, .p-6
.px-3, .px-4, .px-6, .px-8
.py-1\.5, .py-2, .py-3, .py-4
/* Margin */
.mb-1, .mb-2, .mb-3, .mb-4, .mb-6, .mb-8, .mt-2, .mx-auto
/* Gap */
.gap-1, .gap-1\.5, .space-y-2, .space-y-3
```

### Sizing
```css
.h-full, .w-full, .w-16, .min-h-full
.max-w-xs, .max-w-sm, .max-w-md
.aspect-square
.min-h-[60px]
.overflow-hidden
```

### Colors (all use CSS variables — never hardcode hex)
```css
/* Backgrounds */
.bg-cafe-latte, .bg-cafe-cream, .bg-cafe-espresso, .bg-cafe-dark-roast
.bg-cafe-rose, .bg-cafe-sage, .bg-cafe-caramel
.bg-overlay (semi-transparent espresso)
/* Text */
.text-cafe-espresso, .text-cafe-mocha, .text-cafe-caramel
.text-cafe-cinnamon, .text-cafe-warm-gray, .text-cafe-rose, .text-cafe-sage
.text-white, .text-cream
/* Borders */
.border-cafe-caramel, .border-cafe-light, .border-cafe-rose
.border-cafe-sage, .border-cafe-espresso
```

### Typography
```css
.font-display  /* Playfair Display serif — for headings */
.text-xs, .text-sm, .text-base, .text-lg, .text-xl, .text-2xl, .text-3xl, .text-4xl, .text-5xl
.font-semibold, .font-bold, .font-black
.text-center, .text-left
.leading-tight, .leading-snug
.tracking-wide
```

### Borders & Shadows
```css
.border, .border-2, .border-b
.rounded, .rounded-lg, .rounded-xl, .rounded-2xl, .rounded-full
.shadow-sm, .shadow-md, .shadow-lg, .shadow-xl, .shadow-warm
```

### Positioning
```css
.fixed, .absolute, .relative
.inset-0
.top-0\.5, .right-0\.5
.z-50
```

### Interactivity
```css
.select-none
.wrap-break-word
.hyphens-auto
```

### Transitions
```css
.transition-all, .transition-colors, .transition-transform
```

### Animations
```css
.animate-steam, .animate-steam-delayed, .animate-steam-slow  /* rising steam */
.animate-purr       /* celebration pulse */
.animate-float      /* gentle bobbing */
.animate-wiggle     /* playful rotation */
/* Bingo grid has automatic staggered fadeSlideIn via nth-child delays */
```

### Component Classes
```css
.btn-cafe           /* Primary espresso pill button */
.btn-back           /* Subtle back navigation button */
.chalkboard         /* Dark card with inset shadow (how-to-play) */
.bingo-square       /* Base bingo tile */
.bingo-square--marked, --winning, --free, --unmarked  /* Square states */
.paw-mark           /* 🐾 indicator on marked squares */
.bingo-bar          /* Sage gradient bingo indicator */
.cafe-header        /* Cream header with espresso text */
.steam-container    /* Container for steam animation emojis */
.emoji-float        /* Staggered floating emoji */
.bingo-grid         /* Grid wrapper with staggered entrance animation */
```

## Best Practices

1. **Use CSS variables**: Always reference `var(--cafe-*)` — never hardcode colors
2. **Compose utilities**: Combine utility classes for layout, use component classes for themed elements
3. **Add new utilities to app.css**: Follow existing naming patterns
4. **Warm tones only**: No cold grays or blues — use `--cafe-warm-gray` or `--cafe-light-gray`
5. **Shadows**: Use warm-tinted `rgba(62, 39, 35, ...)` — never pure black
```html
<div class="flex flex-col items-center justify-center min-h-full bg-gray-50">
    <button class="px-6 py-3 bg-accent text-white rounded-lg font-semibold">
        Start Game
    </button>
</div>
```