# Coaching Website Blueprint v2.0

## Purpose

This blueprint enables Claude to build professional coaching/freelancer websites from scratch. It documents every architectural decision, code pattern, and implementation detail from a proven production implementation.

**Target Audience**: Claude (AI assistant) building new client websites
**Source**: agnes-eberhardt.de reference implementation
**NOT**: Next.js, not server-side rendering, not React Router

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (Single Page Application)                │
│                                                                             │
│  Vite 7.x + React 19 + TypeScript 5.9 + Tailwind CSS 4                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     CONTEXT PROVIDER STACK                           │   │
│  │  ThemeProvider → LanguageProvider → ToastProvider → AdminProvider    │   │
│  │  → ImagesProvider → SiteContentProvider → PageSectionsProvider       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        CUSTOM ROUTER                                 │   │
│  │  pushState-based navigation | Pattern matching | Anchor scroll       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────────────────┐   │
│  │ Public Pages  │  │ Admin Pages   │  │ Shared Components             │   │
│  │ - HomePage    │  │ - Dashboard   │  │ - UI (Button, Card, Modal)    │   │
│  │ - AboutPage   │  │ - Services    │  │ - Layout (Header, Footer)     │   │
│  │ - Services    │  │ - Events      │  │ - Sections (Hero, About...)   │   │
│  │ - Events      │  │ - Blog        │  │ - Admin (ImagePickerModal)    │   │
│  │ - Blog        │  │ - Gallery     │  │                               │   │
│  │ - Contact     │  │ - Settings    │  │                               │   │
│  │ - Legal       │  │ - AI Tools    │  │                               │   │
│  └───────────────┘  └───────────────┘  └───────────────────────────────┘   │
├────────────────────────────────────────────────────────────────────────────┤
│                           SUPABASE BACKEND                                  │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐     │
│  │   PostgreSQL    │  │    Storage      │  │    Edge Functions       │     │
│  │                 │  │                 │  │                         │     │
│  │   14 Tables     │  │   gallery       │  │   chat/                 │     │
│  │   RLS Enabled   │  │   bucket        │  │   - OpenRouter API      │     │
│  │   Bilingual     │  │   (public)      │  │   - Streaming support   │     │
│  │   _de/_en cols  │  │                 │  │                         │     │
│  │                 │  │                 │  │   generate-image/       │     │
│  │                 │  │                 │  │   - Replicate API       │     │
│  │                 │  │                 │  │   - Fal.ai API          │     │
│  │                 │  │                 │  │   - Auto-save to gallery│     │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────┘     │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack with Exact Versions

| Layer | Technology | Version | Purpose | Why This Choice |
|-------|------------|---------|---------|-----------------|
| **Build** | Vite | 7.x | Build tool, HMR | Fastest dev experience, native ESM |
| **UI** | React | 19.x | Declarative UI | Latest features, concurrent rendering |
| **Types** | TypeScript | 5.9.x | Type safety | Strict mode, better DX |
| **Styles** | Tailwind CSS | 4.x | Utility-first CSS | New @theme syntax, CSS variables |
| **Backend** | Supabase | 2.x | BaaS | PostgreSQL, Storage, Edge Functions |
| **Icons** | Lucide React | Latest | Icon library | Tree-shakeable, consistent |
| **Dates** | date-fns | Latest | Date formatting | Locale support (de/en) |
| **Markdown** | react-markdown | Latest | Blog content | Secure, customizable |

### Critical: NOT These Technologies
- **NOT Next.js** - This is a pure Vite SPA
- **NOT React Router** - Uses custom pushState router
- **NOT Redux** - Uses React Context API
- **NOT styled-components** - Uses Tailwind CSS

---

## Directory Structure (Complete)

```
project-root/
├── public/
│   ├── favicon.ico
│   └── images/
│       └── logo.png
├── src/
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.tsx           # Primary/Secondary/Outline/Ghost variants
│   │   │   ├── Card.tsx             # Standard card with hover effects
│   │   │   ├── Input.tsx            # Text/Email/Textarea with labels
│   │   │   ├── Modal.tsx            # Centered modal with backdrop
│   │   │   ├── Toast.tsx            # Notification component
│   │   │   ├── Spinner.tsx          # Loading indicator (sm/md/lg)
│   │   │   ├── AnimateOnScroll.tsx  # Intersection Observer wrapper
│   │   │   ├── Chatbot.tsx          # Floating AI chat widget
│   │   │   ├── CookieBanner.tsx     # GDPR consent banner
│   │   │   ├── Lightbox.tsx         # Image gallery lightbox
│   │   │   └── index.ts             # Re-exports all UI components
│   │   ├── layout/
│   │   │   ├── Header.tsx           # Navigation with mobile menu
│   │   │   ├── Footer.tsx           # Footer with links, social, newsletter
│   │   │   ├── Container.tsx        # Max-width wrapper
│   │   │   └── index.ts
│   │   ├── sections/
│   │   │   ├── Hero.tsx             # Hero with dynamic content + CTA
│   │   │   ├── About.tsx            # About section with image
│   │   │   ├── Services.tsx         # Service cards grid
│   │   │   ├── Approach.tsx         # Methodology steps
│   │   │   ├── Testimonials.tsx     # Client testimonials carousel
│   │   │   ├── Contact.tsx          # Contact form + info
│   │   │   ├── UpcomingEvents.tsx   # Event cards with booking
│   │   │   └── index.ts
│   │   ├── admin/
│   │   │   ├── ImagePickerModal.tsx # Gallery image selector
│   │   │   └── index.ts
│   │   └── SEO.tsx                  # Meta tags management
│   ├── contexts/
│   │   ├── ThemeContext.tsx         # Dark/light mode + DB colors
│   │   ├── LanguageContext.tsx      # DE/EN i18n
│   │   ├── AdminContext.tsx         # Auth state + session
│   │   ├── ToastContext.tsx         # Notification queue
│   │   ├── ImagesContext.tsx        # Gallery images cache
│   │   ├── SiteContentContext.tsx   # CMS content cache
│   │   ├── PageSectionsContext.tsx  # Page structure cache
│   │   └── index.ts                 # Re-exports all contexts
│   ├── pages/
│   │   ├── HomePage.tsx
│   │   ├── AboutPage.tsx
│   │   ├── ServicesPage.tsx
│   │   ├── ServiceDetailPage.tsx    # Dynamic route: /angebote/:slug
│   │   ├── EventsPage.tsx
│   │   ├── EventDetailPage.tsx      # Dynamic route + booking form
│   │   ├── BlogPage.tsx
│   │   ├── BlogPostPage.tsx         # Markdown rendering
│   │   ├── ContactPage.tsx
│   │   ├── ImpressumPage.tsx        # Legal: Impressum
│   │   ├── DatenschutzPage.tsx      # Legal: Privacy Policy
│   │   ├── NewsletterConfirmPage.tsx # Double opt-in confirmation
│   │   ├── admin/
│   │   │   ├── AdminLayout.tsx      # Sidebar + header wrapper
│   │   │   ├── AdminLogin.tsx       # Password-based auth
│   │   │   ├── AdminDashboard.tsx   # Stats + quick actions
│   │   │   ├── AdminServices.tsx    # Service CRUD
│   │   │   ├── AdminEvents.tsx      # Event CRUD + bookings view
│   │   │   ├── AdminBlog.tsx        # Blog post editor
│   │   │   ├── AdminGallery.tsx     # Image management + AI gen
│   │   │   ├── AdminTestimonials.tsx
│   │   │   ├── AdminContacts.tsx    # Contact form submissions
│   │   │   ├── AdminBookings.tsx    # Event booking management
│   │   │   ├── AdminNewsletter.tsx  # Subscriber management
│   │   │   ├── AdminSettings.tsx    # Site settings + theme
│   │   │   ├── AdminAITools.tsx     # AI content generation
│   │   │   ├── AdminAISettings.tsx  # AI model configuration
│   │   │   ├── AdminPageBuilder.tsx # Section ordering
│   │   │   ├── AdminSiteContent.tsx # CMS text editor
│   │   │   └── index.ts
│   │   └── index.ts
│   ├── hooks/
│   │   └── useSupabase.ts           # Supabase query helpers
│   ├── lib/
│   │   ├── router.tsx               # Custom pushState router
│   │   └── supabase.ts              # Supabase client instance
│   ├── types/
│   │   ├── database.ts              # Generated Supabase types
│   │   └── index.ts                 # Type re-exports
│   ├── App.tsx                      # Main app with routing logic
│   ├── main.tsx                     # React entry point
│   └── index.css                    # Complete Tailwind + custom CSS
├── supabase/
│   └── functions/
│       ├── chat/
│       │   └── index.ts             # AI chatbot endpoint
│       └── generate-image-replicate/
│           └── index.ts             # AI image generation
├── docs/
│   └── blueprint/                   # This documentation
├── .env                             # Environment variables
├── package.json
├── tsconfig.json
├── vite.config.ts
└── index.html
```

---

## Core Pattern 1: Context Provider Stack

The app uses 7 nested Context providers in a specific order. This order matters because inner providers may depend on outer ones.

### Provider Order (App.tsx)

```tsx
// App.tsx - Full implementation
import {
  ThemeProvider,
  LanguageProvider,
  ToastProvider,
  AdminProvider,
  ImagesProvider,
  SiteContentProvider,
  PageSectionsProvider,
  useAdmin
} from './contexts'
import { Header, Footer } from './components/layout'
import { ToastContainer, Chatbot, CookieBanner } from './components/ui'
import { useRouter } from './lib/router'
// ... page imports

function AppContent() {
  const { route } = useRouter()
  const isAdmin = route.path.startsWith('/admin')

  return (
    <div className="min-h-screen flex flex-col" style={{ backgroundColor: 'var(--color-bg)' }}>
      {!isAdmin && <Header />}
      <main className="flex-1">
        <Router />
      </main>
      {!isAdmin && <Footer />}
      {!isAdmin && <Chatbot />}
      {!isAdmin && <CookieBanner />}
      <ToastContainer />
    </div>
  )
}

export default function App() {
  return (
    <ThemeProvider>           {/* 1. Theme first - provides CSS variables */}
      <LanguageProvider>      {/* 2. Language - DE/EN toggle */}
        <ToastProvider>       {/* 3. Toast - notification system */}
          <AdminProvider>     {/* 4. Admin - auth state */}
            <ImagesProvider>  {/* 5. Images - gallery cache */}
              <SiteContentProvider>    {/* 6. Content - CMS text */}
                <PageSectionsProvider> {/* 7. Sections - page structure */}
                  <AppContent />
                </PageSectionsProvider>
              </SiteContentProvider>
            </ImagesProvider>
          </AdminProvider>
        </ToastProvider>
      </LanguageProvider>
    </ThemeProvider>
  )
}
```

### Each Context Explained

#### ThemeContext.tsx
```tsx
// Purpose: Dark/light mode toggle + load theme colors from database
interface ThemeContextValue {
  theme: 'light' | 'dark'
  toggleTheme: () => void
  themeSettings: ThemeSettings | null  // From theme_settings table
}

// Key behaviors:
// 1. On mount: Load theme_settings from Supabase
// 2. Apply CSS custom properties to :root element
// 3. Toggle .dark class on document.documentElement
// 4. Persist preference to localStorage
```

#### LanguageContext.tsx
```tsx
// Purpose: Bilingual content (German/English)
interface LanguageContextValue {
  language: 'de' | 'en'
  setLanguage: (lang: 'de' | 'en') => void
  t: (key: string) => string  // Translation helper
}

// Key behaviors:
// 1. Default to 'de' (German)
// 2. Persist to localStorage
// 3. Used throughout app for content selection
```

#### AdminContext.tsx
```tsx
// Purpose: Admin authentication state
interface AdminContextValue {
  isAuthenticated: boolean
  login: (password: string) => boolean
  logout: () => void
}

// Key behaviors:
// 1. Compare password with admin_settings.admin_password_hash
// 2. Store session token in localStorage
// 3. Protect admin routes via isAuthenticated check
```

#### SiteContentContext.tsx
```tsx
// Purpose: Cache and provide CMS text content
interface SiteContentContextValue {
  content: Record<string, SiteContent>  // Keyed by content.key
  getContent: (key: string) => string    // Auto-resolves language
  loading: boolean
  refetch: () => Promise<void>
}

// Key behaviors:
// 1. Fetch all site_content on mount
// 2. getContent('hero.title') returns content_de or content_en based on language
// 3. Cache prevents repeated fetches
```

#### PageSectionsContext.tsx
```tsx
// Purpose: Dynamic page section configuration
interface PageSectionsContextValue {
  sections: PageSection[]
  getSectionsForPage: (page: string) => PageSection[]  // Filter by page, sorted
  loading: boolean
}

// Key behaviors:
// 1. Fetch all page_sections on mount
// 2. Filter by page name ('home', 'about', etc.)
// 3. Sort by display_order
// 4. Filter by is_active
```

---

## Core Pattern 2: Custom Router

The app uses a custom pushState router instead of React Router. This keeps the bundle smaller and provides full control.

### router.tsx Complete Implementation

```tsx
// src/lib/router.tsx
import { useState, useEffect, useCallback } from 'react'

export type Route = {
  path: string
  params: Record<string, string>
}

function parsePath(): Route {
  const pathname = window.location.pathname || '/'
  const searchParams = new URLSearchParams(window.location.search)
  const params: Record<string, string> = {}

  searchParams.forEach((value, key) => {
    params[key] = value
  })

  return { path: pathname, params }
}

export function useRouter() {
  const [route, setRoute] = useState<Route>(parsePath)

  useEffect(() => {
    const handlePopState = () => setRoute(parsePath())
    window.addEventListener('popstate', handlePopState)
    return () => window.removeEventListener('popstate', handlePopState)
  }, [])

  const navigate = useCallback((path: string) => {
    window.history.pushState({}, '', path)
    setRoute(parsePath())
  }, [])

  // Pattern matching for dynamic routes
  const match = useCallback((pattern: string): Record<string, string> | null => {
    const patternParts = pattern.split('/')
    const pathParts = route.path.split('/')

    if (patternParts.length !== pathParts.length) return null

    const params: Record<string, string> = {}

    for (let i = 0; i < patternParts.length; i++) {
      if (patternParts[i].startsWith(':')) {
        // Dynamic segment - extract param
        params[patternParts[i].slice(1)] = pathParts[i]
      } else if (patternParts[i] !== pathParts[i]) {
        return null
      }
    }

    return params
  }, [route.path])

  return { route, navigate, match }
}

export function Link({
  href,
  children,
  className,
  onClick
}: {
  href: string
  children: React.ReactNode
  className?: string
  onClick?: () => void
}) {
  const handleClick = (e: React.MouseEvent) => {
    e.preventDefault()
    if (onClick) onClick()

    // Handle anchor links (e.g., /page#section)
    const [, anchor] = href.split('#')

    // Navigate using History API
    window.history.pushState({}, '', href)
    window.dispatchEvent(new PopStateEvent('popstate'))

    if (anchor) {
      // Scroll to anchor after page renders
      setTimeout(() => {
        const element = document.getElementById(anchor)
        if (element) {
          element.scrollIntoView({ behavior: 'smooth' })
        }
      }, 100)
    } else {
      // Scroll to top instantly
      window.scrollTo({ top: 0, left: 0, behavior: 'instant' })
    }
  }

  return (
    <a href={href} className={`cursor-pointer ${className || ''}`} onClick={handleClick}>
      {children}
    </a>
  )
}
```

### Router Usage in App.tsx

```tsx
function Router() {
  const { match, route } = useRouter()

  // Admin routes - no header/footer
  if (route.path.startsWith('/admin')) {
    return <AdminRouter />
  }

  // Dynamic routes with params
  const serviceMatch = match('/angebote/:slug')
  if (serviceMatch) {
    return <ServiceDetailPage slug={serviceMatch.slug} />
  }

  const eventMatch = match('/veranstaltungen/:slug')
  if (eventMatch) {
    return <EventDetailPage slug={eventMatch.slug} />
  }

  const blogMatch = match('/blog/:slug')
  if (blogMatch) {
    return <BlogPostPage slug={blogMatch.slug} />
  }

  // Static routes
  if (match('/ueber-mich')) return <AboutPage />
  if (match('/angebote')) return <ServicesPage />
  if (match('/veranstaltungen')) return <EventsPage />
  if (match('/blog')) return <BlogPage />
  if (match('/kontakt')) return <ContactPage />
  if (match('/impressum')) return <ImpressumPage />
  if (match('/datenschutz')) return <DatenschutzPage />
  if (match('/newsletter/bestaetigen')) return <NewsletterConfirmPage />

  // Default to home page
  return <HomePage />
}

function AdminRouter() {
  const { isAuthenticated } = useAdmin()
  const { match } = useRouter()

  if (!isAuthenticated) {
    return <AdminLogin />
  }

  // Admin sub-routes
  if (match('/admin/services')) return <AdminServices />
  if (match('/admin/events')) return <AdminEvents />
  if (match('/admin/blog')) return <AdminBlog />
  if (match('/admin/testimonials')) return <AdminTestimonials />
  if (match('/admin/contacts')) return <AdminContacts />
  if (match('/admin/bookings')) return <AdminBookings />
  if (match('/admin/newsletter')) return <AdminNewsletter />
  if (match('/admin/settings')) return <AdminSettings />
  if (match('/admin/ai-tools')) return <AdminAITools />
  if (match('/admin/ai-settings')) return <AdminAISettings />
  if (match('/admin/gallery')) return <AdminGallery />
  if (match('/admin/page-builder')) return <AdminPageBuilder />
  if (match('/admin/site-content')) return <AdminSiteContent />

  // Default admin dashboard
  return <AdminDashboard />
}
```

---

## Core Pattern 3: Bilingual Content

Every piece of content has German (_de) and English (_en) versions.

### Database Pattern
```sql
-- Every content table has bilingual columns
title_de text NOT NULL,
title_en text NOT NULL,
description_de text NOT NULL,
description_en text NOT NULL,
```

### Frontend Usage Pattern
```tsx
// 1. Get current language from context
const { language } = useLanguage()

// 2. Select appropriate field
const title = language === 'de' ? item.title_de : item.title_en
const description = language === 'de' ? item.description_de : item.description_en

// 3. Or use helper from SiteContentContext
const { getContent } = useSiteContent()
const heroTitle = getContent('hero.title')  // Auto-selects based on language
```

### site_content Key Conventions
```
hero.title
hero.subtitle
hero.cta_primary
hero.cta_secondary
about.title
about.intro
about.description
about.quote
services.title
services.subtitle
approach.title
approach.steps           // JSON array
contact.title
contact.subtitle
contact.address
contact.phone
contact.email
footer.copyright
footer.social_links      // JSON object
meta.site_title
meta.site_description
```

---

## Core Pattern 4: Admin System

### Authentication Flow

```tsx
// AdminContext.tsx
export function AdminProvider({ children }: { children: ReactNode }) {
  const [isAuthenticated, setIsAuthenticated] = useState(false)

  useEffect(() => {
    // Check for existing session
    const session = localStorage.getItem('admin_session')
    if (session) {
      setIsAuthenticated(true)
    }
  }, [])

  const login = (password: string): boolean => {
    // In production, compare with admin_settings.admin_password_hash
    // For simplicity, comparing directly (should hash in production)
    const storedHash = 'changeme123' // Fetched from admin_settings

    if (password === storedHash) {
      localStorage.setItem('admin_session', 'authenticated')
      setIsAuthenticated(true)
      return true
    }
    return false
  }

  const logout = () => {
    localStorage.removeItem('admin_session')
    setIsAuthenticated(false)
  }

  return (
    <AdminContext.Provider value={{ isAuthenticated, login, logout }}>
      {children}
    </AdminContext.Provider>
  )
}
```

### AdminLayout Pattern

Every admin page wraps content in AdminLayout:

```tsx
// AdminLayout.tsx - Key structure
interface AdminLayoutProps {
  children: ReactNode
  title: string
  actions?: ReactNode  // Optional header actions (buttons)
}

export function AdminLayout({ children, title, actions }: AdminLayoutProps) {
  const { logout } = useAdmin()
  const { theme, toggleTheme } = useTheme()
  const [sidebarOpen, setSidebarOpen] = useState(false)
  const [stats, setStats] = useState({ contacts: 0, bookings: 0 })

  // Fetch badge counts for sidebar
  useEffect(() => {
    async function fetchStats() {
      const [contacts, bookings] = await Promise.all([
        supabase.from('contact_submissions').select('id', { count: 'exact', head: true }).eq('status', 'neu'),
        supabase.from('bookings').select('id', { count: 'exact', head: true }).eq('status', 'ausstehend')
      ])
      setStats({
        contacts: contacts.count || 0,
        bookings: bookings.count || 0
      })
    }
    fetchStats()
  }, [])

  // Navigation items with sections
  const navItems = [
    { icon: LayoutDashboard, label: 'Dashboard', href: '/admin', exact: true },
    { divider: true, label: 'Inhalte' },
    { icon: FileText, label: 'Angebote', href: '/admin/services' },
    { icon: Calendar, label: 'Veranstaltungen', href: '/admin/events' },
    { icon: BookOpen, label: 'Blog', href: '/admin/blog' },
    { icon: Quote, label: 'Referenzen', href: '/admin/testimonials' },
    { icon: ImageIcon, label: 'Galerie', href: '/admin/gallery' },
    { divider: true, label: 'Website' },
    { icon: Layout, label: 'Seitenaufbau', href: '/admin/page-builder' },
    { icon: Type, label: 'Website-Texte', href: '/admin/site-content' },
    { divider: true, label: 'Kommunikation' },
    { icon: MessageSquare, label: 'Kontaktanfragen', href: '/admin/contacts', badge: stats.contacts },
    { icon: Users, label: 'Buchungen', href: '/admin/bookings', badge: stats.bookings },
    { icon: Mail, label: 'Newsletter', href: '/admin/newsletter' },
    { divider: true, label: 'Tools' },
    { icon: Sparkles, label: 'KI-Werkzeuge', href: '/admin/ai-tools' },
    { icon: Bot, label: 'KI-Einstellungen', href: '/admin/ai-settings' },
    { icon: Settings, label: 'Einstellungen', href: '/admin/settings' }
  ]

  return (
    <div className="admin-layout">
      {/* Mobile overlay */}
      {sidebarOpen && <div className="fixed inset-0 bg-black/50 z-30 lg:hidden" onClick={() => setSidebarOpen(false)} />}

      {/* Sidebar */}
      <aside className={`admin-sidebar ${sidebarOpen ? 'open' : ''}`}>
        <div className="admin-sidebar-header">...</div>
        <nav className="admin-sidebar-nav">
          {navItems.map((item, index) => {
            if ('divider' in item) {
              return <div key={index} className="px-6 py-3"><span className="text-xs font-semibold uppercase">{item.label}</span></div>
            }
            return (
              <Link key={item.href} href={item.href} className={`admin-sidebar-nav-item ${isActive(item.href) ? 'active' : ''}`}>
                <item.icon className="icon" />
                <span>{item.label}</span>
                {item.badge && <span className="badge">{item.badge}</span>}
              </Link>
            )
          })}
        </nav>
        <div className="admin-sidebar-footer">
          <Link href="/">Website ansehen</Link>
          <button onClick={logout}>Abmelden</button>
        </div>
      </aside>

      {/* Main content */}
      <div className="admin-main">
        <header className="admin-header">
          <div className="flex items-center gap-4">
            <button className="lg:hidden" onClick={() => setSidebarOpen(true)}><Menu /></button>
            <h1>{title}</h1>
          </div>
          <div className="flex items-center gap-3">
            <button onClick={toggleTheme}>{theme === 'dark' ? <Sun /> : <Moon />}</button>
            {actions}
          </div>
        </header>
        <main className="admin-content">{children}</main>
      </div>
    </div>
  )
}
```

### Admin CRUD Page Pattern

All admin pages follow this structure:

```tsx
// Example: AdminServices.tsx pattern
export function AdminServices() {
  const { showToast } = useToast()
  const [items, setItems] = useState<Service[]>([])
  const [filteredItems, setFilteredItems] = useState<Service[]>([])
  const [loading, setLoading] = useState(true)
  const [selectedItem, setSelectedItem] = useState<Service | null>(null)
  const [isEditing, setIsEditing] = useState(false)
  const [searchTerm, setSearchTerm] = useState('')
  const [categoryFilter, setCategoryFilter] = useState('all')

  // 1. Fetch data on mount
  useEffect(() => {
    fetchItems()
  }, [])

  // 2. Filter when search/filter changes
  useEffect(() => {
    let filtered = [...items]
    if (searchTerm) {
      filtered = filtered.filter(i => i.title_de.toLowerCase().includes(searchTerm.toLowerCase()))
    }
    if (categoryFilter !== 'all') {
      filtered = filtered.filter(i => i.category === categoryFilter)
    }
    setFilteredItems(filtered)
  }, [items, searchTerm, categoryFilter])

  // 3. CRUD operations
  async function fetchItems() {
    const { data, error } = await supabase.from('services').select('*').order('display_order')
    if (error) showToast('Fehler beim Laden', 'error')
    setItems(data || [])
    setLoading(false)
  }

  async function createItem(data: Partial<Service>) {
    const { error } = await supabase.from('services').insert(data)
    if (error) { showToast('Fehler', 'error'); return }
    showToast('Erstellt', 'success')
    fetchItems()
    setIsEditing(false)
  }

  async function updateItem(id: string, data: Partial<Service>) {
    const { error } = await supabase.from('services').update(data).eq('id', id)
    if (error) { showToast('Fehler', 'error'); return }
    showToast('Aktualisiert', 'success')
    fetchItems()
    setSelectedItem(null)
  }

  async function deleteItem(id: string) {
    if (!confirm('Wirklich löschen?')) return
    const { error } = await supabase.from('services').delete().eq('id', id)
    if (error) { showToast('Fehler', 'error'); return }
    showToast('Gelöscht', 'success')
    fetchItems()
  }

  // 4. Toolbar actions
  const actions = (
    <Button onClick={() => setIsEditing(true)}>
      <Plus className="w-4 h-4 mr-2" />
      Neues Angebot
    </Button>
  )

  return (
    <AdminLayout title="Angebote" actions={actions}>
      {/* Toolbar with search + filter */}
      <div className="admin-toolbar">
        <div className="admin-toolbar-search admin-search">
          <Search className="icon" />
          <input value={searchTerm} onChange={e => setSearchTerm(e.target.value)} placeholder="Suchen..." className="admin-input" />
        </div>
        <select value={categoryFilter} onChange={e => setCategoryFilter(e.target.value)} className="admin-select">
          <option value="all">Alle Kategorien</option>
          <option value="einzelcoaching">Einzelcoaching</option>
          <option value="organisation">Organisation</option>
          <option value="seminar">Seminar</option>
        </select>
      </div>

      {/* Content: Loading / Empty / List */}
      {loading ? (
        <div className="flex justify-center py-12"><Spinner size="lg" /></div>
      ) : filteredItems.length === 0 ? (
        <div className="admin-empty-state">
          <FileText className="icon" />
          <h3>Keine Angebote</h3>
          <p>Erstellen Sie Ihr erstes Angebot</p>
        </div>
      ) : (
        <div className="space-y-3">
          {filteredItems.map(item => (
            <div key={item.id} className="admin-list-item cursor-pointer" onClick={() => setSelectedItem(item)}>
              <div className="flex-1">
                <h3 className="font-semibold">{item.title_de}</h3>
                <p className="text-sm text-muted">{item.short_description_de}</p>
              </div>
              <span className={`admin-badge ${item.is_active ? 'admin-badge-success' : 'admin-badge-neutral'}`}>
                {item.is_active ? 'Aktiv' : 'Inaktiv'}
              </span>
            </div>
          ))}
        </div>
      )}

      {/* Edit/Create Modal */}
      <Modal isOpen={isEditing || !!selectedItem} onClose={() => { setIsEditing(false); setSelectedItem(null) }}>
        {/* Form fields */}
      </Modal>
    </AdminLayout>
  )
}
```

### Status Badge Pattern

```tsx
// Consistent status badges across admin pages
const getStatusBadge = (status: string) => {
  const styles: Record<string, string> = {
    // Contact statuses
    'neu': 'admin-badge-warning',
    'gelesen': 'admin-badge-info',
    'beantwortet': 'admin-badge-success',
    'archiviert': 'admin-badge-neutral',
    // Booking statuses
    'ausstehend': 'admin-badge-warning',
    'bestaetigt': 'admin-badge-success',
    'storniert': 'admin-badge-error'
  }
  return <span className={`admin-badge ${styles[status] || 'admin-badge-neutral'}`}>{status}</span>
}
```

---

## Core Pattern 5: Image Picker

Reusable modal for selecting images from gallery:

```tsx
// components/admin/ImagePickerModal.tsx
interface ImagePickerModalProps {
  isOpen: boolean
  onClose: () => void
  onSelect: (imageId: string, imageUrl: string) => void
  currentImageId?: string
}

export function ImagePickerModal({ isOpen, onClose, onSelect, currentImageId }: ImagePickerModalProps) {
  const { images, loading, refetch } = useImages()
  const [searchTerm, setSearchTerm] = useState('')
  const [selectedCategory, setSelectedCategory] = useState('all')

  const filteredImages = images.filter(img => {
    const matchesSearch = img.alt_de.toLowerCase().includes(searchTerm.toLowerCase())
    const matchesCategory = selectedCategory === 'all' || img.category === selectedCategory
    return matchesSearch && matchesCategory && img.is_active
  })

  return (
    <Modal isOpen={isOpen} onClose={onClose} title="Bild auswählen" size="xl">
      {/* Search + category filter */}
      <div className="flex gap-3 mb-4">
        <input value={searchTerm} onChange={e => setSearchTerm(e.target.value)} placeholder="Suchen..." className="admin-input flex-1" />
        <select value={selectedCategory} onChange={e => setSelectedCategory(e.target.value)} className="admin-select">
          <option value="all">Alle</option>
          <option value="hero">Hero</option>
          <option value="about">Über mich</option>
          <option value="services">Angebote</option>
          {/* ... more categories */}
        </select>
      </div>

      {/* Image grid */}
      <div className="grid grid-cols-3 md:grid-cols-4 gap-4 max-h-96 overflow-y-auto">
        {filteredImages.map(image => (
          <div
            key={image.id}
            onClick={() => onSelect(image.id, image.src)}
            className={`aspect-square rounded-lg overflow-hidden cursor-pointer border-2 ${
              currentImageId === image.id ? 'border-accent' : 'border-transparent hover:border-accent/50'
            }`}
          >
            <img src={image.src} alt={image.alt_de} className="w-full h-full object-cover" />
          </div>
        ))}
      </div>
    </Modal>
  )
}

// Usage in admin pages:
const [showImagePicker, setShowImagePicker] = useState(false)
const [selectedImage, setSelectedImage] = useState<{ id: string; url: string } | null>(null)

<button onClick={() => setShowImagePicker(true)}>Bild auswählen</button>

<ImagePickerModal
  isOpen={showImagePicker}
  onClose={() => setShowImagePicker(false)}
  onSelect={(id, url) => {
    setSelectedImage({ id, url })
    setShowImagePicker(false)
  }}
  currentImageId={selectedImage?.id}
/>
```

---

## Edge Functions

### Chat Function (OpenRouter API)

```ts
// supabase/functions/chat/index.ts
import "jsr:@supabase/functions-js/edge-runtime.d.ts"
import { createClient } from "jsr:@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

interface ChatMessage {
  role: 'system' | 'user' | 'assistant'
  content: string
}

interface ChatRequest {
  message: string
  history?: ChatMessage[]
  language?: string
  stream?: boolean
  messages?: ChatMessage[]  // Direct messages for admin tools
}

Deno.serve(async (req: Request) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const OPENROUTER_API_KEY = Deno.env.get('OPENROUTER_API_KEY')
    if (!OPENROUTER_API_KEY) throw new Error('OPENROUTER_API_KEY not configured')

    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    // Fetch model and system prompt from database
    const [modelResult, settingsResult] = await Promise.all([
      supabase.from('ai_settings').select('value').eq('key', 'chat_model').single(),
      supabase.from('admin_settings').select('chatbot_system_prompt').single()
    ])

    const modelId = modelResult.data?.value?.model_id || 'anthropic/claude-haiku-4.5'
    const systemPrompt = settingsResult.data?.chatbot_system_prompt || 'Du bist ein hilfreicher Assistent.'

    const body: ChatRequest = await req.json()
    const { message, history = [], stream = false, messages: directMessages } = body

    // Build messages - support both chatbot and admin tools format
    let messages: ChatMessage[]
    if (directMessages?.length > 0) {
      messages = directMessages
    } else {
      messages = [
        { role: 'system', content: systemPrompt },
        ...history,
        { role: 'user', content: message }
      ]
    }

    // Call OpenRouter API
    const response = await fetch('https://openrouter.ai/api/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${OPENROUTER_API_KEY}`,
        'Content-Type': 'application/json',
        'HTTP-Referer': Deno.env.get('SITE_URL') || 'https://example.com',
        'X-Title': 'Coaching Website'
      },
      body: JSON.stringify({
        model: modelId,
        messages,
        temperature: 0.7,
        max_tokens: 2000,
        stream
      })
    })

    if (!response.ok) throw new Error(`OpenRouter API error: ${response.status}`)

    // Handle streaming
    if (stream) {
      return new Response(response.body, {
        headers: { ...corsHeaders, 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache' }
      })
    }

    const data = await response.json()
    return new Response(JSON.stringify({
      success: true,
      message: data.choices?.[0]?.message?.content || '',
      model: modelId
    }), { headers: { ...corsHeaders, 'Content-Type': 'application/json' } })

  } catch (error) {
    return new Response(JSON.stringify({
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error'
    }), { headers: { ...corsHeaders, 'Content-Type': 'application/json' }, status: 500 })
  }
})
```

### Image Generation Function (Replicate/Fal.ai)

```ts
// supabase/functions/generate-image-replicate/index.ts
// Supports both Replicate and Fal.ai providers
// Key features:
// 1. Fetch model settings from ai_settings table
// 2. Generate image via selected provider
// 3. Download and upload to Supabase Storage
// 4. Save to gallery_images table
// 5. Return public URL

interface GenerateImageRequest {
  prompt: string
  referenceImages?: string[]
  resolution?: '1K' | '2K' | '4K'
  aspectRatio?: string
  outputFormat?: 'jpg' | 'png'
  style?: string
}

// Provider-specific generation functions:
// - generateWithReplicate(): Uses Replicate API with polling
// - generateWithFal(): Uses Fal.ai queue API

// Response format:
{
  success: true,
  imageUrl: 'https://...supabase.co/storage/v1/object/public/gallery/ai-xxx.jpg',
  predictionId: 'xxx',
  saved: true,
  galleryImage: { id, src, alt_de, alt_en, is_ai_generated: true, ai_prompt },
  provider: 'replicate' | 'fal'
}
```

---

## Theme Settings

### 6 Built-in Presets

```tsx
const themePresets = [
  {
    name: 'Warm Sand & Teal (Standard)',
    preset_name: 'Warm Sand & Teal',
    primary_color: '#4A4239',
    primary_light: '#5C524A',
    primary_dark: '#3A342C',
    secondary_color: '#D4C4A8',
    secondary_light: '#E8DCC8',
    secondary_dark: '#C4B090',
    accent_color: '#2D9596',
    accent_light: '#40A8A9',
    accent_dark: '#238485',
    text_primary: '#2A2520',
    text_secondary: '#5C524A',
    text_light: '#8A7F74',
    bg_light: '#FAF7F2',
    surface_light: '#FFFFFF',
    surface_secondary_light: '#F5F0E8',
    bg_dark: '#1F1C19',
    surface_dark: '#2A2622',
    surface_secondary_dark: '#353129',
  },
  {
    name: 'Ocean Blue',
    preset_name: 'Ocean Blue',
    accent_color: '#2563EB',
    // ... other colors
  },
  {
    name: 'Warm Earth (Terracotta)',
    preset_name: 'Warm Earth',
    accent_color: '#C2703D',
    // ... other colors
  },
  {
    name: 'Nature Green',
    preset_name: 'Nature Green',
    accent_color: '#059669',
    // ... other colors
  },
  {
    name: 'Elegant Purple',
    preset_name: 'Elegant Purple',
    accent_color: '#7C3AED',
    // ... other colors
  },
  {
    name: 'Soft Rose',
    preset_name: 'Soft Rose',
    accent_color: '#E11D48',
    // ... other colors
  }
]
```

### Font Options

```tsx
const fontOptions = [
  { label: 'Cormorant Garamond', value: 'Cormorant Garamond' },
  { label: 'Playfair Display', value: 'Playfair Display' },
  { label: 'Source Serif Pro', value: 'Source Serif Pro' },
  { label: 'Libre Baskerville', value: 'Libre Baskerville' },
  { label: 'Lora', value: 'Lora' },
  { label: 'Merriweather', value: 'Merriweather' }
]

const bodyFontOptions = [
  { label: 'Source Sans 3', value: 'Source Sans 3' },
  { label: 'Inter', value: 'Inter' },
  { label: 'Open Sans', value: 'Open Sans' },
  { label: 'Roboto', value: 'Roboto' },
  { label: 'Lato', value: 'Lato' },
  { label: 'Nunito Sans', value: 'Nunito Sans' }
]
```

---

## Service Categories

Three fixed categories for services (enforced by database constraint):

| Category | German Label | English Label | Use Case |
|----------|--------------|---------------|----------|
| `einzelcoaching` | Einzelcoaching | Individual Coaching | 1:1 sessions |
| `organisation` | Organisation | Organizational | Team/company work |
| `seminar` | Seminar | Seminar | Group workshops |

---

## Status Workflows

### Contact Submissions

```
neu → gelesen → beantwortet → archiviert
(new)  (read)    (answered)    (archived)
```

### Event Bookings

```
ausstehend → bestaetigt → storniert
(pending)    (confirmed)   (cancelled)
```

---

## URL Structure

### Public Routes (German)

| Path | Page | Notes |
|------|------|-------|
| `/` | HomePage | Dynamic sections from page_sections |
| `/ueber-mich` | AboutPage | About the coach |
| `/angebote` | ServicesPage | All services |
| `/angebote/:slug` | ServiceDetailPage | Service detail |
| `/veranstaltungen` | EventsPage | All events |
| `/veranstaltungen/:slug` | EventDetailPage | Event detail + booking |
| `/blog` | BlogPage | Blog listing |
| `/blog/:slug` | BlogPostPage | Blog post (markdown) |
| `/kontakt` | ContactPage | Contact form |
| `/impressum` | ImpressumPage | Legal: Impressum |
| `/datenschutz` | DatenschutzPage | Legal: Privacy |
| `/newsletter/bestaetigen` | NewsletterConfirmPage | Double opt-in |

### Admin Routes

| Path | Page |
|------|------|
| `/admin` | AdminDashboard |
| `/admin/services` | AdminServices |
| `/admin/events` | AdminEvents |
| `/admin/blog` | AdminBlog |
| `/admin/testimonials` | AdminTestimonials |
| `/admin/contacts` | AdminContacts |
| `/admin/bookings` | AdminBookings |
| `/admin/newsletter` | AdminNewsletter |
| `/admin/settings` | AdminSettings |
| `/admin/ai-tools` | AdminAITools |
| `/admin/ai-settings` | AdminAISettings |
| `/admin/gallery` | AdminGallery |
| `/admin/page-builder` | AdminPageBuilder |
| `/admin/site-content` | AdminSiteContent |

---

## Environment Variables

### Frontend (.env)
```env
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx...
```

### Edge Functions (Supabase Secrets)
```bash
supabase secrets set OPENROUTER_API_KEY=sk-xxx
supabase secrets set REPLICATE_API_TOKEN=r8-xxx
supabase secrets set FAL_KEY=xxx
supabase secrets set SITE_URL=https://your-domain.com
```

---

## Build Configuration

### vite.config.ts
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

### package.json Dependencies
```json
{
  "dependencies": {
    "@supabase/supabase-js": "^2.x",
    "clsx": "^2.x",
    "date-fns": "^3.x",
    "lucide-react": "^0.x",
    "react": "^19.x",
    "react-dom": "^19.x",
    "react-markdown": "^9.x"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.x",
    "@types/react": "^18.x",
    "@types/react-dom": "^18.x",
    "@vitejs/plugin-react": "^4.x",
    "tailwindcss": "^4.x",
    "typescript": "^5.x",
    "vite": "^7.x"
  }
}
```

---

## Deployment

### Vercel (Recommended)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Add environment variables in Vercel dashboard:
# - VITE_SUPABASE_URL
# - VITE_SUPABASE_ANON_KEY
```

### Netlify
```bash
# Build
npm run build

# Deploy dist folder to Netlify
# Add environment variables in Netlify settings
```

### Edge Functions
```bash
# Install Supabase CLI
npm install -g supabase

# Login and link project
supabase login
supabase link --project-ref your-project-ref

# Set secrets
supabase secrets set OPENROUTER_API_KEY=xxx
supabase secrets set REPLICATE_API_TOKEN=xxx

# Deploy functions
supabase functions deploy chat
supabase functions deploy generate-image-replicate
```

---

## Quick Start Checklist

1. [ ] Create Vite + React + TypeScript project
2. [ ] Install dependencies (supabase, lucide, date-fns, react-markdown)
3. [ ] Configure Tailwind CSS 4 with @tailwindcss/vite
4. [ ] Create Supabase project
5. [ ] Run database migrations (see SCHEMA.md)
6. [ ] Create 'gallery' storage bucket (public)
7. [ ] Set up RLS policies
8. [ ] Deploy edge functions with secrets
9. [ ] Copy src/ structure
10. [ ] Customize brand colors in theme_settings
11. [ ] Seed initial content
12. [ ] Deploy to Vercel/Netlify

---

*Blueprint v2.0 - Complete implementation reference from agnes-eberhardt.de*
