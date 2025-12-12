# Styling System Blueprint v2.0

## Overview

This document contains the complete Tailwind CSS 4 styling system, including the @theme configuration, base styles, utility classes, animations, and admin panel styles.

**Framework**: Tailwind CSS 4 with @tailwindcss/vite plugin
**Approach**: CSS custom properties (variables) + Tailwind utilities
**Theme**: Dynamic via database-stored theme_settings

---

## CSS File Structure

```css
@import "tailwindcss";

@theme {
  /* Color definitions */
  /* Typography definitions */
}

@layer base {
  /* Root variables */
  /* Dark mode toggle */
  /* Typography base */
  /* Form elements */
  /* Focus states */
}

@layer utilities {
  /* Animation classes */
  /* Hover effects */
  /* Container utilities */
  /* Safe area utilities */
}

@layer components {
  /* Button variants */
  /* Card styles */
  /* Input styles */
  /* Admin panel classes */
  /* Prose (blog content) */
}

@media print {
  /* Print styles */
}
```

---

## @theme Configuration

```css
@import "tailwindcss";

@theme {
  /* Primary palette */
  --color-primary: #4A4239;
  --color-primary-light: #5C524A;
  --color-primary-dark: #3A342C;

  /* Secondary palette (warm accent) */
  --color-secondary: #D4C4A8;
  --color-secondary-light: #E8DCC8;
  --color-secondary-dark: #C4B090;

  /* Accent color (CTAs, links) */
  --color-accent: #2D9596;
  --color-accent-light: #40A8A9;
  --color-accent-dark: #238485;

  /* Text colors */
  --color-text-primary: #2A2520;
  --color-text-secondary: #5C524A;
  --color-text-tertiary: #8A7F74;
  --color-text-light: #9A8E82;

  /* Light mode backgrounds */
  --color-bg: #FAF7F2;
  --color-surface: #FFFFFF;
  --color-surface-secondary: #F5F0E8;

  /* Borders */
  --color-border: rgba(61, 53, 47, 0.15);
  --color-border-strong: rgba(61, 53, 47, 0.25);

  /* Typography */
  --font-display: 'Cormorant Garamond', Georgia, serif;
  --font-sans: 'Source Sans 3', system-ui, sans-serif;
  --font-handwritten: 'Caveat', cursive;
  --font-serif: 'Libre Baskerville', Georgia, serif;

  /* Shadows */
  --shadow-soft: 0 4px 16px -4px rgba(74, 66, 57, 0.08);
  --shadow-medium: 0 8px 24px -6px rgba(74, 66, 57, 0.12);
  --shadow-elevated: 0 16px 40px -12px rgba(74, 66, 57, 0.15);

  /* Transitions */
  --transition-fast: 200ms ease;
  --transition-normal: 300ms ease;
  --transition-slow: 500ms ease;

  /* Border radius */
  --radius-sm: 0.375rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-xl: 1rem;
  --radius-2xl: 1.5rem;
}
```

---

## Base Layer Styles

### Root Variables & Dark Mode

```css
@layer base {
  :root {
    /* Light mode - default values */
    --color-bg: #FAF7F2;
    --color-surface: #FFFFFF;
    --color-surface-secondary: #F5F0E8;
    --color-text-primary: #2A2520;
    --color-text-secondary: #5C524A;
    --color-text-tertiary: #8A7F74;
    --color-text-light: #9A8E82;
    --color-border: rgba(61, 53, 47, 0.15);
    --color-border-strong: rgba(61, 53, 47, 0.25);
  }

  .dark {
    /* Dark mode overrides */
    --color-bg: #1F1C19;
    --color-surface: #2A2622;
    --color-surface-secondary: #353129;
    --color-text-primary: #F2EDE8;
    --color-text-secondary: #C4B9AC;
    --color-text-tertiary: #8A7F74;
    --color-text-light: #6B6259;
    --color-border: rgba(196, 176, 144, 0.15);
    --color-border-strong: rgba(196, 176, 144, 0.25);

    /* Adjust shadows for dark mode */
    --shadow-soft: 0 4px 16px -4px rgba(0, 0, 0, 0.3);
    --shadow-medium: 0 8px 24px -6px rgba(0, 0, 0, 0.4);
    --shadow-elevated: 0 16px 40px -12px rgba(0, 0, 0, 0.5);
  }

  /* Apply background color to body */
  body {
    background-color: var(--color-bg);
    color: var(--color-text-primary);
    font-family: var(--font-sans);
    line-height: 1.7;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  /* Selection colors */
  ::selection {
    background-color: var(--color-accent);
    color: white;
  }
}
```

### Typography Base

```css
@layer base {
  /* Headings */
  h1, h2, h3, h4, h5, h6 {
    font-family: var(--font-display);
    font-weight: 600;
    line-height: 1.2;
    color: var(--color-text-primary);
  }

  h1 {
    font-size: clamp(2.25rem, 4vw + 1rem, 3.5rem);
    letter-spacing: -0.02em;
  }

  h2 {
    font-size: clamp(1.75rem, 3vw + 0.5rem, 2.5rem);
    letter-spacing: -0.01em;
  }

  h3 {
    font-size: clamp(1.375rem, 2vw + 0.5rem, 1.75rem);
  }

  h4 {
    font-size: 1.25rem;
  }

  /* Paragraphs */
  p {
    color: var(--color-text-secondary);
    line-height: 1.7;
  }

  /* Links */
  a {
    color: var(--color-accent);
    text-decoration: none;
    transition: color var(--transition-fast);
  }

  a:hover {
    color: var(--color-accent-dark);
  }

  /* Font classes */
  .font-display {
    font-family: var(--font-display);
  }

  .font-sans {
    font-family: var(--font-sans);
  }

  .font-handwritten {
    font-family: var(--font-handwritten);
  }

  .font-serif {
    font-family: var(--font-serif);
  }
}
```

### Focus States

```css
@layer base {
  /* Focus visible for accessibility */
  :focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 3px;
    border-radius: var(--radius-sm);
  }

  /* Remove default focus outline for mouse users */
  :focus:not(:focus-visible) {
    outline: none;
  }

  /* Form elements focus */
  input:focus,
  textarea:focus,
  select:focus {
    outline: none;
    border-color: var(--color-accent);
    box-shadow: 0 0 0 3px rgba(45, 149, 150, 0.15);
  }

  /* Button focus */
  button:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 2px;
  }
}
```

---

## Animation Keyframes

```css
@layer utilities {
  /* Fade In */
  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  /* Slide Up */
  @keyframes slideUp {
    from {
      opacity: 0;
      transform: translateY(24px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  /* Slide Down */
  @keyframes slideDown {
    from {
      opacity: 0;
      transform: translateY(-12px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  /* Slide Left (from right) */
  @keyframes slideLeft {
    from {
      opacity: 0;
      transform: translateX(24px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }

  /* Slide Right (from left) */
  @keyframes slideRight {
    from {
      opacity: 0;
      transform: translateX(-24px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }

  /* Scale In */
  @keyframes scaleIn {
    from {
      opacity: 0;
      transform: scale(0.96);
    }
    to {
      opacity: 1;
      transform: scale(1);
    }
  }

  /* Blur In (premium effect) */
  @keyframes blurIn {
    from {
      opacity: 0;
      filter: blur(8px);
      transform: translateY(12px);
    }
    to {
      opacity: 1;
      filter: blur(0);
      transform: translateY(0);
    }
  }

  /* Pulse (for loading states) */
  @keyframes pulse {
    0%, 100% {
      opacity: 1;
    }
    50% {
      opacity: 0.5;
    }
  }

  /* Spin (for spinners) */
  @keyframes spin {
    from {
      transform: rotate(0deg);
    }
    to {
      transform: rotate(360deg);
    }
  }

  /* Bounce (for attention) */
  @keyframes bounce {
    0%, 100% {
      transform: translateY(0);
    }
    50% {
      transform: translateY(-8px);
    }
  }

  /* Animation classes */
  .animate-fade-in {
    animation: fadeIn 0.6s ease forwards;
  }

  .animate-slide-up {
    animation: slideUp 0.6s ease forwards;
  }

  .animate-slide-down {
    animation: slideDown 0.4s ease forwards;
  }

  .animate-slide-left {
    animation: slideLeft 0.4s ease forwards;
  }

  .animate-slide-right {
    animation: slideRight 0.4s ease forwards;
  }

  .animate-scale-in {
    animation: scaleIn 0.3s ease forwards;
  }

  .animate-blur-in {
    animation: blurIn 0.6s ease forwards;
  }

  .animate-pulse {
    animation: pulse 2s ease-in-out infinite;
  }

  .animate-spin {
    animation: spin 1s linear infinite;
  }

  .animate-bounce {
    animation: bounce 1s ease infinite;
  }

  /* Fill mode for persistent animations */
  .animate-fill-forwards {
    animation-fill-mode: forwards;
  }

  /* Delay classes */
  .animate-delay-1 { animation-delay: 0.1s; }
  .animate-delay-2 { animation-delay: 0.2s; }
  .animate-delay-3 { animation-delay: 0.3s; }
  .animate-delay-4 { animation-delay: 0.4s; }
  .animate-delay-5 { animation-delay: 0.5s; }
  .animate-delay-6 { animation-delay: 0.6s; }
}
```

### Hero Animations (Run Once)

```css
@layer utilities {
  /* Hero-specific animations that run once on page load */
  .hero-animate {
    opacity: 0;
    animation: slideUp 0.8s cubic-bezier(0.25, 0.1, 0.25, 1) forwards;
  }

  /* Stagger hero elements */
  .hero-animate:nth-child(1) { animation-delay: 0s; }
  .hero-animate:nth-child(2) { animation-delay: 0.1s; }
  .hero-animate:nth-child(3) { animation-delay: 0.2s; }
  .hero-animate:nth-child(4) { animation-delay: 0.3s; }
}
```

---

## Hover Effects

```css
@layer utilities {
  /* Lift effect on hover */
  .hover-lift {
    transition: transform var(--transition-normal), box-shadow var(--transition-normal);
  }

  .hover-lift:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-medium);
  }

  /* Card hover effect */
  .hover-card {
    transition: transform var(--transition-normal), box-shadow var(--transition-normal), border-color var(--transition-normal);
  }

  .hover-card:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow-medium);
    border-color: var(--color-border-strong);
  }

  /* Scale on hover */
  .hover-scale {
    transition: transform var(--transition-fast);
  }

  .hover-scale:hover {
    transform: scale(1.02);
  }

  /* Glow effect */
  .hover-glow {
    transition: box-shadow var(--transition-normal);
  }

  .hover-glow:hover {
    box-shadow: 0 0 20px rgba(45, 149, 150, 0.3);
  }

  /* Underline animation */
  .hover-underline {
    position: relative;
  }

  .hover-underline::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 0;
    width: 0;
    height: 2px;
    background-color: var(--color-accent);
    transition: width var(--transition-normal);
  }

  .hover-underline:hover::after {
    width: 100%;
  }
}
```

---

## Container Utilities

```css
@layer utilities {
  /* Container widths */
  .container-narrow {
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
    padding-left: 1rem;
    padding-right: 1rem;
  }

  .container-custom {
    max-width: 900px;
    margin-left: auto;
    margin-right: auto;
    padding-left: 1rem;
    padding-right: 1rem;
  }

  .container-wide {
    max-width: 1200px;
    margin-left: auto;
    margin-right: auto;
    padding-left: 1rem;
    padding-right: 1rem;
  }

  @media (min-width: 640px) {
    .container-narrow,
    .container-custom,
    .container-wide {
      padding-left: 1.5rem;
      padding-right: 1.5rem;
    }
  }

  @media (min-width: 1024px) {
    .container-narrow,
    .container-custom,
    .container-wide {
      padding-left: 2rem;
      padding-right: 2rem;
    }
  }

  /* Section spacing */
  .section-padding {
    padding-top: 4rem;
    padding-bottom: 4rem;
  }

  @media (min-width: 768px) {
    .section-padding {
      padding-top: 6rem;
      padding-bottom: 6rem;
    }
  }
}
```

---

## Safe Area Utilities (Mobile)

```css
@layer utilities {
  /* Safe area insets for notched devices */
  .safe-top {
    padding-top: env(safe-area-inset-top, 0);
  }

  .safe-bottom {
    padding-bottom: env(safe-area-inset-bottom, 0);
  }

  .safe-left {
    padding-left: env(safe-area-inset-left, 0);
  }

  .safe-right {
    padding-right: env(safe-area-inset-right, 0);
  }

  .safe-all {
    padding-top: env(safe-area-inset-top, 0);
    padding-bottom: env(safe-area-inset-bottom, 0);
    padding-left: env(safe-area-inset-left, 0);
    padding-right: env(safe-area-inset-right, 0);
  }

  /* Touch target minimum size */
  .touch-target {
    min-height: 44px;
    min-width: 44px;
  }

  /* Touch manipulation for better scroll */
  .touch-manipulation {
    touch-action: manipulation;
  }
}
```

---

## Component Styles

### Button Variants

```css
@layer components {
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    font-weight: 500;
    border-radius: var(--radius-xl);
    transition: all var(--transition-normal);
    cursor: pointer;
    white-space: nowrap;
  }

  /* Size variants */
  .btn-sm {
    padding: 0.5rem 1rem;
    font-size: 0.875rem;
  }

  .btn-md {
    padding: 0.75rem 1.25rem;
    font-size: 1rem;
  }

  .btn-lg {
    padding: 1rem 1.75rem;
    font-size: 1.125rem;
  }

  /* Primary button */
  .btn-primary {
    background-color: var(--color-accent);
    color: white;
    box-shadow: var(--shadow-soft);
  }

  .btn-primary:hover {
    background-color: var(--color-accent-dark);
    transform: translateY(-1px);
    box-shadow: var(--shadow-medium);
  }

  .btn-primary:active {
    transform: translateY(0);
  }

  /* Secondary button */
  .btn-secondary {
    background-color: var(--color-surface-secondary);
    color: var(--color-text-primary);
  }

  .btn-secondary:hover {
    background-color: var(--color-border);
  }

  /* Outline button */
  .btn-outline {
    background: transparent;
    border: 1.5px solid var(--color-border-strong);
    color: var(--color-text-primary);
  }

  .btn-outline:hover {
    border-color: var(--color-accent);
    color: var(--color-accent);
    background: var(--color-surface-secondary);
  }

  /* Ghost button */
  .btn-ghost {
    background: transparent;
    color: var(--color-text-primary);
  }

  .btn-ghost:hover {
    background: var(--color-surface-secondary);
  }

  /* Disabled state */
  .btn:disabled,
  .btn.disabled {
    opacity: 0.5;
    cursor: not-allowed;
    pointer-events: none;
  }
}
```

### Card Styles

```css
@layer components {
  .card {
    background-color: var(--color-surface);
    border-radius: var(--radius-xl);
    border: 1px solid var(--color-border);
    padding: 1.5rem;
    transition: all var(--transition-normal);
  }

  .card-hover:hover {
    box-shadow: var(--shadow-medium);
    border-color: var(--color-border-strong);
    transform: translateY(-2px);
  }

  .card-elevated {
    box-shadow: var(--shadow-soft);
  }

  .card-flat {
    box-shadow: none;
    border: none;
    background-color: var(--color-surface-secondary);
  }
}
```

### Input Styles

```css
@layer components {
  .input {
    width: 100%;
    padding: 0.875rem 1rem;
    background-color: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    font-size: 1rem;
    color: var(--color-text-primary);
    transition: all var(--transition-fast);
  }

  .input::placeholder {
    color: var(--color-text-tertiary);
  }

  .input:focus {
    outline: none;
    border-color: var(--color-accent);
    box-shadow: 0 0 0 3px rgba(45, 149, 150, 0.15);
  }

  .input:disabled {
    background-color: var(--color-surface-secondary);
    cursor: not-allowed;
    opacity: 0.7;
  }

  .input-error {
    border-color: #ef4444;
  }

  .input-error:focus {
    border-color: #ef4444;
    box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.15);
  }

  /* Label */
  .label {
    display: block;
    margin-bottom: 0.5rem;
    font-size: 0.875rem;
    font-weight: 500;
    color: var(--color-text-primary);
  }

  /* Helper/error text */
  .input-helper {
    margin-top: 0.375rem;
    font-size: 0.875rem;
    color: var(--color-text-tertiary);
  }

  .input-error-text {
    margin-top: 0.375rem;
    font-size: 0.875rem;
    color: #ef4444;
  }
}
```

---

## Admin Panel Styles

```css
@layer components {
  /* Layout */
  .admin-layout {
    display: flex;
    min-height: 100vh;
    background-color: var(--color-bg);
  }

  /* Sidebar */
  .admin-sidebar {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: 260px;
    background-color: var(--color-surface);
    border-right: 1px solid var(--color-border);
    display: flex;
    flex-direction: column;
    z-index: 30;
    transition: transform var(--transition-normal);
  }

  /* Mobile: hidden by default */
  @media (max-width: 1023px) {
    .admin-sidebar {
      transform: translateX(-100%);
    }

    .admin-sidebar.open {
      transform: translateX(0);
    }
  }

  .admin-sidebar-header {
    padding: 1.5rem;
    border-bottom: 1px solid var(--color-border);
  }

  .admin-sidebar-nav {
    flex: 1;
    overflow-y: auto;
    padding: 1rem 0;
  }

  .admin-sidebar-nav-item {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.75rem 1.5rem;
    color: var(--color-text-secondary);
    font-size: 0.875rem;
    font-weight: 500;
    transition: all var(--transition-fast);
  }

  .admin-sidebar-nav-item:hover {
    background-color: var(--color-surface-secondary);
    color: var(--color-text-primary);
  }

  .admin-sidebar-nav-item.active {
    background-color: var(--color-accent);
    background-opacity: 0.1;
    color: var(--color-accent);
    border-right: 3px solid var(--color-accent);
  }

  .admin-sidebar-nav-item .icon {
    width: 1.25rem;
    height: 1.25rem;
  }

  .admin-sidebar-nav-item .badge {
    margin-left: auto;
    padding: 0.125rem 0.5rem;
    font-size: 0.75rem;
    font-weight: 600;
    background-color: var(--color-accent);
    color: white;
    border-radius: 9999px;
  }

  .admin-sidebar-footer {
    padding: 1rem 1.5rem;
    border-top: 1px solid var(--color-border);
  }

  /* Main content */
  .admin-main {
    flex: 1;
    margin-left: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  @media (min-width: 1024px) {
    .admin-main {
      margin-left: 260px;
    }
  }

  .admin-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 1.5rem;
    background-color: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
    position: sticky;
    top: 0;
    z-index: 20;
  }

  .admin-header h1 {
    font-size: 1.5rem;
    font-weight: 600;
    font-family: var(--font-display);
  }

  .admin-content {
    flex: 1;
    padding: 1.5rem;
  }

  @media (min-width: 768px) {
    .admin-content {
      padding: 2rem;
    }
  }

  /* Toolbar */
  .admin-toolbar {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 1.5rem;
  }

  @media (min-width: 640px) {
    .admin-toolbar {
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
    }
  }

  .admin-toolbar-search {
    flex: 1;
    max-width: 300px;
  }

  /* Search input with icon */
  .admin-search {
    position: relative;
  }

  .admin-search .icon {
    position: absolute;
    left: 1rem;
    top: 50%;
    transform: translateY(-50%);
    width: 1rem;
    height: 1rem;
    color: var(--color-text-tertiary);
    pointer-events: none;
  }

  .admin-search input {
    padding-left: 2.75rem;
  }

  /* Cards */
  .admin-card {
    background-color: var(--color-surface);
    border-radius: var(--radius-xl);
    border: 1px solid var(--color-border);
    padding: 1.5rem;
  }

  .admin-card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1.5rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--color-border);
  }

  .admin-card-title {
    font-size: 1.125rem;
    font-weight: 600;
    color: var(--color-text-primary);
  }

  /* List items */
  .admin-list-item {
    display: flex;
    align-items: flex-start;
    gap: 1rem;
    padding: 1rem 1.25rem;
    background-color: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    transition: all var(--transition-fast);
  }

  .admin-list-item:hover {
    border-color: var(--color-border-strong);
    box-shadow: var(--shadow-soft);
  }

  /* Empty state */
  .admin-empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 4rem 2rem;
    text-align: center;
  }

  .admin-empty-state .icon {
    width: 3rem;
    height: 3rem;
    color: var(--color-text-tertiary);
    margin-bottom: 1rem;
  }

  .admin-empty-state h3 {
    font-size: 1.125rem;
    font-weight: 600;
    color: var(--color-text-primary);
    margin-bottom: 0.5rem;
  }

  .admin-empty-state p {
    font-size: 0.875rem;
    color: var(--color-text-secondary);
  }

  /* Buttons */
  .admin-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    padding: 0.625rem 1rem;
    font-size: 0.875rem;
    font-weight: 500;
    border-radius: var(--radius-lg);
    transition: all var(--transition-fast);
    cursor: pointer;
    white-space: nowrap;
  }

  .admin-btn-primary {
    background-color: var(--color-accent);
    color: white;
  }

  .admin-btn-primary:hover {
    background-color: var(--color-accent-dark);
  }

  .admin-btn-secondary {
    background-color: var(--color-surface-secondary);
    color: var(--color-text-primary);
    border: 1px solid var(--color-border);
  }

  .admin-btn-secondary:hover {
    background-color: var(--color-border);
  }

  .admin-btn-danger {
    background-color: #ef4444;
    color: white;
  }

  .admin-btn-danger:hover {
    background-color: #dc2626;
  }

  /* Input */
  .admin-input {
    width: 100%;
    padding: 0.625rem 0.875rem;
    background-color: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    font-size: 0.875rem;
    color: var(--color-text-primary);
    transition: all var(--transition-fast);
  }

  .admin-input:focus {
    outline: none;
    border-color: var(--color-accent);
    box-shadow: 0 0 0 2px rgba(45, 149, 150, 0.1);
  }

  .admin-input::placeholder {
    color: var(--color-text-tertiary);
  }

  /* Label */
  .admin-label {
    display: block;
    margin-bottom: 0.375rem;
    font-size: 0.875rem;
    font-weight: 500;
    color: var(--color-text-primary);
  }

  /* Select */
  .admin-select {
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 24 24' fill='none' stroke='%235C524A' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m6 9 6 6 6-6'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 0.75rem center;
    padding-right: 2.5rem;
  }

  /* Table */
  .admin-table {
    width: 100%;
    border-collapse: collapse;
  }

  .admin-table th {
    text-align: left;
    padding: 0.75rem 1rem;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--color-text-secondary);
    background-color: var(--color-surface-secondary);
    border-bottom: 1px solid var(--color-border);
  }

  .admin-table td {
    padding: 1rem;
    border-bottom: 1px solid var(--color-border);
    color: var(--color-text-primary);
    font-size: 0.875rem;
  }

  .admin-table tr:hover td {
    background-color: var(--color-surface-secondary);
  }

  /* Badges */
  .admin-badge {
    display: inline-flex;
    align-items: center;
    padding: 0.25rem 0.625rem;
    font-size: 0.75rem;
    font-weight: 500;
    border-radius: 9999px;
  }

  .admin-badge-success {
    background-color: #dcfce7;
    color: #166534;
  }

  .dark .admin-badge-success {
    background-color: rgba(22, 101, 52, 0.2);
    color: #86efac;
  }

  .admin-badge-warning {
    background-color: #fef3c7;
    color: #92400e;
  }

  .dark .admin-badge-warning {
    background-color: rgba(146, 64, 14, 0.2);
    color: #fcd34d;
  }

  .admin-badge-error {
    background-color: #fee2e2;
    color: #991b1b;
  }

  .dark .admin-badge-error {
    background-color: rgba(153, 27, 27, 0.2);
    color: #fca5a5;
  }

  .admin-badge-info {
    background-color: #dbeafe;
    color: #1e40af;
  }

  .dark .admin-badge-info {
    background-color: rgba(30, 64, 175, 0.2);
    color: #93c5fd;
  }

  .admin-badge-neutral {
    background-color: var(--color-surface-secondary);
    color: var(--color-text-secondary);
  }

  /* Stat cards */
  .admin-stat-card {
    background-color: var(--color-surface);
    border-radius: var(--radius-xl);
    border: 1px solid var(--color-border);
    padding: 1.5rem;
  }

  .admin-stat-card .label {
    font-size: 0.875rem;
    color: var(--color-text-secondary);
    margin-bottom: 0.25rem;
  }

  .admin-stat-card .value {
    font-size: 2rem;
    font-weight: 700;
    color: var(--color-text-primary);
  }

  .admin-stat-card .change {
    font-size: 0.75rem;
    margin-top: 0.5rem;
  }

  .admin-stat-card .change.positive {
    color: #059669;
  }

  .admin-stat-card .change.negative {
    color: #dc2626;
  }

  /* Tabs */
  .admin-tabs {
    display: flex;
    gap: 0.25rem;
    border-bottom: 1px solid var(--color-border);
    margin-bottom: 1.5rem;
    overflow-x: auto;
  }

  .admin-tab {
    padding: 0.75rem 1rem;
    font-size: 0.875rem;
    font-weight: 500;
    color: var(--color-text-secondary);
    border-bottom: 2px solid transparent;
    white-space: nowrap;
    transition: all var(--transition-fast);
  }

  .admin-tab:hover {
    color: var(--color-text-primary);
  }

  .admin-tab.active {
    color: var(--color-accent);
    border-bottom-color: var(--color-accent);
  }
}
```

---

## Prose Styles (Blog Content)

```css
@layer components {
  .prose {
    max-width: 65ch;
    color: var(--color-text-secondary);
    line-height: 1.75;
  }

  .prose h1,
  .prose h2,
  .prose h3,
  .prose h4 {
    color: var(--color-text-primary);
    margin-top: 2em;
    margin-bottom: 0.5em;
    line-height: 1.3;
  }

  .prose h1 {
    font-size: 2.25rem;
  }

  .prose h2 {
    font-size: 1.75rem;
  }

  .prose h3 {
    font-size: 1.5rem;
  }

  .prose p {
    margin-bottom: 1.25em;
  }

  .prose a {
    color: var(--color-accent);
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .prose a:hover {
    color: var(--color-accent-dark);
  }

  .prose strong {
    color: var(--color-text-primary);
    font-weight: 600;
  }

  .prose ul,
  .prose ol {
    margin: 1.25em 0;
    padding-left: 1.5em;
  }

  .prose li {
    margin: 0.5em 0;
  }

  .prose ul li::marker {
    color: var(--color-accent);
  }

  .prose ol li::marker {
    color: var(--color-accent);
    font-weight: 600;
  }

  .prose blockquote {
    border-left: 4px solid var(--color-accent);
    padding-left: 1.5em;
    margin: 1.5em 0;
    font-style: italic;
    color: var(--color-text-primary);
  }

  .prose img {
    border-radius: var(--radius-xl);
    margin: 2em 0;
  }

  .prose code {
    background-color: var(--color-surface-secondary);
    padding: 0.125em 0.375em;
    border-radius: var(--radius-sm);
    font-size: 0.875em;
  }

  .prose pre {
    background-color: var(--color-surface-secondary);
    padding: 1.5em;
    border-radius: var(--radius-lg);
    overflow-x: auto;
    margin: 1.5em 0;
  }

  .prose pre code {
    background: none;
    padding: 0;
  }

  .prose hr {
    border: none;
    border-top: 1px solid var(--color-border);
    margin: 2em 0;
  }
}
```

---

## Reduced Motion

```css
@layer base {
  @media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
}
```

---

## Print Styles

```css
@media print {
  /* Hide navigation and interactive elements */
  header,
  footer,
  .chatbot,
  .cookie-banner,
  .admin-sidebar,
  button,
  nav {
    display: none !important;
  }

  /* Reset colors */
  body {
    background: white !important;
    color: black !important;
  }

  /* Full width content */
  main {
    margin: 0 !important;
    padding: 0 !important;
    max-width: none !important;
  }

  /* Show link URLs */
  a[href]::after {
    content: " (" attr(href) ")";
    font-size: 0.8em;
    color: #666;
  }

  /* Page breaks */
  h2, h3 {
    page-break-after: avoid;
  }

  img {
    page-break-inside: avoid;
  }
}
```

---

## Color Palette Reference

### Default Theme (Warm Sand & Teal)

| Variable | Light Mode | Dark Mode | Usage |
|----------|------------|-----------|-------|
| `--color-accent` | `#2D9596` | `#2D9596` | CTAs, links, highlights |
| `--color-primary` | `#4A4239` | `#4A4239` | Brand, headings |
| `--color-secondary` | `#D4C4A8` | `#D4C4A8` | Warm backgrounds |
| `--color-bg` | `#FAF7F2` | `#1F1C19` | Page background |
| `--color-surface` | `#FFFFFF` | `#2A2622` | Cards, modals |
| `--color-surface-secondary` | `#F5F0E8` | `#353129` | Alternating sections |
| `--color-text-primary` | `#2A2520` | `#F2EDE8` | Headings |
| `--color-text-secondary` | `#5C524A` | `#C4B9AC` | Body text |
| `--color-text-tertiary` | `#8A7F74` | `#8A7F74` | Muted text |
| `--color-border` | `rgba(61,53,47,0.15)` | `rgba(196,176,144,0.15)` | Subtle borders |

### Alternative Themes

See BLUEPRINT.md for complete preset definitions.

---

## Font Loading

Add to `index.html` `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;500&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Source+Sans+3:wght@300;400;500;600&display=swap" rel="stylesheet">
```

---

*Styling Blueprint v2.0 - Complete CSS system reference*
