# Best Practices & Development Rules

## Overview

This document defines mandatory rules and best practices for developing coaching websites using this blueprint. These rules ensure consistency, maintainability, and quality across all implementations.

---

## Mandatory Rules

### 1. Documentation

**Rule: All documentation lives in `/docs`**

```
docs/
├── blueprint/          # Reusable blueprint documentation
├── screenshots/        # UI screenshots for reference
├── gdpr/              # GDPR compliance documentation
└── README.md          # Project-specific documentation
```

- NEVER create documentation files in the root directory
- NEVER scatter `.md` files across the codebase
- ALL project documentation goes in `/docs`
- Blueprint documentation goes in `/docs/blueprint`

---

### 2. Database Migrations

**Rule: Always use Supabase CLI for migrations**

```bash
# Step 1: Create a new migration file
supabase migration new <migration_name>

# Step 2: Edit the generated file in supabase/migrations/
# Add your SQL statements

# Step 3: Push to database
supabase db push

# Step 4: Generate updated TypeScript types
supabase gen types typescript --local > src/types/database.ts
```

**Migration Naming Convention**:
```bash
# Format: descriptive_snake_case
supabase migration new add_ai_settings_table
supabase migration new add_booking_status_column
supabase migration new create_newsletter_subscribers
```

**NEVER**:
- Run raw SQL directly in Supabase dashboard for schema changes
- Skip the migration file step
- Forget to regenerate TypeScript types after schema changes

---

### 3. Type Safety

**Rule: 100% TypeScript, zero `any` types**

```typescript
// ❌ BAD - Never use any
function handleData(data: any) { ... }

// ✅ GOOD - Always define types
interface ServiceData {
  id: string
  title_de: string
  title_en: string
  is_active: boolean
}

function handleData(data: ServiceData) { ... }
```

**Type Definition Rules**:

1. **Database types** go in `src/types/database.ts` (auto-generated)
2. **Component props** defined inline or in the same file
3. **Shared types** go in `src/types/index.ts`
4. **API response types** defined where used

```typescript
// src/types/index.ts
export interface Service {
  id: string
  title_de: string
  title_en: string
  slug: string
  description_de: string
  description_en: string
  category: 'einzelcoaching' | 'organisation' | 'seminar'
  price?: string
  duration?: string
  is_active: boolean
  display_order: number
  image_url?: string
  created_at: string
  updated_at: string
}

// Re-export database types
export type { Database } from './database'
```

**Strict Mode Required**:
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

---

### 4. Component Architecture

**Rule: Small, reusable, single-responsibility components**

**Component Size Guidelines**:
- Max 150-200 lines per component
- If larger, split into smaller components
- One component = one responsibility

**File Structure**:
```
src/components/
├── ui/                    # Reusable UI primitives
│   ├── Button.tsx         # ~50-80 lines
│   ├── Input.tsx          # ~60-100 lines
│   ├── Modal.tsx          # ~80-120 lines
│   ├── Card.tsx           # ~40-60 lines
│   ├── Spinner.tsx        # ~20-30 lines
│   └── index.ts           # Re-exports
├── layout/                # Layout components
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── Container.tsx
├── sections/              # Page sections
│   ├── Hero.tsx
│   ├── Services.tsx
│   └── Contact.tsx
└── admin/                 # Admin-specific components
    └── ImagePickerModal.tsx
```

**Component Template**:
```tsx
// src/components/ui/Button.tsx
import { type ReactNode, type ButtonHTMLAttributes } from 'react'
import { Spinner } from './Spinner'
import clsx from 'clsx'

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  loading?: boolean
  children: ReactNode
}

export function Button({
  variant = 'primary',
  size = 'md',
  loading = false,
  disabled,
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      className={clsx('btn', `btn-${variant}`, `btn-${size}`, className)}
      disabled={disabled || loading}
      {...props}
    >
      {loading && <Spinner size="sm" className="mr-2" />}
      {children}
    </button>
  )
}
```

**Composition Over Inheritance**:
```tsx
// ❌ BAD - Monolithic component
function ServiceCard({ service, onEdit, onDelete, showActions, isAdmin, ... }) {
  // 300+ lines of mixed concerns
}

// ✅ GOOD - Composed smaller components
function ServiceCard({ service, children }: ServiceCardProps) {
  return (
    <Card>
      <ServiceCardHeader service={service} />
      <ServiceCardContent service={service} />
      {children} {/* Slot for actions */}
    </Card>
  )
}

function ServiceCardActions({ onEdit, onDelete }: ActionProps) {
  return (
    <div className="flex gap-2">
      <Button variant="ghost" onClick={onEdit}>Edit</Button>
      <Button variant="danger" onClick={onDelete}>Delete</Button>
    </div>
  )
}

// Usage
<ServiceCard service={service}>
  <ServiceCardActions onEdit={handleEdit} onDelete={handleDelete} />
</ServiceCard>
```

---

### 5. Testing

**Rule: Tests accompany every component and utility**

**Test File Structure**:
```
src/
├── components/
│   └── ui/
│       ├── Button.tsx
│       └── Button.test.tsx      # Co-located test
├── hooks/
│   ├── useDebounce.ts
│   └── useDebounce.test.ts
└── lib/
    ├── utils.ts
    └── utils.test.ts
```

**Test Naming Convention**:
```typescript
// Component: Button.tsx → Button.test.tsx
// Hook: useDebounce.ts → useDebounce.test.ts
// Utility: formatDate.ts → formatDate.test.ts
```

**Minimum Test Coverage**:
- UI Components: Render, props, user interactions
- Hooks: All return values and state changes
- Utilities: All functions with edge cases
- API calls: Success and error states

**Example Component Test**:
```typescript
// src/components/ui/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { Button } from './Button'

describe('Button', () => {
  it('renders children correctly', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('applies variant classes', () => {
    render(<Button variant="primary">Primary</Button>)
    expect(screen.getByRole('button')).toHaveClass('btn-primary')
  })

  it('shows spinner when loading', () => {
    render(<Button loading>Loading</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })

  it('calls onClick handler', () => {
    const handleClick = vi.fn()
    render(<Button onClick={handleClick}>Click</Button>)
    fireEvent.click(screen.getByRole('button'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })
})
```

**Example Hook Test**:
```typescript
// src/hooks/useDebounce.test.ts
import { renderHook, act } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { useDebounce } from './useDebounce'

describe('useDebounce', () => {
  beforeEach(() => {
    vi.useFakeTimers()
  })

  afterEach(() => {
    vi.useRealTimers()
  })

  it('returns initial value immediately', () => {
    const { result } = renderHook(() => useDebounce('hello', 500))
    expect(result.current).toBe('hello')
  })

  it('debounces value changes', () => {
    const { result, rerender } = renderHook(
      ({ value }) => useDebounce(value, 500),
      { initialProps: { value: 'hello' } }
    )

    rerender({ value: 'world' })
    expect(result.current).toBe('hello') // Still old value

    act(() => {
      vi.advanceTimersByTime(500)
    })

    expect(result.current).toBe('world') // Now updated
  })
})
```

**Test Configuration** (vitest.config.ts):
```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      reporter: ['text', 'html'],
      exclude: ['node_modules/', 'src/test/']
    }
  }
})
```

---

### 6. Code Organization

**Rule: Consistent file and folder structure**

**Import Order**:
```typescript
// 1. React/external libraries
import { useState, useEffect } from 'react'
import { format } from 'date-fns'

// 2. Internal components
import { Button, Modal, Spinner } from '@/components/ui'
import { AdminLayout } from './AdminLayout'

// 3. Contexts/hooks
import { useToast, useAdmin } from '@/contexts'

// 4. Utilities/lib
import { supabase } from '@/lib/supabase'

// 5. Types
import type { Service, Event } from '@/types'

// 6. Styles (if any)
import './styles.css'
```

**Naming Conventions**:
```
Components:     PascalCase        Button.tsx, ServiceCard.tsx
Hooks:          camelCase         useDebounce.ts, useLocalStorage.ts
Utilities:      camelCase         formatDate.ts, validateEmail.ts
Types:          PascalCase        Service, BookingStatus
Constants:      SCREAMING_SNAKE   MAX_FILE_SIZE, API_ENDPOINTS
Files:          PascalCase        AdminDashboard.tsx (components)
                camelCase         supabase.ts, router.tsx (utilities)
```

**Index Files for Re-exports**:
```typescript
// src/components/ui/index.ts
export { Button } from './Button'
export { Card } from './Card'
export { Input } from './Input'
export { Modal } from './Modal'
export { Spinner } from './Spinner'
export { Toast } from './Toast'

// Usage in other files
import { Button, Card, Input } from '@/components/ui'
```

---

### 7. State Management

**Rule: React Context for global state, local state otherwise**

**When to Use Context**:
- Theme (dark/light mode)
- Language (DE/EN)
- Authentication state
- Toast notifications
- Site content (CMS data)

**When to Use Local State**:
- Form inputs
- UI state (modals, dropdowns)
- Component-specific data

**Context Pattern**:
```typescript
// src/contexts/ThemeContext.tsx
import { createContext, useContext, useState, useEffect, type ReactNode } from 'react'

interface ThemeContextValue {
  theme: 'light' | 'dark'
  toggleTheme: () => void
}

const ThemeContext = createContext<ThemeContextValue | null>(null)

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light')

  useEffect(() => {
    const saved = localStorage.getItem('theme') as 'light' | 'dark' | null
    if (saved) setTheme(saved)
  }, [])

  const toggleTheme = () => {
    const newTheme = theme === 'light' ? 'dark' : 'light'
    setTheme(newTheme)
    localStorage.setItem('theme', newTheme)
    document.documentElement.classList.toggle('dark', newTheme === 'dark')
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider')
  }
  return context
}
```

---

### 8. Error Handling

**Rule: Graceful error handling at every level**

**API Calls**:
```typescript
async function fetchServices(): Promise<Service[]> {
  try {
    const { data, error } = await supabase
      .from('services')
      .select('*')
      .order('display_order')

    if (error) {
      console.error('Error fetching services:', error)
      throw new Error('Failed to load services')
    }

    return data || []
  } catch (err) {
    console.error('Unexpected error:', err)
    return [] // Graceful fallback
  }
}
```

**Component Error Boundaries**:
```typescript
// src/components/ErrorBoundary.tsx
import { Component, type ReactNode } from 'react'

interface Props {
  children: ReactNode
  fallback?: ReactNode
}

interface State {
  hasError: boolean
}

export class ErrorBoundary extends Component<Props, State> {
  state = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, info)
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="p-8 text-center">
          <h2>Something went wrong</h2>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      )
    }

    return this.props.children
  }
}
```

**User Feedback with Toast**:
```typescript
const { showToast } = useToast()

async function handleSave(data: FormData) {
  try {
    await saveData(data)
    showToast('Erfolgreich gespeichert', 'success')
  } catch (err) {
    showToast('Fehler beim Speichern', 'error')
    console.error('Save error:', err)
  }
}
```

---

### 9. Performance

**Rule: Optimize for perceived performance**

**Lazy Loading**:
```typescript
import { lazy, Suspense } from 'react'
import { Spinner } from '@/components/ui'

// Lazy load admin pages
const AdminDashboard = lazy(() => import('./pages/admin/AdminDashboard'))
const AdminServices = lazy(() => import('./pages/admin/AdminServices'))

function App() {
  return (
    <Suspense fallback={<Spinner size="lg" />}>
      <Routes />
    </Suspense>
  )
}
```

**Image Optimization**:
```typescript
// Use loading="lazy" for below-fold images
<img
  src={imageUrl}
  alt={altText}
  loading="lazy"
  className="w-full h-64 object-cover"
/>

// Use appropriate sizes
<img
  src={imageUrl}
  srcSet={`${imageUrl}?w=400 400w, ${imageUrl}?w=800 800w`}
  sizes="(max-width: 768px) 400px, 800px"
  alt={altText}
/>
```

**Memoization**:
```typescript
import { useMemo, useCallback } from 'react'

function ServiceList({ services, filter }: Props) {
  // Memoize filtered list
  const filteredServices = useMemo(
    () => services.filter(s => s.category === filter),
    [services, filter]
  )

  // Memoize callbacks passed to children
  const handleEdit = useCallback((id: string) => {
    // ...
  }, [])

  return (
    <div>
      {filteredServices.map(service => (
        <ServiceCard key={service.id} service={service} onEdit={handleEdit} />
      ))}
    </div>
  )
}
```

---

### 10. Security

**Rule: Security-first development**

**Input Validation**:
```typescript
// Validate all user inputs
function validateEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(email)
}

function validatePhone(phone: string): boolean {
  const phoneRegex = /^[\d\s\-+()]+$/
  return phone.length >= 10 && phoneRegex.test(phone)
}

// Sanitize before display
import DOMPurify from 'dompurify'

function SafeHTML({ html }: { html: string }) {
  return (
    <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
  )
}
```

**Environment Variables**:
```typescript
// Only VITE_ prefixed vars are exposed to client
// .env
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...

// Server-side secrets (Edge Functions)
OPENROUTER_API_KEY=sk-or-...
REPLICATE_API_TOKEN=r8_...
```

**RLS Policies**:
```sql
-- Always enable RLS on tables with user data
ALTER TABLE contact_submissions ENABLE ROW LEVEL SECURITY;

-- Public read for published content
CREATE POLICY "Public can read active services"
ON services FOR SELECT
USING (is_active = true);

-- Admin-only write
CREATE POLICY "Admin can manage services"
ON services FOR ALL
USING (auth.role() = 'authenticated');
```

---

### 11. Accessibility

**Rule: WCAG 2.1 AA compliance minimum**

**Semantic HTML**:
```tsx
// ❌ BAD
<div onClick={handleClick}>Click me</div>

// ✅ GOOD
<button onClick={handleClick}>Click me</button>
```

**ARIA Labels**:
```tsx
<button
  aria-label="Close modal"
  aria-expanded={isOpen}
  onClick={onClose}
>
  <X className="w-5 h-5" />
</button>

<nav aria-label="Main navigation">
  <ul role="list">
    <li><a href="/">Home</a></li>
  </ul>
</nav>
```

**Focus Management**:
```tsx
function Modal({ isOpen, onClose, children }: ModalProps) {
  const closeButtonRef = useRef<HTMLButtonElement>(null)

  useEffect(() => {
    if (isOpen) {
      closeButtonRef.current?.focus()
    }
  }, [isOpen])

  return (
    <div role="dialog" aria-modal="true">
      <button ref={closeButtonRef} onClick={onClose}>
        Close
      </button>
      {children}
    </div>
  )
}
```

**Color Contrast**:
- Text on background: minimum 4.5:1 ratio
- Large text (18px+): minimum 3:1 ratio
- Use tools like WebAIM Contrast Checker

---

### 12. Git Workflow

**Rule: Conventional commits and clean history**

**Commit Message Format**:
```bash
# Format: type(scope): description
feat(services): add category filter
fix(booking): correct date validation
docs(readme): update installation steps
style(button): adjust hover animation
refactor(admin): extract ImagePicker component
test(utils): add formatDate tests
chore(deps): update dependencies
```

**Branch Naming**:
```bash
feature/add-service-categories
bugfix/booking-date-validation
docs/update-api-reference
refactor/admin-components
```

**Pre-commit Checks**:
```json
// package.json
{
  "scripts": {
    "lint": "eslint src --ext .ts,.tsx",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "pre-commit": "npm run lint && npm run typecheck && npm run test"
  }
}
```

---

## Development Checklist

### Before Starting a Feature

- [ ] Create feature branch from main
- [ ] Plan component structure (small, reusable)
- [ ] Define TypeScript types first
- [ ] Create migration if DB changes needed

### During Development

- [ ] Write tests alongside components
- [ ] Keep components under 200 lines
- [ ] Use TypeScript strictly (no `any`)
- [ ] Handle errors gracefully
- [ ] Add loading states
- [ ] Consider accessibility

### Before Committing

- [ ] Run `npm run lint`
- [ ] Run `npm run typecheck`
- [ ] Run `npm run test`
- [ ] Write meaningful commit message
- [ ] Update documentation if needed

### Before Merging

- [ ] All tests pass
- [ ] No TypeScript errors
- [ ] Documentation updated
- [ ] Migration pushed (if any)
- [ ] Types regenerated (if schema changed)

---

## Quick Commands Reference

```bash
# Development
npm run dev                    # Start dev server
npm run build                  # Build for production
npm run preview                # Preview production build

# Testing
npm run test                   # Run tests
npm run test:watch             # Run tests in watch mode
npm run test:coverage          # Run with coverage

# Linting
npm run lint                   # Run ESLint
npm run lint:fix               # Fix auto-fixable issues
npm run typecheck              # TypeScript check

# Database
supabase migration new <name>  # Create migration
supabase db push               # Push migrations
supabase gen types typescript --local > src/types/database.ts

# Edge Functions
supabase functions new <name>  # Create function
supabase functions deploy      # Deploy all functions
supabase functions serve       # Local development
```

---

*Best Practices v1.0 - Mandatory rules for all implementations*
