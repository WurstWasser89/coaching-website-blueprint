# Performance Optimization Guide

Complete performance optimization documentation for coaching websites. Target: Lighthouse 90+.

---

## Performance Targets

### Core Web Vitals

| Metric | Target | Good | Needs Improvement | Poor |
|--------|--------|------|-------------------|------|
| **LCP** (Largest Contentful Paint) | < 2.5s | < 2.5s | 2.5-4s | > 4s |
| **INP** (Interaction to Next Paint) | < 200ms | < 200ms | 200-500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | < 0.1 | < 0.1 | 0.1-0.25 | > 0.25 |

### Lighthouse Targets

| Category | Target Score |
|----------|-------------|
| Performance | 90+ |
| Accessibility | 95+ |
| Best Practices | 95+ |
| SEO | 95+ |

---

## Part 1: Image Optimization

### Image Formats

| Format | Use Case | Compression |
|--------|----------|-------------|
| **WebP** | Photos, complex images | Best overall |
| **AVIF** | Next-gen (limited support) | Best compression |
| **SVG** | Icons, logos, illustrations | Vector, scalable |
| **PNG** | Transparency needed | Larger files |
| **JPEG** | Fallback for older browsers | Good compression |

### Image Sizing

```typescript
// Recommended image sizes
const IMAGE_SIZES = {
  hero: {
    desktop: { width: 1920, height: 1080 },
    tablet: { width: 1024, height: 768 },
    mobile: { width: 640, height: 480 },
  },
  thumbnail: {
    width: 400,
    height: 300,
  },
  avatar: {
    width: 200,
    height: 200,
  },
  ogImage: {
    width: 1200,
    height: 630,
  },
}
```

### Responsive Images Implementation

```tsx
// Responsive image component
interface ResponsiveImageProps {
  src: string
  alt: string
  className?: string
  sizes?: string
  priority?: boolean
}

export function ResponsiveImage({
  src,
  alt,
  className,
  sizes = '100vw',
  priority = false,
}: ResponsiveImageProps) {
  // Generate srcset for different sizes
  const srcSet = [320, 640, 1024, 1920]
    .map(w => `${getImageUrl(src, w)} ${w}w`)
    .join(', ')

  return (
    <img
      src={getImageUrl(src, 1024)}
      srcSet={srcSet}
      sizes={sizes}
      alt={alt}
      className={className}
      loading={priority ? 'eager' : 'lazy'}
      decoding={priority ? 'sync' : 'async'}
    />
  )
}

// Example usage
<ResponsiveImage
  src="/images/hero.jpg"
  alt="Hero image"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 80vw, 1200px"
  priority={true}  // For above-the-fold images
/>
```

### Supabase Storage with Transforms

```typescript
// Image URL with transforms
function getOptimizedImageUrl(
  path: string,
  width: number,
  quality: number = 80
): string {
  const { data } = supabase.storage
    .from('images')
    .getPublicUrl(path, {
      transform: {
        width,
        quality,
        format: 'webp',
      },
    })
  return data.publicUrl
}

// Usage
const heroImage = getOptimizedImageUrl('hero.jpg', 1920, 85)
const thumbnail = getOptimizedImageUrl('service.jpg', 400, 75)
```

### Image Lazy Loading

```tsx
// Native lazy loading (recommended)
<img src="image.jpg" alt="..." loading="lazy" />

// Intersection Observer for advanced control
function useLazyImage(src: string) {
  const [loaded, setLoaded] = useState(false)
  const ref = useRef<HTMLImageElement>(null)

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setLoaded(true)
          observer.disconnect()
        }
      },
      { rootMargin: '100px' }
    )

    if (ref.current) observer.observe(ref.current)
    return () => observer.disconnect()
  }, [])

  return { ref, loaded, src: loaded ? src : undefined }
}
```

### Image Compression Pipeline

```bash
# Before upload, compress images
# Using sharp (Node.js)
npm install sharp

# Compression script
const sharp = require('sharp')

async function optimizeImage(inputPath, outputPath) {
  await sharp(inputPath)
    .resize(1920, 1080, { fit: 'inside', withoutEnlargement: true })
    .webp({ quality: 80 })
    .toFile(outputPath)
}

# Or use online tools:
# - squoosh.app (Google)
# - tinypng.com
# - imageoptim.com
```

---

## Part 2: Code Optimization

### Bundle Size Management

#### Vite Build Analysis

```bash
# Install analyzer
npm install -D rollup-plugin-visualizer

# vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      gzipSize: true,
      brotliSize: true,
    }),
  ],
})

# Run build to see analysis
npm run build
```

#### Bundle Size Targets

| Bundle | Target | Action if Exceeded |
|--------|--------|-------------------|
| Main JS | < 150KB gzip | Code split |
| Vendor JS | < 100KB gzip | Tree shake |
| CSS | < 30KB gzip | Purge unused |
| Total Initial | < 300KB gzip | Lazy load |

### Code Splitting

```typescript
// Route-based code splitting
import { lazy, Suspense } from 'react'

// Lazy load pages
const AdminDashboard = lazy(() => import('./pages/admin/AdminDashboard'))
const BlogPage = lazy(() => import('./pages/BlogPage'))
const EventsPage = lazy(() => import('./pages/EventsPage'))

// Usage with Suspense
function App() {
  return (
    <Suspense fallback={<PageLoader />}>
      <Routes>
        <Route path="/admin" element={<AdminDashboard />} />
        <Route path="/blog" element={<BlogPage />} />
        <Route path="/events" element={<EventsPage />} />
      </Routes>
    </Suspense>
  )
}
```

### Tree Shaking

```typescript
// ✅ Good - Named imports (tree shakeable)
import { Button, Card } from './components/ui'
import { format } from 'date-fns'

// ❌ Bad - Default imports (no tree shaking)
import _ from 'lodash'
import moment from 'moment'

// ✅ Good - Import specific functions
import debounce from 'lodash/debounce'
```

### Vite Optimization Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    target: 'es2020',
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,  // Remove console.log in production
        drop_debugger: true,
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          ui: ['lucide-react'],
          markdown: ['react-markdown', 'remark-gfm'],
        },
      },
    },
    chunkSizeWarningLimit: 500,
  },
})
```

---

## Part 3: Rendering Optimization

### React Performance Patterns

#### Memoization

```typescript
// useMemo for expensive calculations
const filteredServices = useMemo(
  () => services.filter(s => s.category === selectedCategory),
  [services, selectedCategory]
)

// useCallback for stable function references
const handleSubmit = useCallback(async (data: FormData) => {
  await submitContact(data)
}, [])

// React.memo for component memoization
const ServiceCard = memo(function ServiceCard({ service }: Props) {
  return <div>{/* ... */}</div>
})
```

#### Avoid Unnecessary Re-renders

```typescript
// ❌ Bad - Creates new object every render
<Component style={{ color: 'red' }} />
<Component items={items.filter(x => x.active)} />

// ✅ Good - Stable references
const style = useMemo(() => ({ color: 'red' }), [])
const activeItems = useMemo(() => items.filter(x => x.active), [items])

<Component style={style} />
<Component items={activeItems} />
```

#### List Virtualization

```typescript
// For long lists (>100 items), use virtualization
import { FixedSizeList } from 'react-window'

function VirtualizedList({ items }: { items: Item[] }) {
  const Row = ({ index, style }: { index: number; style: CSSProperties }) => (
    <div style={style}>
      <ItemCard item={items[index]} />
    </div>
  )

  return (
    <FixedSizeList
      height={600}
      width="100%"
      itemCount={items.length}
      itemSize={120}
    >
      {Row}
    </FixedSizeList>
  )
}
```

### Animation Performance

#### CSS Transforms (Preferred)

```css
/* ✅ Good - GPU accelerated */
.animate-slide-up {
  transform: translateY(20px);
  opacity: 0;
  transition: transform 0.6s ease-out, opacity 0.6s ease-out;
}

.animate-slide-up.visible {
  transform: translateY(0);
  opacity: 1;
}

/* ❌ Bad - Triggers layout */
.animate-bad {
  margin-top: 20px;  /* Causes reflow */
  height: 0;         /* Causes reflow */
}
```

#### will-change Hint

```css
/* Use sparingly for known animations */
.animated-element {
  will-change: transform, opacity;
}

/* Remove after animation completes */
.animated-element.done {
  will-change: auto;
}
```

#### Reduce Motion Support

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Part 4: Network Optimization

### API Request Optimization

#### Request Batching

```typescript
// ❌ Bad - Multiple sequential requests
const services = await supabase.from('services').select()
const events = await supabase.from('events').select()
const posts = await supabase.from('blog_posts').select()

// ✅ Good - Parallel requests
const [services, events, posts] = await Promise.all([
  supabase.from('services').select(),
  supabase.from('events').select(),
  supabase.from('blog_posts').select(),
])
```

#### Select Only Needed Fields

```typescript
// ❌ Bad - Fetches all columns
const { data } = await supabase.from('blog_posts').select('*')

// ✅ Good - Fetches only needed columns
const { data } = await supabase.from('blog_posts').select(`
  id,
  title_de,
  title_en,
  slug,
  excerpt_de,
  excerpt_en,
  published_at
`)
```

#### Pagination

```typescript
// Paginated queries
const PAGE_SIZE = 10

async function fetchPosts(page: number) {
  const from = page * PAGE_SIZE
  const to = from + PAGE_SIZE - 1

  return supabase
    .from('blog_posts')
    .select('*', { count: 'exact' })
    .range(from, to)
    .order('published_at', { ascending: false })
}
```

### Caching Strategies

#### Client-Side Caching

```typescript
// Simple cache with expiration
class SimpleCache<T> {
  private cache = new Map<string, { data: T; expires: number }>()
  private defaultTTL = 5 * 60 * 1000 // 5 minutes

  get(key: string): T | null {
    const entry = this.cache.get(key)
    if (!entry) return null
    if (Date.now() > entry.expires) {
      this.cache.delete(key)
      return null
    }
    return entry.data
  }

  set(key: string, data: T, ttl = this.defaultTTL): void {
    this.cache.set(key, {
      data,
      expires: Date.now() + ttl,
    })
  }
}

// Usage in context
const servicesCache = new SimpleCache<Service[]>()

async function getServices() {
  const cached = servicesCache.get('services')
  if (cached) return cached

  const { data } = await supabase.from('services').select()
  servicesCache.set('services', data)
  return data
}
```

#### Stale-While-Revalidate Pattern

```typescript
function useSWR<T>(key: string, fetcher: () => Promise<T>) {
  const [data, setData] = useState<T | null>(null)
  const [isValidating, setIsValidating] = useState(false)

  useEffect(() => {
    // Return stale data immediately
    const cached = localStorage.getItem(key)
    if (cached) setData(JSON.parse(cached))

    // Revalidate in background
    setIsValidating(true)
    fetcher()
      .then(fresh => {
        setData(fresh)
        localStorage.setItem(key, JSON.stringify(fresh))
      })
      .finally(() => setIsValidating(false))
  }, [key])

  return { data, isValidating }
}
```

### Preloading

```html
<!-- Preload critical resources -->
<link rel="preload" href="/fonts/Inter.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/images/hero.webp" as="image">

<!-- Prefetch next page resources -->
<link rel="prefetch" href="/about">

<!-- DNS prefetch for external domains -->
<link rel="dns-prefetch" href="https://xxx.supabase.co">
```

```typescript
// Programmatic prefetch on hover
function PrefetchLink({ href, children }: { href: string; children: React.ReactNode }) {
  const handleMouseEnter = () => {
    const link = document.createElement('link')
    link.rel = 'prefetch'
    link.href = href
    document.head.appendChild(link)
  }

  return (
    <a href={href} onMouseEnter={handleMouseEnter}>
      {children}
    </a>
  )
}
```

---

## Part 5: CSS Optimization

### Tailwind CSS Optimization

#### Purge Unused Styles

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './index.html',
    './src/**/*.{js,ts,jsx,tsx}',
  ],
  // Tailwind v4 automatically purges unused styles in production
}
```

#### Avoid Dynamic Classes

```tsx
// ❌ Bad - Can't be purged
<div className={`text-${color}-500`} />

// ✅ Good - Static classes
const colorClasses = {
  red: 'text-red-500',
  blue: 'text-blue-500',
  green: 'text-green-500',
}
<div className={colorClasses[color]} />
```

### Critical CSS

```typescript
// Inline critical CSS for above-the-fold content
// In index.html
<style>
  /* Critical styles for initial render */
  body { margin: 0; font-family: system-ui; }
  .hero { min-height: 100vh; display: flex; align-items: center; }
  /* ... */
</style>

// Load full CSS async
<link rel="preload" href="/assets/main.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
```

---

## Part 6: Font Optimization

### Local Font Loading

```css
/* Load fonts locally instead of Google Fonts */
@font-face {
  font-family: 'Inter';
  src: url('/fonts/Inter-Variable.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;  /* Show fallback immediately */
}

@font-face {
  font-family: 'Playfair Display';
  src: url('/fonts/PlayfairDisplay-Variable.woff2') format('woff2');
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}
```

### Font Loading Strategy

```html
<!-- Preload critical fonts -->
<link rel="preload" href="/fonts/Inter-Variable.woff2" as="font" type="font/woff2" crossorigin>

<!-- Font subsetting: Only include needed characters -->
<!-- Use tools like glyphhanger or fonttools -->
```

### System Font Stack Fallback

```css
:root {
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-serif: 'Playfair Display', Georgia, 'Times New Roman', serif;
}
```

---

## Part 7: Third-Party Script Optimization

### Script Loading Strategies

```html
<!-- Defer non-critical scripts -->
<script defer src="https://plausible.io/js/script.js"></script>

<!-- Async for independent scripts -->
<script async src="/scripts/chatbot.js"></script>

<!-- Critical scripts: no defer/async -->
<script src="/scripts/critical.js"></script>
```

### Delayed Loading of Non-Essential Features

```typescript
// Load chatbot after page is interactive
useEffect(() => {
  const timeout = setTimeout(() => {
    import('./components/Chatbot').then(module => {
      setChatbot(() => module.Chatbot)
    })
  }, 3000)  // 3 second delay

  return () => clearTimeout(timeout)
}, [])

// Or load on user interaction
const loadChatbot = () => {
  import('./components/Chatbot').then(module => {
    setChatbot(() => module.Chatbot)
  })
}

<button onClick={loadChatbot}>Open Chat</button>
```

### Facade Pattern

```tsx
// Show lightweight placeholder until interaction
function ChatbotFacade() {
  const [loaded, setLoaded] = useState(false)

  if (!loaded) {
    return (
      <button
        onClick={() => setLoaded(true)}
        className="fixed bottom-4 right-4 p-4 bg-primary rounded-full"
      >
        <MessageCircle size={24} />
      </button>
    )
  }

  return <ActualChatbot />
}
```

---

## Part 8: Monitoring & Measurement

### Lighthouse CI

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI

on: [push]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            https://your-site.com/
            https://your-site.com/about
          budgetPath: ./lighthouse-budget.json
          uploadArtifacts: true
```

```json
// lighthouse-budget.json
[
  {
    "path": "/*",
    "resourceSizes": [
      { "resourceType": "script", "budget": 150 },
      { "resourceType": "stylesheet", "budget": 30 },
      { "resourceType": "image", "budget": 500 },
      { "resourceType": "total", "budget": 800 }
    ],
    "resourceCounts": [
      { "resourceType": "third-party", "budget": 5 }
    ]
  }
]
```

### Web Vitals Monitoring

```typescript
// Install web-vitals
import { onLCP, onINP, onCLS } from 'web-vitals'

function sendToAnalytics(metric: { name: string; value: number }) {
  // Send to your analytics
  console.log(metric)
}

onLCP(sendToAnalytics)
onINP(sendToAnalytics)
onCLS(sendToAnalytics)
```

### Performance Budget

| Resource | Budget |
|----------|--------|
| JavaScript (gzipped) | < 150KB |
| CSS (gzipped) | < 30KB |
| Images (total) | < 500KB |
| Fonts | < 100KB |
| Total page weight | < 1MB |
| Time to Interactive | < 3s |
| First Contentful Paint | < 1.5s |

---

## Part 9: Performance Checklist

### Pre-Launch Performance Audit

#### Images
- [ ] All images optimized and compressed
- [ ] WebP format with JPEG fallback
- [ ] Responsive images with srcset
- [ ] Lazy loading for below-fold images
- [ ] Appropriate image dimensions

#### Code
- [ ] Bundle size under budget
- [ ] Code splitting implemented
- [ ] Tree shaking working
- [ ] Console.logs removed
- [ ] Dead code eliminated

#### CSS
- [ ] Unused CSS purged
- [ ] Critical CSS inlined
- [ ] Fonts optimized
- [ ] No render-blocking CSS

#### Network
- [ ] HTTP/2 enabled
- [ ] Compression enabled (gzip/brotli)
- [ ] Caching headers configured
- [ ] API requests optimized

#### Third-Party
- [ ] Scripts deferred or async
- [ ] Non-essential scripts lazy loaded
- [ ] Analytics after main content

### Lighthouse Targets

- [ ] Performance: 90+
- [ ] Accessibility: 95+
- [ ] Best Practices: 95+
- [ ] SEO: 95+

---

## Quick Wins Checklist

If performance is poor, check these first:

1. [ ] **Large images** - Resize and compress
2. [ ] **Too many fonts** - Use system fonts or limit to 2
3. [ ] **Unused JavaScript** - Code split and tree shake
4. [ ] **No lazy loading** - Add loading="lazy" to images
5. [ ] **Blocking scripts** - Add defer/async
6. [ ] **No caching** - Configure cache headers
7. [ ] **Unoptimized API** - Paginate and select specific fields
8. [ ] **Too many requests** - Batch and cache

---

*PERFORMANCE.md v1.0 - Complete performance optimization guide for coaching websites*
