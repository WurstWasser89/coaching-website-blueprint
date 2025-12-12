# Admin System Blueprint v2.0

## Overview

This document provides a complete, 1:1 reference implementation of the admin dashboard system for coaching websites. The admin panel provides full CMS capabilities for managing all site content, AI tools, and settings.

**Key Features**:
- Responsive sidebar navigation with section groupings
- Dashboard with real-time statistics and alerts
- Full CRUD operations for all content types
- AI model configuration (Chat via OpenRouter, Images via Replicate/fal.ai)
- Theme customization with 6 presets
- Bilingual content editing (DE/EN)
- Data export functionality

---

## Default AI Configuration

### Standard Models (Default for All New Websites)

**Chat Model (Chatbot)**:
- Model: `anthropic/claude-haiku-4.5` (Claude Haiku 4.5)
- Provider: OpenRouter
- Environment Variable: `OPENROUTER_API_KEY`

**Text Extraction (OpenAI Alternative)**:
- Model: `openai/gpt-4.1-mini` (GPT-4.1 Mini)
- Provider: OpenRouter
- Use case: When OpenAI-specific extraction is needed

**Image Generation**:
- Model: `nano-banana-pro` (Google Gemini 3 Pro Image)
- Providers: Replicate (`google/nano-banana-pro`) or fal.ai (`fal-ai/nano-banana-pro`)
- Environment Variables: `REPLICATE_API_TOKEN` or `FAL_KEY`

---

## Admin Routes

| Route | Component | Purpose |
|-------|-----------|---------|
| `/admin` | AdminDashboard | Statistics, alerts, quick actions |
| `/admin/services` | AdminServices | Service offerings CRUD |
| `/admin/events` | AdminEvents | Events/workshops CRUD |
| `/admin/blog` | AdminBlog | Blog posts CRUD |
| `/admin/gallery` | AdminGallery | Image library management |
| `/admin/testimonials` | AdminTestimonials | Client reviews CRUD |
| `/admin/contacts` | AdminContacts | Contact form submissions |
| `/admin/bookings` | AdminBookings | Event registrations |
| `/admin/newsletter` | AdminNewsletter | Subscriber management |
| `/admin/page-builder` | AdminPageBuilder | Section ordering per page |
| `/admin/site-content` | AdminSiteContent | CMS text content editor |
| `/admin/ai-tools` | AdminAITools | AI content & image generation |
| `/admin/ai-settings` | AdminAISettings | AI model configuration |
| `/admin/settings` | AdminSettings | Site settings, theme, SEO |

---

## AdminLayout.tsx (Complete Implementation)

```tsx
import { useState, useEffect, type ReactNode } from 'react'
import { useAdmin, useTheme, useToast } from '../../contexts'
import { Link, useRouter } from '../../lib/router'
import { supabase } from '../../lib/supabase'
import {
  LayoutDashboard,
  FileText,
  Calendar,
  MessageSquare,
  Mail,
  Users,
  Settings,
  LogOut,
  BookOpen,
  Quote,
  Menu,
  X,
  Sun,
  Moon,
  ExternalLink,
  Sparkles,
  Image as ImageIcon,
  Layout,
  Type,
  Bot
} from 'lucide-react'

interface AdminLayoutProps {
  children: ReactNode
  title: string
  actions?: ReactNode
}

interface Stats {
  contacts: number
  bookings: number
}

export function AdminLayout({ children, title, actions }: AdminLayoutProps) {
  const { logout } = useAdmin()
  const { theme, toggleTheme } = useTheme()
  const { showToast } = useToast()
  const { route } = useRouter()
  const [sidebarOpen, setSidebarOpen] = useState(false)
  const [stats, setStats] = useState<Stats>({ contacts: 0, bookings: 0 })

  useEffect(() => {
    fetchStats()
  }, [])

  async function fetchStats() {
    try {
      const [contacts, bookings] = await Promise.all([
        supabase.from('contact_submissions').select('id', { count: 'exact', head: true }).eq('status', 'neu'),
        supabase.from('bookings').select('id', { count: 'exact', head: true }).eq('status', 'ausstehend')
      ])
      setStats({
        contacts: contacts.count || 0,
        bookings: bookings.count || 0
      })
    } catch (err) {
      console.error('Error fetching stats:', err)
    }
  }

  const handleLogout = () => {
    logout()
    showToast('Erfolgreich abgemeldet', 'success')
  }

  // Navigation structure with section dividers
  const navItems = [
    {
      icon: LayoutDashboard,
      label: 'Dashboard',
      href: '/admin',
      exact: true
    },
    { divider: true, label: 'Inhalte' },
    {
      icon: FileText,
      label: 'Angebote',
      href: '/admin/services'
    },
    {
      icon: Calendar,
      label: 'Veranstaltungen',
      href: '/admin/events'
    },
    {
      icon: BookOpen,
      label: 'Blog',
      href: '/admin/blog'
    },
    {
      icon: Quote,
      label: 'Referenzen',
      href: '/admin/testimonials'
    },
    {
      icon: ImageIcon,
      label: 'Galerie',
      href: '/admin/gallery'
    },
    { divider: true, label: 'Website' },
    {
      icon: Layout,
      label: 'Seitenaufbau',
      href: '/admin/page-builder'
    },
    {
      icon: Type,
      label: 'Website-Texte',
      href: '/admin/site-content'
    },
    { divider: true, label: 'Kommunikation' },
    {
      icon: MessageSquare,
      label: 'Kontaktanfragen',
      href: '/admin/contacts',
      badge: stats.contacts > 0 ? stats.contacts : undefined
    },
    {
      icon: Users,
      label: 'Buchungen',
      href: '/admin/bookings',
      badge: stats.bookings > 0 ? stats.bookings : undefined
    },
    {
      icon: Mail,
      label: 'Newsletter',
      href: '/admin/newsletter'
    },
    { divider: true, label: 'Tools' },
    {
      icon: Sparkles,
      label: 'KI-Werkzeuge',
      href: '/admin/ai-tools'
    },
    {
      icon: Bot,
      label: 'KI-Einstellungen',
      href: '/admin/ai-settings'
    },
    {
      icon: Settings,
      label: 'Einstellungen',
      href: '/admin/settings'
    }
  ]

  const isActive = (href: string, exact?: boolean) => {
    if (exact) {
      return route.path === href
    }
    return route.path.startsWith(href) && href !== '/admin'
  }

  return (
    <div className="admin-layout">
      {/* Mobile Overlay */}
      {sidebarOpen && (
        <div
          className="fixed inset-0 bg-black/50 z-30 lg:hidden"
          onClick={() => setSidebarOpen(false)}
        />
      )}

      {/* Sidebar */}
      <aside className={`admin-sidebar ${sidebarOpen ? 'open' : ''}`}>
        {/* Sidebar Header */}
        <div className="admin-sidebar-header">
          <div className="flex items-center justify-between">
            <Link href="/admin" className="flex items-center gap-3">
              <img
                src="/images/logo.png"
                alt="Logo"
                className="h-10 w-auto"
              />
            </Link>
            <button
              className="lg:hidden p-2 rounded-md hover:bg-[var(--color-surface-secondary)]"
              onClick={() => setSidebarOpen(false)}
            >
              <X className="w-5 h-5" />
            </button>
          </div>
          <p className="mt-2 text-sm text-[var(--color-text-secondary)]">Admin Dashboard</p>
        </div>

        {/* Navigation */}
        <nav className="admin-sidebar-nav">
          {navItems.map((item, index) => {
            if ('divider' in item && item.divider) {
              return (
                <div key={index} className="px-6 py-3">
                  <span className="text-xs font-semibold uppercase tracking-wider text-[var(--color-text-light)]">
                    {item.label}
                  </span>
                </div>
              )
            }

            const Icon = item.icon!
            const active = isActive(item.href!, item.exact)

            return (
              <Link
                key={item.href}
                href={item.href!}
                className={`admin-sidebar-nav-item ${active ? 'active' : ''}`}
                onClick={() => setSidebarOpen(false)}
              >
                <Icon className="icon" />
                <span>{item.label}</span>
                {item.badge && (
                  <span className="badge">{item.badge}</span>
                )}
              </Link>
            )
          })}
        </nav>

        {/* Sidebar Footer */}
        <div className="admin-sidebar-footer">
          <Link
            href="/"
            className="flex items-center gap-2 text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)] mb-3"
          >
            <ExternalLink className="w-4 h-4" />
            Website ansehen
          </Link>
          <button
            onClick={handleLogout}
            className="flex items-center gap-2 text-sm text-[var(--color-text-secondary)] hover:text-red-500 w-full"
          >
            <LogOut className="w-4 h-4" />
            Abmelden
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <div className="admin-main">
        {/* Header */}
        <header className="admin-header">
          <div className="flex items-center gap-4">
            <button
              className="lg:hidden p-2 rounded-md hover:bg-[var(--color-surface-secondary)]"
              onClick={() => setSidebarOpen(true)}
            >
              <Menu className="w-6 h-6" />
            </button>
            <h1 className="text-xl font-semibold text-[var(--color-text-primary)]">
              {title}
            </h1>
          </div>

          <div className="flex items-center gap-3">
            {/* Theme Toggle */}
            <button
              onClick={toggleTheme}
              className="p-2 rounded-md hover:bg-[var(--color-surface-secondary)] text-[var(--color-text-secondary)]"
              title={theme === 'dark' ? 'Hell-Modus' : 'Dunkel-Modus'}
            >
              {theme === 'dark' ? <Sun className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
            </button>

            {/* Actions slot */}
            {actions}
          </div>
        </header>

        {/* Page Content */}
        <main className="admin-content">
          {children}
        </main>
      </div>
    </div>
  )
}
```

---

## AdminDashboard.tsx (Complete Implementation)

```tsx
import { useState, useEffect } from 'react'
import { useToast } from '../../contexts'
import { Link } from '../../lib/router'
import { supabase } from '../../lib/supabase'
import { AdminLayout } from './AdminLayout'
import { Spinner } from '../../components/ui'
import {
  FileText,
  Calendar,
  MessageSquare,
  Mail,
  Users,
  BookOpen,
  Quote,
  TrendingUp,
  Clock,
  CheckCircle
} from 'lucide-react'

interface Stats {
  services: number
  events: number
  blogPosts: number
  testimonials: number
  contacts: number
  bookings: number
  subscribers: number
  pendingBookings: number
  newContacts: number
}

interface RecentActivity {
  type: 'contact' | 'booking' | 'subscriber'
  title: string
  date: string
  status: string
}

export function AdminDashboard() {
  const { showToast } = useToast()
  const [stats, setStats] = useState<Stats | null>(null)
  const [recentActivity, setRecentActivity] = useState<RecentActivity[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    async function fetchData() {
      try {
        // Parallel fetch all counts
        const [services, events, blogPosts, testimonials, contacts, bookings, subscribers, pendingBookings, newContacts] = await Promise.all([
          supabase.from('services').select('id', { count: 'exact', head: true }),
          supabase.from('events').select('id', { count: 'exact', head: true }),
          supabase.from('blog_posts').select('id', { count: 'exact', head: true }),
          supabase.from('testimonials').select('id', { count: 'exact', head: true }),
          supabase.from('contact_submissions').select('id', { count: 'exact', head: true }),
          supabase.from('bookings').select('id', { count: 'exact', head: true }),
          supabase.from('newsletter_subscribers').select('id', { count: 'exact', head: true }).eq('is_active', true),
          supabase.from('bookings').select('id', { count: 'exact', head: true }).eq('status', 'ausstehend'),
          supabase.from('contact_submissions').select('id', { count: 'exact', head: true }).eq('status', 'neu')
        ])

        setStats({
          services: services.count || 0,
          events: events.count || 0,
          blogPosts: blogPosts.count || 0,
          testimonials: testimonials.count || 0,
          contacts: contacts.count || 0,
          bookings: bookings.count || 0,
          subscribers: subscribers.count || 0,
          pendingBookings: pendingBookings.count || 0,
          newContacts: newContacts.count || 0
        })

        // Fetch recent activity
        const [recentContacts, recentBookings] = await Promise.all([
          supabase
            .from('contact_submissions')
            .select('name, created_at, status')
            .order('created_at', { ascending: false })
            .limit(3),
          supabase
            .from('bookings')
            .select('first_name, last_name, created_at, status')
            .order('created_at', { ascending: false })
            .limit(3)
        ])

        const activity: RecentActivity[] = []

        recentContacts.data?.forEach(c => {
          activity.push({
            type: 'contact',
            title: `Kontaktanfrage von ${c.name}`,
            date: new Date(c.created_at).toLocaleDateString('de-DE'),
            status: c.status
          })
        })

        recentBookings.data?.forEach(b => {
          activity.push({
            type: 'booking',
            title: `Buchung von ${b.first_name} ${b.last_name}`,
            date: new Date(b.created_at).toLocaleDateString('de-DE'),
            status: b.status
          })
        })

        // Sort by date, take first 5
        activity.sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime())
        setRecentActivity(activity.slice(0, 5))

      } catch (err) {
        console.error('Error fetching stats:', err)
        showToast('Fehler beim Laden der Statistiken', 'error')
      } finally {
        setLoading(false)
      }
    }

    fetchData()
  }, [showToast])

  // Quick action links
  const quickLinks = [
    { icon: FileText, label: 'Neues Angebot', href: '/admin/services', color: 'text-blue-500' },
    { icon: Calendar, label: 'Neue Veranstaltung', href: '/admin/events', color: 'text-purple-500' },
    { icon: BookOpen, label: 'Neuer Blogbeitrag', href: '/admin/blog', color: 'text-green-500' }
  ]

  // Status badge styling
  const statusBadge = (status: string) => {
    const styles: Record<string, string> = {
      'neu': 'admin-badge-warning',
      'ausstehend': 'admin-badge-warning',
      'gelesen': 'admin-badge-info',
      'bestaetigt': 'admin-badge-success',
      'beantwortet': 'admin-badge-success',
      'archiviert': 'admin-badge-neutral',
      'storniert': 'admin-badge-error'
    }
    return styles[status] || 'admin-badge-neutral'
  }

  return (
    <AdminLayout title="Dashboard">
      {loading ? (
        <div className="flex justify-center py-12">
          <Spinner size="lg" />
        </div>
      ) : (
        <div className="space-y-8">
          {/* Alert Cards - Show when there are new contacts or pending bookings */}
          {(stats?.newContacts || stats?.pendingBookings) ? (
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {stats?.newContacts !== undefined && stats.newContacts > 0 && (
                <Link href="/admin/contacts">
                  <div className="admin-stat-card highlight cursor-pointer hover:shadow-lg transition-shadow">
                    <div className="flex items-center gap-4">
                      <div className="w-12 h-12 rounded-xl bg-[var(--color-accent)] flex items-center justify-center">
                        <MessageSquare className="w-6 h-6 text-white" />
                      </div>
                      <div>
                        <p className="admin-stat-label">Neue Kontaktanfragen</p>
                        <p className="admin-stat-value">{stats.newContacts}</p>
                      </div>
                    </div>
                  </div>
                </Link>
              )}
              {stats?.pendingBookings !== undefined && stats.pendingBookings > 0 && (
                <Link href="/admin/bookings">
                  <div className="admin-stat-card highlight cursor-pointer hover:shadow-lg transition-shadow">
                    <div className="flex items-center gap-4">
                      <div className="w-12 h-12 rounded-xl bg-[var(--color-accent)] flex items-center justify-center">
                        <Users className="w-6 h-6 text-white" />
                      </div>
                      <div>
                        <p className="admin-stat-label">Ausstehende Buchungen</p>
                        <p className="admin-stat-value">{stats.pendingBookings}</p>
                      </div>
                    </div>
                  </div>
                </Link>
              )}
            </div>
          ) : null}

          {/* Stats Grid - 7 columns on desktop */}
          <div>
            <h2 className="text-lg font-semibold text-[var(--color-text-primary)] mb-4 flex items-center gap-2">
              <TrendingUp className="w-5 h-5 text-[var(--color-accent)]" />
              Übersicht
            </h2>
            <div className="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-4">
              <Link href="/admin/services">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <FileText className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Angebote</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.services || 0}</p>
                </div>
              </Link>

              <Link href="/admin/events">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <Calendar className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Veranstaltungen</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.events || 0}</p>
                </div>
              </Link>

              <Link href="/admin/blog">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <BookOpen className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Blogbeiträge</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.blogPosts || 0}</p>
                </div>
              </Link>

              <Link href="/admin/testimonials">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <Quote className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Referenzen</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.testimonials || 0}</p>
                </div>
              </Link>

              <Link href="/admin/contacts">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <MessageSquare className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Kontakte</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.contacts || 0}</p>
                </div>
              </Link>

              <Link href="/admin/bookings">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <Users className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Buchungen</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.bookings || 0}</p>
                </div>
              </Link>

              <Link href="/admin/newsletter">
                <div className="admin-stat-card cursor-pointer hover:shadow-md transition-shadow">
                  <div className="flex items-center gap-3 mb-2">
                    <Mail className="w-5 h-5 text-[var(--color-accent)]" />
                    <p className="admin-stat-label">Abonnenten</p>
                  </div>
                  <p className="text-2xl font-bold text-[var(--color-text-primary)]">{stats?.subscribers || 0}</p>
                </div>
              </Link>
            </div>
          </div>

          {/* Quick Actions & Recent Activity */}
          <div className="grid md:grid-cols-2 gap-6">
            {/* Quick Actions */}
            <div className="admin-card">
              <div className="admin-card-header">
                <h3 className="admin-card-title flex items-center gap-2">
                  <CheckCircle className="w-5 h-5 text-[var(--color-accent)]" />
                  Schnellzugriff
                </h3>
              </div>
              <div className="space-y-3">
                {quickLinks.map((link) => (
                  <Link key={link.href} href={link.href}>
                    <div className="flex items-center gap-3 p-3 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors cursor-pointer">
                      <div className={`w-10 h-10 rounded-lg bg-[var(--color-surface-secondary)] flex items-center justify-center ${link.color}`}>
                        <link.icon className="w-5 h-5" />
                      </div>
                      <span className="font-medium text-[var(--color-text-primary)]">{link.label}</span>
                    </div>
                  </Link>
                ))}
              </div>
            </div>

            {/* Recent Activity */}
            <div className="admin-card">
              <div className="admin-card-header">
                <h3 className="admin-card-title flex items-center gap-2">
                  <Clock className="w-5 h-5 text-[var(--color-accent)]" />
                  Letzte Aktivitäten
                </h3>
              </div>
              {recentActivity.length === 0 ? (
                <p className="text-[var(--color-text-secondary)] text-sm py-4">
                  Noch keine Aktivitäten vorhanden.
                </p>
              ) : (
                <div className="space-y-3">
                  {recentActivity.map((activity, index) => (
                    <div key={index} className="flex items-center justify-between p-3 rounded-lg bg-[var(--color-surface-secondary)]">
                      <div>
                        <p className="text-sm font-medium text-[var(--color-text-primary)]">{activity.title}</p>
                        <p className="text-xs text-[var(--color-text-secondary)]">{activity.date}</p>
                      </div>
                      <span className={`admin-badge ${statusBadge(activity.status)}`}>
                        {activity.status}
                      </span>
                    </div>
                  ))}
                </div>
              )}
            </div>
          </div>
        </div>
      )}
    </AdminLayout>
  )
}
```

---

## AdminAISettings.tsx (AI Model Configuration)

This page allows configuring:
1. **Chat Model** - Select from all OpenRouter models (default: `anthropic/claude-haiku-4.5`)
2. **Chatbot Settings** - Enable/disable, system prompt configuration
3. **Image Model** - Choose between Replicate or fal.ai for nano-banana-pro

### Default AI Settings Structure

```typescript
interface AISettings {
  chat_model: {
    model_id: string      // 'anthropic/claude-haiku-4.5'
    model_name: string    // 'Claude Haiku 4.5'
    provider: string      // 'Anthropic'
  }
  image_model: {
    provider: 'replicate' | 'fal'
    model_id: string      // 'google/nano-banana-pro' or 'fal-ai/nano-banana-pro'
    model_name: string    // 'Nano Banana Pro'
    owner: string         // 'google' or 'fal-ai'
  }
}
```

### Default Chatbot System Prompt

```typescript
const DEFAULT_SYSTEM_PROMPT = `Du bist der virtuelle Assistent von [CLIENT_NAME], einer erfahrenen systemischen Coach und Beraterin.

## Über [CLIENT_NAME]
[CLIENT_NAME] begleitet Menschen und Organisationen auf ihrem Weg zu mehr Authentizität, Klarheit und Wirksamkeit.

## Angebote
1. **Einzelcoaching**: Persönliche Begleitung für Führungskräfte
2. **Organisationsberatung**: Unterstützung für Teams und Unternehmen
3. **Seminare & Workshops**: Gruppenformate zu Führung, Kommunikation

## Deine Aufgaben als Assistent
- Beantworte Fragen zu Angeboten, Methoden und Arbeitsweise
- Hilf Besuchern herauszufinden, welches Angebot passt
- Ermutige zu kostenlosem Erstgespräch
- Leite bei konkreten Anfragen an /kontakt weiter

## Kommunikationsstil
- Warmherzig, authentisch und professionell
- Verwende "du" als Anrede
- Antworte auf Deutsch (oder Englisch wenn angefragt)
- Halte Antworten prägnant (2-4 kurze Absätze)

## Wichtige Hinweise
- Keine konkreten Preise nennen
- Keine verbindlichen Terminzusagen
- Bei Krisen auf professionelle Hilfe verweisen`
```

### Popular Chat Models (OpenRouter)

```typescript
const POPULAR_CHAT_MODELS = [
  'anthropic/claude-haiku-4.5',      // DEFAULT - Fast, affordable
  'anthropic/claude-sonnet-4',       // Best quality
  'anthropic/claude-opus-4',         // Most capable
  'openai/gpt-4.1-mini',             // OpenAI alternative for extraction
  'openai/gpt-4o',
  'openai/gpt-4o-mini',
  'google/gemini-pro-1.5',
  'google/gemini-flash-1.5',
  'meta-llama/llama-3.1-70b-instruct'
]
```

### Image Providers Configuration

```typescript
const IMAGE_PROVIDERS = [
  {
    id: 'replicate',
    name: 'Replicate',
    modelId: 'google/nano-banana-pro',
    description: 'Replicate API - gut für längere Generierungen'
  },
  {
    id: 'fal',
    name: 'fal.ai',
    modelId: 'fal-ai/nano-banana-pro',
    description: 'fal.ai API - schnelle Generierung'
  }
]
```

---

## Edge Functions

### Chat Function (OpenRouter)

**File**: `supabase/functions/chat/index.ts`

```typescript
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
  messages?: ChatMessage[]  // Direct messages array for admin tools
}

interface ChatModelSetting {
  model_id: string
  model_name: string
  provider: string
}

Deno.serve(async (req: Request) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const OPENROUTER_API_KEY = Deno.env.get('OPENROUTER_API_KEY')
    if (!OPENROUTER_API_KEY) {
      throw new Error('OPENROUTER_API_KEY not configured')
    }

    // Create Supabase client to fetch settings
    const supabaseUrl = Deno.env.get('SUPABASE_URL')!
    const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    const supabase = createClient(supabaseUrl, supabaseServiceKey)

    // Fetch chat model and system prompt from database
    const [modelResult, settingsResult] = await Promise.all([
      supabase.from('ai_settings').select('value').eq('key', 'chat_model').single(),
      supabase.from('admin_settings').select('chatbot_system_prompt').single()
    ])

    const chatModelSetting = modelResult.data?.value as ChatModelSetting | null
    const modelId = chatModelSetting?.model_id || 'anthropic/claude-haiku-4.5'
    const systemPrompt = settingsResult.data?.chatbot_system_prompt || 'Du bist ein hilfreicher Assistent.'

    console.log('Using chat model:', modelId)

    const body: ChatRequest = await req.json()
    const { message, history = [], language = 'de', stream = false, messages: directMessages } = body

    // Build messages array - support both formats
    let messages: ChatMessage[]

    if (directMessages && directMessages.length > 0) {
      // Admin tools format: direct messages array
      messages = directMessages
    } else if (message) {
      // Chatbot format: message + history
      messages = [
        { role: 'system', content: systemPrompt },
        ...history,
        { role: 'user', content: message }
      ]
    } else {
      throw new Error('Message or messages array is required')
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

    if (!response.ok) {
      const errorText = await response.text()
      console.error('OpenRouter API error:', errorText)
      throw new Error(`OpenRouter API error: ${response.status}`)
    }

    // Handle streaming response
    if (stream) {
      return new Response(response.body, {
        headers: {
          ...corsHeaders,
          'Content-Type': 'text/event-stream',
          'Cache-Control': 'no-cache',
          'Connection': 'keep-alive'
        }
      })
    }

    // Handle non-streaming response
    const data = await response.json()
    const assistantMessage = data.choices?.[0]?.message?.content || ''

    return new Response(
      JSON.stringify({
        success: true,
        message: assistantMessage,
        response: assistantMessage,
        model: modelId
      }),
      {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        status: 200
      }
    )

  } catch (error) {
    console.error('Error in chat function:', error)
    return new Response(
      JSON.stringify({
        success: false,
        error: error instanceof Error ? error.message : 'Unknown error occurred'
      }),
      {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        status: 500
      }
    )
  }
})
```

### Image Generation Function (Replicate/fal.ai)

**File**: `supabase/functions/generate-image-replicate/index.ts`

```typescript
import "jsr:@supabase/functions-js/edge-runtime.d.ts"
import { createClient } from "jsr:@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

interface GenerateImageRequest {
  prompt: string
  referenceImages?: string[]
  resolution?: '1K' | '2K' | '4K'
  aspectRatio?: string
  outputFormat?: 'jpg' | 'png'
  style?: string
}

interface ImageModelSetting {
  provider: 'replicate' | 'fal'
  model_id: string
  model_name: string
  owner: string
}

// Generate with Replicate API
async function generateWithReplicate(
  prompt: string,
  resolution: string,
  aspectRatio: string,
  outputFormat: string,
  referenceImages: string[],
  modelId: string
): Promise<{ imageUrl: string; requestId: string }> {
  const REPLICATE_API_TOKEN = Deno.env.get('REPLICATE_API_TOKEN')
  if (!REPLICATE_API_TOKEN) {
    throw new Error('REPLICATE_API_TOKEN not configured')
  }

  const input: Record<string, unknown> = {
    prompt,
    resolution,
    aspect_ratio: aspectRatio,
    output_format: outputFormat,
    safety_filter_level: 'block_only_high'
  }

  if (referenceImages.length > 0) {
    input.image_input = referenceImages.slice(0, 14)
  }

  const createResponse = await fetch(`https://api.replicate.com/v1/models/${modelId}/predictions`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${REPLICATE_API_TOKEN}`,
      'Content-Type': 'application/json',
      'Prefer': 'wait'
    },
    body: JSON.stringify({ input })
  })

  if (!createResponse.ok) {
    throw new Error(`Failed to create prediction: ${createResponse.status}`)
  }

  let prediction = await createResponse.json()

  // Poll if still processing
  const maxPollTime = 90000
  const pollStart = Date.now()

  while (prediction.status === 'starting' || prediction.status === 'processing') {
    if (Date.now() - pollStart > maxPollTime) break
    await new Promise(resolve => setTimeout(resolve, 3000))

    const pollResponse = await fetch(`https://api.replicate.com/v1/predictions/${prediction.id}`, {
      headers: { 'Authorization': `Bearer ${REPLICATE_API_TOKEN}` }
    })
    if (pollResponse.ok) {
      prediction = await pollResponse.json()
    }
  }

  if (prediction.status !== 'succeeded') {
    throw new Error('Image generation failed or timed out')
  }

  const imageUrl = Array.isArray(prediction.output) ? prediction.output[0] : prediction.output
  return { imageUrl, requestId: prediction.id }
}

// Generate with fal.ai API
async function generateWithFal(
  prompt: string,
  resolution: string,
  aspectRatio: string,
  outputFormat: string,
  referenceImages: string[]
): Promise<{ imageUrl: string; requestId: string }> {
  const FAL_KEY = Deno.env.get('FAL_KEY')
  if (!FAL_KEY) {
    throw new Error('FAL_KEY not configured')
  }

  const hasReferenceImages = referenceImages.length > 0
  const endpoint = hasReferenceImages ? 'fal-ai/nano-banana-pro/edit' : 'fal-ai/nano-banana-pro'

  const input: Record<string, unknown> = {
    prompt,
    num_images: 1,
    output_format: outputFormat === 'jpg' ? 'jpeg' : outputFormat,
    resolution,
    limit_generations: true
  }

  if (hasReferenceImages) {
    input.image_urls = referenceImages
    input.aspect_ratio = 'auto'
  } else {
    input.aspect_ratio = aspectRatio
  }

  const response = await fetch(`https://queue.fal.run/${endpoint}`, {
    method: 'POST',
    headers: {
      'Authorization': `Key ${FAL_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(input)
  })

  if (!response.ok) {
    throw new Error(`Failed to create fal.ai generation: ${response.status}`)
  }

  const queueResponse = await response.json()
  const requestId = queueResponse.request_id

  // Poll for result
  const maxPollTime = 120000
  const pollStart = Date.now()

  while (Date.now() - pollStart < maxPollTime) {
    await new Promise(resolve => setTimeout(resolve, 2000))

    const statusResponse = await fetch(
      `https://queue.fal.run/${endpoint}/requests/${requestId}/status`,
      { headers: { 'Authorization': `Key ${FAL_KEY}` } }
    )

    if (!statusResponse.ok) continue

    const status = await statusResponse.json()

    if (status.status === 'COMPLETED') {
      const resultResponse = await fetch(
        `https://queue.fal.run/${endpoint}/requests/${requestId}`,
        { headers: { 'Authorization': `Key ${FAL_KEY}` } }
      )
      const result = await resultResponse.json()
      return { imageUrl: result.images[0].url, requestId }
    }

    if (status.status === 'FAILED') {
      throw new Error('fal.ai generation failed')
    }
  }

  throw new Error('fal.ai generation timed out')
}

Deno.serve(async (req: Request) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabaseUrl = Deno.env.get('SUPABASE_URL')!
    const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    const supabase = createClient(supabaseUrl, supabaseServiceKey)

    // Fetch image model setting from database
    const { data: settingData } = await supabase
      .from('ai_settings')
      .select('value')
      .eq('key', 'image_model')
      .single()

    const imageModelSetting = settingData?.value as ImageModelSetting | null
    const provider = imageModelSetting?.provider || 'replicate'
    const modelId = imageModelSetting?.model_id || 'google/nano-banana-pro'

    const body: GenerateImageRequest = await req.json()
    const {
      prompt,
      referenceImages = [],
      resolution = '2K',
      aspectRatio = '1:1',
      outputFormat = 'jpg',
      style = ''
    } = body

    if (!prompt) {
      throw new Error('Prompt is required')
    }

    const enhancedPrompt = style ? `${prompt}. Style: ${style}` : prompt

    // Generate based on provider
    let imageUrl: string
    let requestId: string

    if (provider === 'fal') {
      const result = await generateWithFal(enhancedPrompt, resolution, aspectRatio, outputFormat, referenceImages)
      imageUrl = result.imageUrl
      requestId = result.requestId
    } else {
      const result = await generateWithReplicate(enhancedPrompt, resolution, aspectRatio, outputFormat, referenceImages, modelId)
      imageUrl = result.imageUrl
      requestId = result.requestId
    }

    // Download and save to Supabase Storage
    const imageResponse = await fetch(imageUrl)
    const imageBlob = await imageResponse.blob()

    const fileName = `ai-${Date.now()}-${requestId.slice(0, 8)}.jpg`
    await supabase.storage.from('gallery').upload(fileName, imageBlob, { contentType: 'image/jpeg' })

    const { data: urlData } = supabase.storage.from('gallery').getPublicUrl(fileName)
    const publicUrl = urlData.publicUrl

    // Save to gallery_images table
    const { data: galleryImage } = await supabase
      .from('gallery_images')
      .insert({
        src: publicUrl,
        alt_de: prompt.substring(0, 100),
        alt_en: prompt.substring(0, 100),
        is_ai_generated: true,
        ai_prompt: prompt,
        tags: ['ai-generated'],
        is_active: true
      })
      .select()
      .single()

    return new Response(
      JSON.stringify({
        success: true,
        imageUrl: publicUrl,
        predictionId: requestId,
        saved: true,
        galleryImage,
        provider
      }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' }, status: 200 }
    )

  } catch (error) {
    return new Response(
      JSON.stringify({
        success: false,
        error: error instanceof Error ? error.message : 'Unknown error'
      }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' }, status: 500 }
    )
  }
})
```

---

## Environment Variables (Supabase Edge Functions)

```bash
# Required for Chat (OpenRouter)
OPENROUTER_API_KEY=sk-or-...

# Required for Image Generation (choose one or both)
REPLICATE_API_TOKEN=r8_...
FAL_KEY=...

# Supabase (automatically set)
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Optional
SITE_URL=https://your-site.com
```

### Setting Secrets via CLI

```bash
supabase secrets set OPENROUTER_API_KEY=sk-or-xxx
supabase secrets set REPLICATE_API_TOKEN=r8_xxx
supabase secrets set FAL_KEY=xxx
```

---

## Database Tables for AI Settings

### ai_settings Table

```sql
CREATE TABLE ai_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key TEXT UNIQUE NOT NULL,
  value JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Default entries
INSERT INTO ai_settings (key, value) VALUES
('chat_model', '{
  "model_id": "anthropic/claude-haiku-4.5",
  "model_name": "Claude Haiku 4.5",
  "provider": "Anthropic"
}'::jsonb),
('image_model', '{
  "provider": "replicate",
  "model_id": "google/nano-banana-pro",
  "model_name": "Nano Banana Pro",
  "owner": "google"
}'::jsonb);
```

### admin_settings (Chatbot Fields)

```sql
-- Add chatbot fields to admin_settings
ALTER TABLE admin_settings ADD COLUMN IF NOT EXISTS chatbot_enabled BOOLEAN DEFAULT false;
ALTER TABLE admin_settings ADD COLUMN IF NOT EXISTS chatbot_system_prompt TEXT;
```

---

## Admin CRUD Pattern

All admin pages follow this consistent pattern:

```tsx
function AdminCRUD() {
  const [items, setItems] = useState([])
  const [editingItem, setEditingItem] = useState(null)
  const [isFormOpen, setIsFormOpen] = useState(false)
  const [loading, setLoading] = useState(true)
  const [searchTerm, setSearchTerm] = useState('')
  const { showToast } = useToast()

  // Fetch
  useEffect(() => {
    fetchItems()
  }, [])

  async function fetchItems() {
    setLoading(true)
    const { data, error } = await supabase
      .from('table_name')
      .select('*')
      .order('created_at', { ascending: false })

    if (error) {
      showToast('Fehler beim Laden', 'error')
    } else {
      setItems(data || [])
    }
    setLoading(false)
  }

  // Create/Update
  async function handleSave(formData) {
    try {
      if (editingItem) {
        const { error } = await supabase
          .from('table_name')
          .update(formData)
          .eq('id', editingItem.id)
        if (error) throw error
        showToast('Erfolgreich aktualisiert', 'success')
      } else {
        const { error } = await supabase
          .from('table_name')
          .insert(formData)
        if (error) throw error
        showToast('Erfolgreich erstellt', 'success')
      }
      fetchItems()
      setIsFormOpen(false)
      setEditingItem(null)
    } catch (err) {
      showToast('Fehler beim Speichern', 'error')
    }
  }

  // Delete
  async function handleDelete(id) {
    if (!confirm('Wirklich löschen?')) return

    const { error } = await supabase
      .from('table_name')
      .delete()
      .eq('id', id)

    if (error) {
      showToast('Fehler beim Löschen', 'error')
    } else {
      showToast('Erfolgreich gelöscht', 'success')
      fetchItems()
    }
  }

  // Toggle active status
  async function toggleActive(id, currentState) {
    await supabase
      .from('table_name')
      .update({ is_active: !currentState })
      .eq('id', id)
    fetchItems()
  }

  // Filter items
  const filteredItems = items.filter(item =>
    item.title_de?.toLowerCase().includes(searchTerm.toLowerCase()) ||
    item.title_en?.toLowerCase().includes(searchTerm.toLowerCase())
  )

  return (
    <AdminLayout title="Page Title" actions={<Button>+ Neu</Button>}>
      {/* Toolbar with search */}
      <div className="admin-toolbar">
        <div className="admin-search">
          <Search className="icon" />
          <input
            className="admin-input"
            placeholder="Suchen..."
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
          />
        </div>
        <Button onClick={() => setIsFormOpen(true)}>
          <Plus className="w-4 h-4" />
          Neu erstellen
        </Button>
      </div>

      {/* Content */}
      {loading ? (
        <Spinner />
      ) : filteredItems.length === 0 ? (
        <EmptyState />
      ) : (
        <div className="space-y-3">
          {filteredItems.map(item => (
            <ItemCard
              key={item.id}
              item={item}
              onEdit={() => {
                setEditingItem(item)
                setIsFormOpen(true)
              }}
              onDelete={() => handleDelete(item.id)}
              onToggle={() => toggleActive(item.id, item.is_active)}
            />
          ))}
        </div>
      )}

      {/* Form Modal */}
      <Modal
        isOpen={isFormOpen}
        onClose={() => {
          setIsFormOpen(false)
          setEditingItem(null)
        }}
        title={editingItem ? 'Bearbeiten' : 'Neu erstellen'}
      >
        <ItemForm
          initial={editingItem}
          onSave={handleSave}
          onCancel={() => setIsFormOpen(false)}
        />
      </Modal>
    </AdminLayout>
  )
}
```

---

## Status Workflows

### Contact Submissions

```typescript
type ContactStatus = 'neu' | 'gelesen' | 'beantwortet' | 'archiviert'

// Status flow: neu -> gelesen -> beantwortet -> archiviert
```

### Bookings

```typescript
type BookingStatus = 'ausstehend' | 'bestaetigt' | 'storniert'

// Status flow: ausstehend -> bestaetigt OR storniert
```

### Status Badge Styling

```typescript
const statusBadge = (status: string) => {
  const styles: Record<string, string> = {
    'neu': 'admin-badge-warning',
    'ausstehend': 'admin-badge-warning',
    'gelesen': 'admin-badge-info',
    'bestaetigt': 'admin-badge-success',
    'beantwortet': 'admin-badge-success',
    'archiviert': 'admin-badge-neutral',
    'storniert': 'admin-badge-error'
  }
  return styles[status] || 'admin-badge-neutral'
}
```

---

## Theme Presets (AdminSettings)

```typescript
const themePresets = [
  {
    name: 'Warm Sand & Teal (Standard)',
    preset_name: 'Warm Sand & Teal',
    primary_color: '#4A4239',
    accent_color: '#2D9596',
    secondary_color: '#D4C4A8',
    bg_light: '#FAF7F2'
  },
  {
    name: 'Ocean Blue',
    preset_name: 'Ocean Blue',
    primary_color: '#1E3A5F',
    accent_color: '#2563EB',
    secondary_color: '#E8EDF2',
    bg_light: '#FAFBFD'
  },
  {
    name: 'Warm Earth (Terracotta)',
    preset_name: 'Warm Earth',
    primary_color: '#5C4A3D',
    accent_color: '#B87333',
    secondary_color: '#C4A77D',
    bg_light: '#FAF7F2'
  },
  {
    name: 'Nature Green',
    preset_name: 'Nature Green',
    primary_color: '#2D4A3D',
    accent_color: '#2D9569',
    secondary_color: '#D4E0D8',
    bg_light: '#F7FAF8'
  },
  {
    name: 'Elegant Purple',
    preset_name: 'Elegant Purple',
    primary_color: '#4A3D5C',
    accent_color: '#7B5CA8',
    secondary_color: '#E0D4E8',
    bg_light: '#FAF7FC'
  },
  {
    name: 'Soft Rose',
    preset_name: 'Soft Rose',
    primary_color: '#5C4A4D',
    accent_color: '#C87B8A',
    secondary_color: '#E8D4D8',
    bg_light: '#FCF7F8'
  }
]
```

---

## ImagePickerModal Component

Shared modal for selecting images across all admin forms:

```tsx
function ImagePickerModal({ isOpen, onClose, onSelect, title }) {
  const { images, refreshImages } = useImages()
  const [searchTerm, setSearchTerm] = useState('')
  const [selectedCategory, setSelectedCategory] = useState('all')
  const [uploading, setUploading] = useState(false)
  const fileInputRef = useRef(null)

  const filteredImages = images.filter(img => {
    const matchesSearch =
      img.alt_de?.toLowerCase().includes(searchTerm.toLowerCase()) ||
      img.alt_en?.toLowerCase().includes(searchTerm.toLowerCase())
    const matchesCategory =
      selectedCategory === 'all' || img.category === selectedCategory
    return matchesSearch && matchesCategory
  })

  async function handleUpload(e) {
    const file = e.target.files?.[0]
    if (!file) return

    setUploading(true)
    try {
      const fileName = `uploads/${Date.now()}-${file.name}`
      await supabase.storage.from('gallery').upload(fileName, file)

      const { data: { publicUrl } } = supabase.storage
        .from('gallery')
        .getPublicUrl(fileName)

      const { data: imageRecord } = await supabase
        .from('gallery_images')
        .insert({
          src: publicUrl,
          alt_de: file.name,
          alt_en: file.name
        })
        .select()
        .single()

      await refreshImages()
      onSelect(imageRecord)
    } catch (err) {
      console.error('Upload failed:', err)
    } finally {
      setUploading(false)
    }
  }

  return (
    <Modal isOpen={isOpen} onClose={onClose} title={title} size="xl">
      {/* Toolbar */}
      <div className="flex flex-wrap gap-3 mb-4">
        <input
          className="admin-input flex-1 min-w-[200px]"
          placeholder="Suchen..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
        />
        <select
          className="admin-input admin-select w-auto"
          value={selectedCategory}
          onChange={(e) => setSelectedCategory(e.target.value)}
        >
          <option value="all">Alle</option>
          <option value="hero">Hero</option>
          <option value="about">Über</option>
          <option value="services">Angebote</option>
        </select>
        <Button onClick={() => fileInputRef.current?.click()} disabled={uploading}>
          {uploading ? <Spinner size="sm" /> : <Upload className="w-4 h-4" />}
          Hochladen
        </Button>
        <input
          ref={fileInputRef}
          type="file"
          accept="image/*"
          className="hidden"
          onChange={handleUpload}
        />
      </div>

      {/* Image Grid */}
      <div className="grid grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3 max-h-[60vh] overflow-y-auto">
        {filteredImages.map(image => (
          <button
            key={image.id}
            onClick={() => onSelect(image)}
            className="relative aspect-square rounded-lg overflow-hidden border-2 border-transparent hover:border-accent"
          >
            <img
              src={image.src}
              alt={image.alt_de}
              className="w-full h-full object-cover"
            />
            {image.is_ai_generated && (
              <span className="absolute top-1 right-1 bg-accent text-white text-xs px-1.5 py-0.5 rounded">
                AI
              </span>
            )}
          </button>
        ))}
      </div>
    </Modal>
  )
}
```

---

## Quick Setup Checklist

1. **Set Environment Variables** in Supabase Edge Functions:
   - `OPENROUTER_API_KEY` for chat
   - `REPLICATE_API_TOKEN` or `FAL_KEY` for images

2. **Run Database Migrations** for `ai_settings` table

3. **Deploy Edge Functions**:
   ```bash
   supabase functions deploy chat
   supabase functions deploy generate-image-replicate
   ```

4. **Configure Admin Password** in `admin_settings` table

5. **Test AI Features**:
   - Go to `/admin/ai-settings` and verify model selection
   - Go to `/admin/ai-tools` and test content/image generation
   - Enable chatbot and test on public site

---

*Admin Blueprint v2.0 - Complete admin system reference*
