# SEO Implementation Guide

Complete SEO documentation for coaching websites built on this blueprint.

---

## Overview

The blueprint includes a comprehensive SEO system that handles:
- Dynamic meta tags
- OpenGraph (Facebook, LinkedIn)
- Twitter Cards
- JSON-LD structured data (Schema.org)
- Breadcrumbs
- Canonical URLs
- Hreflang for multilingual support

---

## SEO Component Architecture

### File Location
```
src/components/SEO.tsx
```

### Site Configuration

```typescript
const SITE_CONFIG = {
  siteName: 'Client Name - Integraler Coach',
  siteUrl: 'https://client-domain.de',
  defaultTitle: 'Client Name - Integraler Coach für authentische Selbstführung',
  defaultDescription: 'Client Name - Integraler Coach für authentische Selbstführung. Coaching für authentische Wirksamkeit in Führung & Begegnung.',
  defaultImage: 'https://client-domain.de/images/og-image.jpg',
  twitterHandle: '@clienthandle',
  locale: 'de_DE',
  author: 'Client Name',
}
```

**Customization per client:**
- `siteName` - Business name
- `siteUrl` - Production domain
- `defaultTitle` - Homepage title (max 60 chars)
- `defaultDescription` - Default meta description (max 160 chars)
- `defaultImage` - OpenGraph image URL (1200x630px recommended)
- `twitterHandle` - Twitter/X handle
- `locale` - Language locale (de_DE, en_US)
- `author` - Content author name

---

## SEO Props Interface

```typescript
export interface SEOProps {
  // Basic Meta
  title?: string               // Page title (will append site name)
  description?: string         // Meta description (max 160 chars)
  image?: string               // OG image URL
  url?: string                 // Page URL path (e.g., "/angebote")

  // Page Type
  type?: 'website' | 'article' | 'profile' | 'event'

  // Article Data (for blog posts)
  articleData?: {
    publishedTime?: string     // ISO date string
    modifiedTime?: string      // ISO date string
    author?: string
    section?: string           // Category
    tags?: string[]
  }

  // Event Data (for events/workshops)
  eventData?: {
    name: string
    startDate: string          // ISO date string
    endDate?: string           // ISO date string
    location?: string
    description?: string
    price?: number
    currency?: string          // Default: 'EUR'
  }

  // Service Data
  serviceData?: {
    name: string
    description: string
    provider?: string          // Default: site author
  }

  // Indexing Control
  noindex?: boolean            // Exclude from search engines
  nofollow?: boolean           // Don't follow links

  // Keywords
  keywords?: string[]          // Additional keywords

  // Schema Types
  schema?: SchemaType | SchemaType[]

  // Breadcrumbs
  breadcrumbs?: BreadcrumbItem[]
}
```

---

## Schema Types (Structured Data)

### Available Schema Types

```typescript
type SchemaType =
  | 'WebSite'              // Site-wide schema
  | 'Person'               // Coach profile
  | 'ProfessionalService'  // Business listing
  | 'Service'              // Individual service
  | 'Event'                // Workshop/seminar
  | 'Article'              // Blog post
  | 'BreadcrumbList'       // Navigation breadcrumbs
  | 'FAQPage'              // FAQ schema
  | 'ContactPage'          // Contact page
```

### Schema Implementation Examples

#### WebSite Schema (always included)
```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Agnes Eberhardt - Integraler Coach",
  "url": "https://agnes-eberhardt.de",
  "description": "Integraler Coach für authentische Selbstführung",
  "inLanguage": "de-DE",
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://agnes-eberhardt.de/#/blog?search={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  }
}
```

#### Person Schema (for coach profile)
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://agnes-eberhardt.de/#person",
  "name": "Agnes Eberhardt",
  "jobTitle": "Integraler Coach",
  "description": "Integraler Coach für authentische Selbstführung",
  "url": "https://agnes-eberhardt.de",
  "image": "https://agnes-eberhardt.de/images/og-image.jpg",
  "sameAs": [
    "https://www.linkedin.com/in/agnes-eberhardt/",
    "https://www.youtube.com/@agneseberhardt"
  ],
  "knowsAbout": [
    "Integrales Coaching",
    "Systemisches Coaching",
    "Führungskräfteentwicklung"
  ],
  "worksFor": {
    "@type": "Organization",
    "name": "Agnes Eberhardt Coaching",
    "url": "https://agnes-eberhardt.de"
  }
}
```

#### ProfessionalService Schema (business listing)
```json
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "@id": "https://agnes-eberhardt.de/#business",
  "name": "Agnes Eberhardt Coaching",
  "description": "Integrales Coaching für Führungskräfte",
  "url": "https://agnes-eberhardt.de",
  "telephone": "+49 228 XXXXXXXX",
  "email": "kontakt@agnes-eberhardt.de",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Bonn",
    "addressRegion": "Nordrhein-Westfalen",
    "addressCountry": "DE"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 50.7374,
    "longitude": 7.0982
  },
  "priceRange": "€€€",
  "areaServed": {
    "@type": "Country",
    "name": "Germany"
  },
  "serviceType": [
    "Business Coaching",
    "Executive Coaching",
    "Leadership Development"
  ]
}
```

#### Event Schema (for workshops)
```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Leadership Workshop",
  "description": "Intensiv-Workshop für Führungskräfte",
  "startDate": "2024-03-15T09:00:00+01:00",
  "endDate": "2024-03-15T17:00:00+01:00",
  "eventAttendanceMode": "https://schema.org/MixedEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "Place",
    "name": "Coaching Raum Bonn",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "Bonn",
      "addressCountry": "DE"
    }
  },
  "organizer": {
    "@type": "Person",
    "name": "Agnes Eberhardt"
  },
  "offers": {
    "@type": "Offer",
    "price": 450,
    "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock"
  }
}
```

#### Article Schema (for blog posts)
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Authentische Führung in unsicheren Zeiten",
  "description": "Wie Sie auch in Krisenzeiten authentisch führen",
  "image": "https://agnes-eberhardt.de/images/blog/article.jpg",
  "author": {
    "@type": "Person",
    "name": "Agnes Eberhardt"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Agnes Eberhardt Coaching",
    "logo": {
      "@type": "ImageObject",
      "url": "https://agnes-eberhardt.de/images/logo.png"
    }
  },
  "datePublished": "2024-01-15T10:00:00+01:00",
  "dateModified": "2024-01-16T14:30:00+01:00",
  "articleSection": "Führung",
  "keywords": "Führung, Authentizität, Krise"
}
```

---

## Pre-configured Page SEO Components

### Usage in Pages

```typescript
// HomePage.tsx
import { HomePageSEO } from '../components/SEO'

export function HomePage() {
  return (
    <>
      <HomePageSEO />
      {/* Page content */}
    </>
  )
}
```

### Available Pre-configured Components

| Component | Schema Types | noindex |
|-----------|-------------|---------|
| `HomePageSEO` | WebSite, Person, ProfessionalService, FAQPage | No |
| `AboutPageSEO` | Person, BreadcrumbList | No |
| `ServicesPageSEO` | ProfessionalService, BreadcrumbList | No |
| `EventsPageSEO` | BreadcrumbList | No |
| `BlogPageSEO` | BreadcrumbList | No |
| `ContactPageSEO` | ContactPage, BreadcrumbList | No |
| `ImpressumPageSEO` | - | **Yes** |
| `DatenschutzPageSEO` | - | **Yes** |

### Dynamic SEO for Detail Pages

#### Service Detail
```typescript
import { ServiceDetailSEO } from '../components/SEO'

<ServiceDetailSEO
  name="Einzelcoaching"
  description="Individuelles Coaching für Führungskräfte"
  slug="einzelcoaching"
  image="https://example.com/service-image.jpg"
/>
```

#### Event Detail
```typescript
import { EventDetailSEO } from '../components/SEO'

<EventDetailSEO
  name="Leadership Workshop"
  description="Intensiv-Workshop für authentische Führung"
  slug="leadership-workshop"
  startDate="2024-03-15T09:00:00+01:00"
  endDate="2024-03-15T17:00:00+01:00"
  location="Bonn"
  price={450}
  image="https://example.com/event-image.jpg"
/>
```

#### Blog Post
```typescript
import { BlogPostSEO } from '../components/SEO'

<BlogPostSEO
  title="Authentische Führung in unsicheren Zeiten"
  description="Wie Sie auch in Krisenzeiten authentisch führen"
  slug="authentische-fuehrung-unsichere-zeiten"
  publishedTime="2024-01-15T10:00:00+01:00"
  modifiedTime="2024-01-16T14:30:00+01:00"
  author="Agnes Eberhardt"
  tags={['Führung', 'Authentizität', 'Krise']}
  image="https://example.com/blog-image.jpg"
/>
```

---

## OpenGraph Image Specifications

### Recommended Sizes

| Type | Size | Use Case |
|------|------|----------|
| Default OG | 1200 x 630 px | Facebook, LinkedIn shares |
| Twitter Large | 1200 x 600 px | Twitter cards |
| Square | 1200 x 1200 px | Instagram, some platforms |

### Image Requirements
- Format: JPG or PNG
- Max file size: 8MB (recommended < 300KB)
- Include branding but not too much text
- Works in both light and dark mode previews
- Store in `/public/images/og-image.jpg`

### Creating OG Images
```
Location: public/images/og-image.jpg
```

Content should include:
- Logo or brand mark
- Coach name
- Tagline or key message
- Professional photo (optional)
- Brand colors

---

## Meta Tags Output

### Basic Meta Tags
```html
<title>Page Title | Site Name</title>
<meta name="description" content="Page description...">
<meta name="author" content="Coach Name">
<meta name="keywords" content="Coaching, Führung, ...">
<meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1">
```

### OpenGraph Tags
```html
<meta property="og:title" content="Page Title | Site Name">
<meta property="og:description" content="Page description...">
<meta property="og:image" content="https://example.com/og-image.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Page Title">
<meta property="og:url" content="https://example.com/#/page">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Site Name">
<meta property="og:locale" content="de_DE">
```

### Twitter Card Tags
```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:site" content="@handle">
<meta name="twitter:creator" content="@handle">
<meta name="twitter:title" content="Page Title">
<meta name="twitter:description" content="Page description...">
<meta name="twitter:image" content="https://example.com/og-image.jpg">
<meta name="twitter:image:alt" content="Page Title">
```

### Article-specific Tags (Blog Posts)
```html
<meta property="article:published_time" content="2024-01-15T10:00:00+01:00">
<meta property="article:modified_time" content="2024-01-16T14:30:00+01:00">
<meta property="article:author" content="Coach Name">
<meta property="article:section" content="Führung">
<meta property="article:tag:0" content="Leadership">
<meta property="article:tag:1" content="Coaching">
```

---

## Canonical URLs & Hreflang

### Canonical URL
```html
<link rel="canonical" href="https://example.com/#/page">
```

### Hreflang (for bilingual sites)
```html
<link rel="alternate" href="https://example.com/#/page" hreflang="de">
<link rel="alternate" href="https://example.com/#/page" hreflang="x-default">
```

**Note:** For full bilingual SEO, consider:
- Separate URLs per language (`/de/page`, `/en/page`)
- Or URL parameters (`?lang=en`)
- The current implementation uses hash routing which has SEO limitations

---

## SEO Best Practices

### Title Tags
- Max 60 characters (including site name)
- Include primary keyword
- Format: `Page Title | Brand Name`
- Make each page unique

### Meta Descriptions
- Max 160 characters
- Include call-to-action
- Include primary keyword naturally
- Unique per page

### Keywords Strategy
Default keywords included automatically:
```typescript
const defaultKeywords = [
  'Coaching',
  'Integrales Coaching',
  'Führungskräfte Coaching',
  'Selbstführung',
  'Location (e.g., Bonn)',
  'Coach Name',
  'Executive Coaching',
  'Leadership',
  'Persönlichkeitsentwicklung'
]
```

Add page-specific keywords via props:
```typescript
<SEO keywords={['Teamcoaching', 'Organisationsentwicklung']} />
```

### Pages to noindex
- Impressum (legal requirement, no SEO value)
- Datenschutz (legal requirement, no SEO value)
- Newsletter confirmation pages
- Thank you pages
- Admin pages

---

## Testing SEO

### Tools
1. **Google Rich Results Test** - https://search.google.com/test/rich-results
2. **Facebook Sharing Debugger** - https://developers.facebook.com/tools/debug/
3. **Twitter Card Validator** - https://cards-dev.twitter.com/validator
4. **LinkedIn Post Inspector** - https://www.linkedin.com/post-inspector/
5. **Schema Markup Validator** - https://validator.schema.org/

### Checklist
- [ ] Title renders correctly (< 60 chars)
- [ ] Description renders correctly (< 160 chars)
- [ ] OG image loads properly
- [ ] Twitter card previews correctly
- [ ] Schema.org data validates
- [ ] Canonical URL is correct
- [ ] No broken structured data
- [ ] Robots meta appropriate per page

---

## Hash Routing SEO Considerations

**Important:** This blueprint uses hash-based routing (`/#/page`) which has SEO limitations:

### Limitations
- Search engines may not crawl hash URLs properly
- Social sharing may not always work correctly
- Some analytics tools need configuration

### Mitigations
1. **Prerendering** - Consider using prerender.io or similar
2. **Server-side rendering** - Consider Next.js for better SEO
3. **Sitemap** - Create static sitemap with main pages
4. **Google Search Console** - Submit URLs manually

### Future Improvement
For maximum SEO, consider migrating to:
- Next.js with App Router
- Remix
- Astro with React islands

---

## Sitemap Generation

### Static Sitemap (public/sitemap.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.w3.org/2000/svg">
  <url>
    <loc>https://agnes-eberhardt.de/</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://agnes-eberhardt.de/#/ueber-mich</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://agnes-eberhardt.de/#/angebote</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://agnes-eberhardt.de/#/veranstaltungen</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://agnes-eberhardt.de/#/blog</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>daily</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://agnes-eberhardt.de/#/kontakt</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
</urlset>
```

### robots.txt (public/robots.txt)
```
User-agent: *
Allow: /
Disallow: /#/admin
Disallow: /#/admin/*

Sitemap: https://agnes-eberhardt.de/sitemap.xml
```

---

## Customization Checklist for New Clients

1. [ ] Update `SITE_CONFIG` in `SEO.tsx`
2. [ ] Create OG image (1200x630px)
3. [ ] Update social media handles
4. [ ] Add client-specific keywords
5. [ ] Update schema data (address, phone, etc.)
6. [ ] Create sitemap.xml
7. [ ] Create robots.txt
8. [ ] Test with validation tools
9. [ ] Submit to Google Search Console

---

*SEO.md v1.0 - Complete SEO implementation guide*
