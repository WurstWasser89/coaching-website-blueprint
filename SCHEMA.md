# Database Schema Blueprint v2.0

## Overview

This document contains the complete PostgreSQL schema for the coaching website blueprint. All tables include RLS (Row Level Security) policies and follow consistent patterns for bilingual content, timestamps, and UUID primary keys.

**Total Tables**: 14
**Pattern**: Bilingual (`_de`/`_en` columns)
**Primary Keys**: UUID (`gen_random_uuid()`) except single-row config tables
**Timestamps**: `created_at`, `updated_at` with `DEFAULT now()`

---

## Table Summary

| # | Table | Purpose | Row Count Pattern |
|---|-------|---------|-------------------|
| 1 | `admin_settings` | Site configuration | Single row (id=1) |
| 2 | `site_content` | CMS key-value content | Many rows |
| 3 | `services` | Service offerings | ~10-20 rows |
| 4 | `events` | Workshops/seminars | ~5-50 rows |
| 5 | `bookings` | Event registrations | Growing |
| 6 | `blog_posts` | Blog articles | ~10-100 rows |
| 7 | `gallery_images` | Image library | ~50-500 rows |
| 8 | `contact_submissions` | Contact form entries | Growing |
| 9 | `testimonials` | Client testimonials | ~5-20 rows |
| 10 | `email_templates` | Email templates | ~5-10 rows |
| 11 | `newsletter_subscribers` | Newsletter signups | Growing |
| 12 | `page_sections` | Page structure config | ~10-30 rows |
| 13 | `theme_settings` | Theme colors/fonts | Single row (id=1) |
| 14 | `ai_settings` | AI configuration | ~2-5 rows |

---

## Complete Table Definitions

### 1. admin_settings

Single-row configuration table storing site-wide settings.

```sql
CREATE TABLE admin_settings (
  id integer PRIMARY KEY CHECK (id = 1) DEFAULT 1,

  -- Authentication
  admin_password_hash text NOT NULL DEFAULT 'changeme',

  -- Site Identity
  site_name text NOT NULL DEFAULT 'Site Name',

  -- Email Configuration
  from_email text NOT NULL DEFAULT 'contact@example.com',
  from_name text NOT NULL DEFAULT 'Site Name',
  notification_email text NOT NULL DEFAULT 'contact@example.com',

  -- Chatbot Configuration
  chatbot_enabled boolean NOT NULL DEFAULT true,
  chatbot_system_prompt text,  -- System prompt for AI chatbot

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Ensure only one row exists
INSERT INTO admin_settings (id) VALUES (1) ON CONFLICT DO NOTHING;
```

**TypeScript Interface**:
```typescript
interface AdminSettings {
  id: number
  admin_password_hash: string
  site_name: string
  from_email: string
  from_name: string
  notification_email: string
  chatbot_enabled: boolean
  chatbot_system_prompt: string | null
  created_at: string
  updated_at: string
}
```

**Usage**:
```typescript
// Fetch settings
const { data } = await supabase.from('admin_settings').select('*').single()

// Update chatbot prompt
await supabase.from('admin_settings').update({ chatbot_system_prompt: '...' }).eq('id', 1)
```

---

### 2. site_content

Key-value CMS for all website text content. Each key has German and English versions.

```sql
CREATE TABLE site_content (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Unique key identifier (e.g., 'hero.title', 'about.intro')
  key text UNIQUE NOT NULL,

  -- Bilingual content
  content_de text NOT NULL,
  content_en text NOT NULL,

  -- Grouping for admin UI
  category text NOT NULL DEFAULT 'general',

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes for performance
CREATE INDEX idx_site_content_key ON site_content(key);
CREATE INDEX idx_site_content_category ON site_content(category);
```

**Key Naming Convention**:
```
{section}.{field}

Examples:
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
approach.subtitle
approach.steps         -- Can be JSON string
testimonials.title
testimonials.subtitle
events.title
events.subtitle
contact.title
contact.subtitle
contact.address
contact.phone
contact.email
footer.copyright
footer.tagline
meta.site_title
meta.site_description
```

**Categories for Admin Grouping**:
- `hero` - Hero section
- `about` - About section
- `services` - Services section
- `approach` - Methodology section
- `testimonials` - Testimonials section
- `events` - Events section
- `contact` - Contact section
- `footer` - Footer content
- `meta` - SEO metadata
- `general` - Other content

**TypeScript Interface**:
```typescript
interface SiteContent {
  id: string
  key: string
  content_de: string
  content_en: string
  category: string
  created_at: string
  updated_at: string
}
```

**Usage**:
```typescript
// Fetch all content
const { data } = await supabase.from('site_content').select('*')

// Get content by key (in context)
const getContent = (key: string) => {
  const item = content[key]
  if (!item) return key
  return language === 'de' ? item.content_de : item.content_en
}
```

---

### 3. services

Service/offering listings with bilingual content and category-based organization.

```sql
CREATE TABLE services (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- URL-friendly identifier
  slug text UNIQUE NOT NULL,

  -- Bilingual content
  title_de text NOT NULL,
  title_en text NOT NULL,
  short_description_de text NOT NULL,
  short_description_en text NOT NULL,
  long_description_de text NOT NULL DEFAULT '',
  long_description_en text NOT NULL DEFAULT '',

  -- Categorization
  category text NOT NULL CHECK (category IN ('einzelcoaching', 'organisation', 'seminar')),

  -- Pricing
  price numeric,                    -- Price in EUR
  price_unit text,                  -- e.g., 'pro Stunde', 'pro Session'
  duration text,                    -- e.g., '60 Minuten', '2 Stunden'

  -- Image
  image text,                       -- Legacy direct URL (deprecated)

  -- Features list (bilingual)
  features jsonb NOT NULL DEFAULT '[]',  -- [{de: '...', en: '...'}]

  -- Display
  display_order integer NOT NULL DEFAULT 0,
  is_active boolean NOT NULL DEFAULT true,

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_services_slug ON services(slug);
CREATE INDEX idx_services_category ON services(category);
CREATE INDEX idx_services_active ON services(is_active);
CREATE INDEX idx_services_order ON services(display_order);
```

**Categories**:
| Value | German | English | Description |
|-------|--------|---------|-------------|
| `einzelcoaching` | Einzelcoaching | Individual Coaching | 1:1 sessions |
| `organisation` | Organisation | Organizational | Team/company work |
| `seminar` | Seminar | Seminar | Group workshops |

**Features JSON Structure**:
```json
[
  { "de": "Individuelle Betreuung", "en": "Individual support" },
  { "de": "Flexible Termine", "en": "Flexible scheduling" },
  { "de": "Online oder vor Ort", "en": "Online or in-person" }
]
```

**TypeScript Interface**:
```typescript
interface Service {
  id: string
  slug: string
  title_de: string
  title_en: string
  short_description_de: string
  short_description_en: string
  long_description_de: string
  long_description_en: string
  category: 'einzelcoaching' | 'organisation' | 'seminar'
  price: number | null
  price_unit: string | null
  duration: string | null
  image: string | null
  features: Array<{ de: string; en: string }>
  display_order: number
  is_active: boolean
  created_at: string
  updated_at: string
}
```

---

### 4. events

Workshop and seminar events with date, location, and registration settings.

```sql
CREATE TABLE events (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- URL-friendly identifier
  slug text UNIQUE NOT NULL,

  -- Optional link to service
  service_id uuid REFERENCES services(id) ON DELETE SET NULL,

  -- Bilingual content
  title_de text NOT NULL,
  title_en text NOT NULL,
  description_de text NOT NULL,           -- Short description
  description_en text NOT NULL,
  long_description_de text NOT NULL DEFAULT '',
  long_description_en text NOT NULL DEFAULT '',

  -- Date and Time
  date date NOT NULL,
  time_start time NOT NULL,
  time_end time NOT NULL,

  -- Location (bilingual)
  location_de text NOT NULL,
  location_en text NOT NULL,
  location_type text NOT NULL DEFAULT 'vor_ort'
    CHECK (location_type IN ('online', 'vor_ort', 'hybrid')),

  -- Pricing and Capacity
  price numeric,                          -- Price per person in EUR
  max_participants integer,               -- NULL = unlimited
  current_participants integer NOT NULL DEFAULT 0,

  -- Image
  image text,                             -- URL to event image

  -- Status
  is_active boolean NOT NULL DEFAULT true,
  registration_open boolean NOT NULL DEFAULT true,

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_events_slug ON events(slug);
CREATE INDEX idx_events_date ON events(date);
CREATE INDEX idx_events_active ON events(is_active);
CREATE INDEX idx_events_service ON events(service_id);
```

**Location Types**:
| Value | German | English |
|-------|--------|---------|
| `online` | Online | Online |
| `vor_ort` | Vor Ort | In-person |
| `hybrid` | Hybrid | Hybrid |

**TypeScript Interface**:
```typescript
interface Event {
  id: string
  slug: string
  service_id: string | null
  title_de: string
  title_en: string
  description_de: string
  description_en: string
  long_description_de: string
  long_description_en: string
  date: string                    // ISO date string
  time_start: string              // HH:MM:SS
  time_end: string
  location_de: string
  location_en: string
  location_type: 'online' | 'vor_ort' | 'hybrid'
  price: number | null
  max_participants: number | null
  current_participants: number
  image: string | null
  is_active: boolean
  registration_open: boolean
  created_at: string
  updated_at: string
}
```

**Computed Properties** (frontend):
```typescript
// Check if event is sold out
const isSoldOut = event.max_participants !== null &&
  event.current_participants >= event.max_participants

// Check if event is in the past
const isPast = new Date(event.date) < new Date()

// Spots remaining
const spotsRemaining = event.max_participants
  ? event.max_participants - event.current_participants
  : null
```

---

### 5. bookings

Event registration/booking records linked to events.

```sql
CREATE TABLE bookings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Link to event
  event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,

  -- Attendee information
  first_name text NOT NULL,
  last_name text NOT NULL,
  email text NOT NULL,
  phone text,
  company text,

  -- Booking details
  participants integer NOT NULL DEFAULT 1,
  message text,                           -- Optional note from attendee

  -- Status
  status text NOT NULL DEFAULT 'ausstehend'
    CHECK (status IN ('ausstehend', 'bestaetigt', 'storniert')),
  email_sent boolean NOT NULL DEFAULT false,  -- Confirmation email sent?

  -- Pricing
  total_price numeric,                    -- Calculated: event.price * participants

  -- User's language preference
  language text NOT NULL DEFAULT 'de' CHECK (language IN ('de', 'en')),

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_bookings_event ON bookings(event_id);
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_email ON bookings(email);
```

**Status Workflow**:
```
ausstehend (Pending) → bestaetigt (Confirmed) → storniert (Cancelled)
                    ↘ storniert (Cancelled)
```

| Status | German | English | Description |
|--------|--------|---------|-------------|
| `ausstehend` | Ausstehend | Pending | New booking, awaiting review |
| `bestaetigt` | Bestätigt | Confirmed | Booking confirmed |
| `storniert` | Storniert | Cancelled | Booking cancelled |

**TypeScript Interface**:
```typescript
interface Booking {
  id: string
  event_id: string
  first_name: string
  last_name: string
  email: string
  phone: string | null
  company: string | null
  participants: number
  message: string | null
  status: 'ausstehend' | 'bestaetigt' | 'storniert'
  email_sent: boolean
  total_price: number | null
  language: 'de' | 'en'
  created_at: string
  updated_at: string
}

// Extended type with event join
interface BookingWithEvent extends Booking {
  event: Event
}
```

**Usage - Fetch with Event**:
```typescript
const { data } = await supabase
  .from('bookings')
  .select(`*, event:events(*)`)
  .order('created_at', { ascending: false })
```

---

### 6. blog_posts

Blog articles with markdown content, categories, and tags.

```sql
CREATE TABLE blog_posts (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- URL-friendly identifier
  slug text UNIQUE NOT NULL,

  -- Bilingual content
  title_de text NOT NULL,
  title_en text NOT NULL,
  excerpt_de text NOT NULL,               -- Short summary
  excerpt_en text NOT NULL,
  content_de text NOT NULL,               -- Full content (Markdown)
  content_en text NOT NULL,

  -- Featured image
  featured_image text,                    -- URL to image

  -- Metadata
  author text NOT NULL DEFAULT 'Author Name',
  category text,                          -- Single category
  tags text[] NOT NULL DEFAULT '{}',      -- Array of tags

  -- Publication status
  is_published boolean NOT NULL DEFAULT false,
  is_featured boolean DEFAULT false,      -- Show on homepage?
  published_at timestamptz,               -- When published

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_blog_posts_slug ON blog_posts(slug);
CREATE INDEX idx_blog_posts_published ON blog_posts(is_published);
CREATE INDEX idx_blog_posts_published_at ON blog_posts(published_at);
CREATE INDEX idx_blog_posts_category ON blog_posts(category);
CREATE INDEX idx_blog_posts_tags ON blog_posts USING GIN(tags);
```

**TypeScript Interface**:
```typescript
interface BlogPost {
  id: string
  slug: string
  title_de: string
  title_en: string
  excerpt_de: string
  excerpt_en: string
  content_de: string
  content_en: string
  featured_image: string | null
  author: string
  category: string | null
  tags: string[]
  is_published: boolean
  is_featured: boolean | null
  published_at: string | null
  created_at: string
  updated_at: string
}
```

**Content Format**: Markdown with support for:
- Headings (`#`, `##`, `###`)
- Bold, italic, links
- Lists (ordered and unordered)
- Blockquotes
- Images
- Code blocks

---

### 7. gallery_images

Central image library for all website images, including AI-generated ones.

```sql
CREATE TABLE gallery_images (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Image URL (Supabase Storage)
  src text NOT NULL,

  -- Bilingual alt text (for accessibility and SEO)
  alt_de text NOT NULL,
  alt_en text NOT NULL,

  -- Organization
  category text,                          -- e.g., 'hero', 'about', 'services'
  tags text[] NOT NULL DEFAULT '{}',      -- Array of tags for filtering
  section_assignment text,                -- e.g., 'homepage-hero'

  -- Display
  display_order integer NOT NULL DEFAULT 0,
  is_active boolean NOT NULL DEFAULT true,

  -- AI Generation metadata
  is_ai_generated boolean NOT NULL DEFAULT false,
  ai_prompt text,                         -- Prompt used for generation
  ai_model varchar,                       -- Model used (e.g., 'replicate/flux')
  ai_settings jsonb,                      -- Generation settings (resolution, etc.)
  reference_images text[],                -- URLs of reference images used

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_gallery_images_category ON gallery_images(category);
CREATE INDEX idx_gallery_images_active ON gallery_images(is_active);
CREATE INDEX idx_gallery_images_tags ON gallery_images USING GIN(tags);
CREATE INDEX idx_gallery_images_ai ON gallery_images(is_ai_generated);
```

**Categories**:
- `hero` - Homepage hero images
- `about` - About page images
- `services` - Service images
- `events` - Event images
- `blog` - Blog post images
- `testimonials` - Testimonial avatars
- `general` - General purpose

**TypeScript Interface**:
```typescript
interface GalleryImage {
  id: string
  src: string
  alt_de: string
  alt_en: string
  category: string | null
  tags: string[]
  section_assignment: string | null
  display_order: number
  is_active: boolean
  is_ai_generated: boolean
  ai_prompt: string | null
  ai_model: string | null
  ai_settings: Record<string, unknown> | null
  reference_images: string[] | null
  created_at: string
  updated_at: string
}
```

---

### 8. contact_submissions

Contact form submissions with status workflow.

```sql
CREATE TABLE contact_submissions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Submitter information
  name text NOT NULL,
  email text NOT NULL,
  phone text,

  -- Message content
  subject text,
  message text NOT NULL,

  -- Status workflow
  status text NOT NULL DEFAULT 'neu'
    CHECK (status IN ('neu', 'gelesen', 'beantwortet', 'archiviert')),

  -- Admin notes (internal)
  admin_notes text,

  -- User's language preference
  language text NOT NULL DEFAULT 'de' CHECK (language IN ('de', 'en')),

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_contact_submissions_status ON contact_submissions(status);
CREATE INDEX idx_contact_submissions_created ON contact_submissions(created_at);
CREATE INDEX idx_contact_submissions_email ON contact_submissions(email);
```

**Status Workflow**:
```
neu (New) → gelesen (Read) → beantwortet (Answered) → archiviert (Archived)
                          ↘ archiviert (Archived)
```

| Status | German | English | Badge Color |
|--------|--------|---------|-------------|
| `neu` | Neu | New | Warning (yellow) |
| `gelesen` | Gelesen | Read | Info (blue) |
| `beantwortet` | Beantwortet | Answered | Success (green) |
| `archiviert` | Archiviert | Archived | Neutral (gray) |

**TypeScript Interface**:
```typescript
interface ContactSubmission {
  id: string
  name: string
  email: string
  phone: string | null
  subject: string | null
  message: string
  status: 'neu' | 'gelesen' | 'beantwortet' | 'archiviert'
  admin_notes: string | null
  language: 'de' | 'en'
  created_at: string
  updated_at: string
}
```

---

### 9. testimonials

Client testimonials/reviews with featured flag.

```sql
CREATE TABLE testimonials (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Client information
  name text NOT NULL,
  role text,                              -- Job title
  company text,
  image text,                             -- Avatar URL

  -- Bilingual content
  content_de text NOT NULL,
  content_en text NOT NULL,

  -- Display
  is_featured boolean NOT NULL DEFAULT false,
  display_order integer NOT NULL DEFAULT 0,
  is_active boolean NOT NULL DEFAULT true,

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_testimonials_featured ON testimonials(is_featured);
CREATE INDEX idx_testimonials_active ON testimonials(is_active);
CREATE INDEX idx_testimonials_order ON testimonials(display_order);
```

**TypeScript Interface**:
```typescript
interface Testimonial {
  id: string
  name: string
  role: string | null
  company: string | null
  image: string | null
  content_de: string
  content_en: string
  is_featured: boolean
  display_order: number
  is_active: boolean
  created_at: string
  updated_at: string
}
```

---

### 10. email_templates

Bilingual email templates with variable support.

```sql
CREATE TABLE email_templates (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Template identification
  name text NOT NULL,                     -- Human-readable name
  type text UNIQUE NOT NULL,              -- Machine identifier

  -- Bilingual content
  subject_de text NOT NULL,
  subject_en text NOT NULL,
  body_de text NOT NULL,                  -- Supports {{variables}}
  body_en text NOT NULL,

  -- Status
  is_active boolean NOT NULL DEFAULT true,

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

**Template Types**:
- `booking_confirmation` - Booking confirmation email
- `booking_cancellation` - Booking cancellation notification
- `contact_reply` - Reply to contact form
- `newsletter_welcome` - Newsletter welcome email

**Variable Placeholders**:
```
{{first_name}}
{{last_name}}
{{event_title}}
{{event_date}}
{{event_time}}
{{event_location}}
{{total_price}}
{{booking_id}}
```

**TypeScript Interface**:
```typescript
interface EmailTemplate {
  id: string
  name: string
  type: string
  subject_de: string
  subject_en: string
  body_de: string
  body_en: string
  is_active: boolean
  created_at: string
  updated_at: string
}
```

---

### 11. newsletter_subscribers

Newsletter subscription management with double opt-in support.

```sql
CREATE TABLE newsletter_subscribers (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Subscriber information
  email text UNIQUE NOT NULL,

  -- Status
  is_active boolean NOT NULL DEFAULT true,  -- Can receive emails
  confirmed boolean DEFAULT false,           -- Double opt-in confirmed

  -- Confirmation flow
  confirmation_token text,                   -- Token for confirmation link
  confirmed_at timestamptz,                  -- When confirmed
  confirmation_sent_at timestamptz,          -- When confirmation email sent

  -- Preferences
  language text NOT NULL DEFAULT 'de' CHECK (language IN ('de', 'en')),

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_newsletter_subscribers_email ON newsletter_subscribers(email);
CREATE INDEX idx_newsletter_subscribers_active ON newsletter_subscribers(is_active);
CREATE INDEX idx_newsletter_subscribers_confirmed ON newsletter_subscribers(confirmed);
```

**TypeScript Interface**:
```typescript
interface NewsletterSubscriber {
  id: string
  email: string
  is_active: boolean
  confirmed: boolean | null
  confirmation_token: string | null
  confirmed_at: string | null
  confirmation_sent_at: string | null
  language: 'de' | 'en'
  created_at: string
}
```

**Double Opt-in Flow**:
1. User submits email
2. Generate `confirmation_token` (UUID)
3. Send email with confirmation link: `/newsletter/bestaetigen?token={token}`
4. User clicks link
5. Set `confirmed = true`, `confirmed_at = now()`

---

### 12. page_sections

Dynamic page builder configuration - defines which sections appear on each page.

```sql
CREATE TABLE page_sections (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Page identifier
  page text NOT NULL DEFAULT 'home',      -- e.g., 'home', 'about', 'services'

  -- Section type
  section_type text NOT NULL CHECK (section_type IN (
    'hero', 'about', 'services', 'approach', 'testimonials',
    'events', 'blog', 'contact', 'cta', 'custom'
  )),

  -- Optional bilingual titles (override defaults)
  title_de text,
  title_en text,
  subtitle_de text,
  subtitle_en text,

  -- Section-specific content/configuration
  content jsonb DEFAULT '{}',

  -- Display
  display_order integer NOT NULL DEFAULT 0,
  is_active boolean NOT NULL DEFAULT true,

  -- Additional settings
  settings jsonb DEFAULT '{}',            -- Background color, layout options, etc.

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Indexes
CREATE INDEX idx_page_sections_page ON page_sections(page);
CREATE INDEX idx_page_sections_active ON page_sections(is_active);
CREATE INDEX idx_page_sections_order ON page_sections(display_order);
```

**Section Types**:
| Type | Description | Component |
|------|-------------|-----------|
| `hero` | Hero section with CTA | `<Hero />` |
| `about` | About section with image | `<About />` |
| `services` | Service cards grid | `<Services />` |
| `approach` | Methodology steps | `<Approach />` |
| `testimonials` | Client testimonials | `<Testimonials />` |
| `events` | Upcoming events | `<UpcomingEvents />` |
| `blog` | Recent blog posts | `<Blog />` |
| `contact` | Contact form + info | `<Contact />` |
| `cta` | Call to action | `<CTA />` |
| `custom` | Custom HTML/content | `<Custom />` |

**TypeScript Interface**:
```typescript
interface PageSection {
  id: string
  page: string
  section_type: string
  title_de: string | null
  title_en: string | null
  subtitle_de: string | null
  subtitle_en: string | null
  content: Record<string, unknown> | null
  display_order: number
  is_active: boolean
  settings: Record<string, unknown> | null
  created_at: string
  updated_at: string
}
```

**Default Homepage Sections**:
```sql
INSERT INTO page_sections (page, section_type, display_order) VALUES
('home', 'hero', 1),
('home', 'about', 2),
('home', 'services', 3),
('home', 'approach', 4),
('home', 'testimonials', 5),
('home', 'events', 6),
('home', 'contact', 7);
```

---

### 13. theme_settings

Single-row table for theme colors and fonts.

```sql
CREATE TABLE theme_settings (
  id integer PRIMARY KEY CHECK (id = 1) DEFAULT 1,

  -- Primary color (headings, main brand)
  primary_color text NOT NULL DEFAULT '#4A4239',
  primary_light text NOT NULL DEFAULT '#5C524A',
  primary_dark text NOT NULL DEFAULT '#3A342C',

  -- Secondary color (backgrounds, subtle elements)
  secondary_color text NOT NULL DEFAULT '#D4C4A8',
  secondary_light text NOT NULL DEFAULT '#E8DCC8',
  secondary_dark text NOT NULL DEFAULT '#C4B090',

  -- Accent color (CTAs, links, highlights)
  accent_color text NOT NULL DEFAULT '#2D9596',
  accent_light text NOT NULL DEFAULT '#40A8A9',
  accent_dark text NOT NULL DEFAULT '#238485',

  -- Text colors
  text_primary text NOT NULL DEFAULT '#2A2520',
  text_secondary text NOT NULL DEFAULT '#5C524A',
  text_light text NOT NULL DEFAULT '#8A7F74',

  -- Light mode backgrounds
  bg_light text NOT NULL DEFAULT '#FAF7F2',
  surface_light text NOT NULL DEFAULT '#FFFFFF',
  surface_secondary_light text NOT NULL DEFAULT '#F5F0E8',

  -- Dark mode backgrounds
  bg_dark text NOT NULL DEFAULT '#1F1C19',
  surface_dark text NOT NULL DEFAULT '#2A2622',
  surface_secondary_dark text NOT NULL DEFAULT '#353129',

  -- Typography
  font_display text NOT NULL DEFAULT 'Cormorant Garamond',
  font_body text NOT NULL DEFAULT 'Source Sans 3',

  -- Border radius preset
  border_radius text NOT NULL DEFAULT 'rounded',

  -- Preset name (for identification)
  preset_name text DEFAULT 'Custom',

  -- Timestamps
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Ensure only one row exists
INSERT INTO theme_settings (id) VALUES (1) ON CONFLICT DO NOTHING;
```

**TypeScript Interface**:
```typescript
interface ThemeSettings {
  id: number
  primary_color: string
  primary_light: string
  primary_dark: string
  secondary_color: string
  secondary_light: string
  secondary_dark: string
  accent_color: string
  accent_light: string
  accent_dark: string
  text_primary: string
  text_secondary: string
  text_light: string
  bg_light: string
  surface_light: string
  surface_secondary_light: string
  bg_dark: string
  surface_dark: string
  surface_secondary_dark: string
  font_display: string
  font_body: string
  border_radius: string
  preset_name: string | null
  created_at: string
  updated_at: string
}
```

**Applying Theme to CSS**:
```typescript
// In ThemeContext.tsx
useEffect(() => {
  if (!themeSettings) return

  const root = document.documentElement
  root.style.setProperty('--color-primary', themeSettings.primary_color)
  root.style.setProperty('--color-primary-light', themeSettings.primary_light)
  root.style.setProperty('--color-primary-dark', themeSettings.primary_dark)
  root.style.setProperty('--color-secondary', themeSettings.secondary_color)
  root.style.setProperty('--color-accent', themeSettings.accent_color)
  root.style.setProperty('--font-display', themeSettings.font_display)
  root.style.setProperty('--font-sans', themeSettings.font_body)
  // ... etc
}, [themeSettings])
```

---

### 14. ai_settings

Key-value store for AI model configurations.

```sql
CREATE TABLE ai_settings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

  -- Setting identifier
  key text UNIQUE NOT NULL,               -- e.g., 'chat_model', 'image_model'

  -- Configuration (JSON)
  value jsonb NOT NULL,

  -- Timestamps
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);
```

**Keys and Values**:

```typescript
// Chat model configuration (DEFAULT: Claude Haiku 4.5)
{
  key: 'chat_model',
  value: {
    provider: 'openrouter',
    model_id: 'anthropic/claude-haiku-4.5',
    model_name: 'Claude Haiku 4.5'
  }
}

// Alternative: GPT-4.1 Mini for OpenAI extraction
{
  key: 'chat_model',
  value: {
    provider: 'openrouter',
    model_id: 'openai/gpt-4.1-mini',
    model_name: 'GPT-4.1 Mini'
  }
}

// Image model configuration (DEFAULT: Nano Banana Pro)
{
  key: 'image_model',
  value: {
    provider: 'replicate',  // or 'fal'
    model_id: 'google/nano-banana-pro',
    model_name: 'Nano Banana Pro',
    owner: 'google',
    version: 'xxx'  // Replicate version hash
  }
}
```

**TypeScript Interface**:
```typescript
interface AISettings {
  id: string
  key: string
  value: Record<string, unknown>
  created_at: string
  updated_at: string
}

// Specific value types
interface ChatModelSetting {
  provider: string
  model_id: string
  model_name: string
}

interface ImageModelSetting {
  provider: 'replicate' | 'fal'
  model_id: string
  model_name: string
  owner: string
  version?: string
}
```

---

## Row Level Security (RLS) Policies

### Pattern: Public Read, Auth Write

```sql
-- Enable RLS
ALTER TABLE services ENABLE ROW LEVEL SECURITY;

-- Public can read active items
CREATE POLICY "Public read active services" ON services
  FOR SELECT
  USING (is_active = true);

-- Anon can also read (for SSR/public pages)
CREATE POLICY "Anon read active services" ON services
  FOR SELECT
  TO anon
  USING (is_active = true);

-- Service role has full access (for admin operations)
CREATE POLICY "Service role full access" ON services
  USING (auth.role() = 'service_role');
```

### Table-specific Policies

**Public Read Tables** (is_active check):
- `services`
- `events`
- `blog_posts` (is_published check)
- `testimonials`
- `gallery_images`
- `page_sections`

**Public Insert Tables** (forms):
```sql
-- Contact form
CREATE POLICY "Anon insert contacts" ON contact_submissions
  FOR INSERT
  TO anon
  WITH CHECK (true);

-- Booking form
CREATE POLICY "Anon insert bookings" ON bookings
  FOR INSERT
  TO anon
  WITH CHECK (true);

-- Newsletter signup
CREATE POLICY "Anon insert subscribers" ON newsletter_subscribers
  FOR INSERT
  TO anon
  WITH CHECK (true);
```

**Public Read (no filter)**:
- `site_content`
- `theme_settings`

**Service Role Only**:
- `admin_settings`
- `ai_settings`
- `email_templates`

---

## Storage Bucket Configuration

### Gallery Bucket

```sql
-- Create bucket (via Supabase Dashboard or API)
-- Name: gallery
-- Public: Yes (for image reads)
-- File size limit: 10MB
-- Allowed MIME types: image/jpeg, image/png, image/webp, image/gif

-- Storage policies
-- Public can read all files
INSERT INTO storage.policies (name, bucket_id, operation, definition)
VALUES (
  'Public read gallery',
  'gallery',
  'SELECT',
  'true'
);

-- Service role can upload
INSERT INTO storage.policies (name, bucket_id, operation, definition)
VALUES (
  'Service role upload',
  'gallery',
  'INSERT',
  'auth.role() = ''service_role'''
);
```

---

## Seed Data

### Initial Content

```sql
-- Admin settings
INSERT INTO admin_settings (id, site_name, from_email, from_name, notification_email)
VALUES (1, 'Coaching Website', 'contact@example.com', 'Coach Name', 'coach@example.com')
ON CONFLICT (id) DO NOTHING;

-- Theme settings (default preset)
INSERT INTO theme_settings (id, preset_name)
VALUES (1, 'Warm Sand & Teal')
ON CONFLICT (id) DO NOTHING;

-- Homepage sections
INSERT INTO page_sections (page, section_type, display_order, is_active) VALUES
('home', 'hero', 1, true),
('home', 'about', 2, true),
('home', 'services', 3, true),
('home', 'approach', 4, true),
('home', 'testimonials', 5, true),
('home', 'events', 6, true),
('home', 'contact', 7, true);

-- Essential site content
INSERT INTO site_content (key, content_de, content_en, category) VALUES
('hero.title', 'Willkommen', 'Welcome', 'hero'),
('hero.subtitle', 'Ihr Untertitel hier', 'Your subtitle here', 'hero'),
('hero.cta_primary', 'Kontakt aufnehmen', 'Get in touch', 'hero'),
('about.title', 'Über mich', 'About me', 'about'),
('services.title', 'Angebote', 'Services', 'services'),
('contact.title', 'Kontakt', 'Contact', 'contact'),
('meta.site_title', 'Coaching Website', 'Coaching Website', 'meta');

-- AI settings defaults
-- DEFAULT: Claude Haiku 4.5 for chat, Nano Banana Pro for images
-- Alternative for OpenAI extraction: openai/gpt-4.1-mini
INSERT INTO ai_settings (key, value) VALUES
('chat_model', '{"provider": "openrouter", "model_id": "anthropic/claude-haiku-4.5", "model_name": "Claude Haiku 4.5"}'),
('image_model', '{"provider": "replicate", "model_id": "google/nano-banana-pro", "model_name": "Nano Banana Pro", "owner": "google"}');
```

---

## Migration Checklist

1. [ ] Create all 14 tables in order (respecting foreign keys)
2. [ ] Create all indexes
3. [ ] Enable RLS on all tables
4. [ ] Create RLS policies
5. [ ] Create storage bucket 'gallery'
6. [ ] Set storage policies
7. [ ] Insert seed data
8. [ ] Test public read access
9. [ ] Test form submissions (anon insert)
10. [ ] Test admin operations (service role)

---

*Schema Blueprint v2.0 - Complete database reference*
