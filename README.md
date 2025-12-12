# Coaching Website Blueprint

A complete, production-ready blueprint for building professional coaching/freelancer websites.

## Documents

### Core Documentation

| File | Purpose |
|------|---------|
| `BLUEPRINT.md` | Master overview - architecture, tech stack, patterns |
| `SCHEMA.md` | Complete database schema with all tables |
| `COMPONENTS.md` | UI/Layout/Section component patterns with code |
| `STYLING.md` | CSS system, colors, typography, animations |
| `ADMIN.md` | **Complete admin dashboard documentation (1:1)** |
| `BEST_PRACTICES.md` | **Mandatory development rules and standards** |
| `ADMIN_AND_FUNCTIONS.md` | Additional admin patterns and Edge functions |

### Setup & Deployment

| File | Purpose |
|------|---------|
| `SYSTEM_PROMPT.md` | Prompt for AI to build new instances |
| `KICKSTART.md` | Step-by-step setup guide |
| `DEPLOYMENT.md` | **CI/CD, hosting, domains, analytics, monitoring** |
| `MASTER_BLUEPRINT_PROMPT.md` | **Meta-prompt to create blueprints for ANY project** |

### Content & AI

| File | Purpose |
|------|---------|
| `CONTENT_EXAMPLES.md` | **Sample content for all website sections** |
| `AI_PROMPTS.md` | **Chatbot system prompts & image generation templates** |
| `SEO.md` | **Meta tags, OpenGraph, structured data guide** |

### Security & Performance

| File | Purpose |
|------|---------|
| `SECURITY.md` | **Comprehensive security best practices (OWASP)** |
| `PERFORMANCE.md` | **Optimization guide - Lighthouse 90+ target** |

### Legal & Business

| File | Purpose |
|------|---------|
| `LEGAL_TEMPLATES.md` | **German Impressum, Datenschutz, Cookie Policy** |
| `GESCHAEFTSPROZESS.md` | **Client lifecycle & business process (German)** |

## Mandatory Rules (Summary)

1. **Documentation** - All docs in `/docs` folder only
2. **Migrations** - Always use `supabase migration new` → edit → `supabase db push`
3. **Type Safety** - 100% TypeScript, zero `any` types
4. **Testing** - Unit tests co-located with every component
5. **Components** - Small (<200 lines), reusable, single-responsibility
6. **Security** - Input validation, RLS policies, env var separation

See `BEST_PRACTICES.md` for complete rules.

## Default AI Configuration

| Purpose | Model | Provider |
|---------|-------|----------|
| **Chat/Chatbot** | `anthropic/claude-haiku-4.5` | OpenRouter |
| **Text Extraction (OpenAI)** | `openai/gpt-4.1-mini` | OpenRouter |
| **Image Generation** | `nano-banana-pro` | Replicate or fal.ai |

## Quick Reference

### Tech Stack
- **Frontend**: Vite + React 19 + TypeScript + Tailwind CSS 4
- **Backend**: Supabase (PostgreSQL + Storage + Edge Functions)
- **Routing**: Custom pushState router (no React Router)
- **State**: React Context API
- **Icons**: Lucide React
- **Markdown**: react-markdown

### Features
- Bilingual (DE/EN) throughout
- Dark/Light mode
- Full admin CMS
- AI image generation
- Chatbot integration
- GDPR compliance
- Mobile-first responsive
- Apple-like animations

### Database Tables
1. admin_settings
2. site_content
3. services
4. events
5. bookings
6. blog_posts
7. gallery_images
8. contact_submissions
9. testimonials
10. email_templates
11. newsletter_subscribers
12. page_sections
13. theme_settings
14. site_styling
15. ai_settings
16. rate_limits

### Start New Project
1. Read `SYSTEM_PROMPT.md` for AI guidance
2. Follow `KICKSTART.md` for setup steps
3. Reference other docs as needed

## Usage

```
1. Copy this blueprint folder
2. Gather client information
3. Use SYSTEM_PROMPT.md to guide AI
4. Follow KICKSTART.md step-by-step
5. Customize colors, content, images
6. Deploy
```

## Estimated Build Time
~20 hours for full implementation with customization

## Document Categories

### For New Projects
1. `SYSTEM_PROMPT.md` - AI guidance for building
2. `KICKSTART.md` - Step-by-step setup
3. `CONTENT_EXAMPLES.md` - Ready-to-use content
4. `LEGAL_TEMPLATES.md` - German legal texts

### For Development
1. `BLUEPRINT.md` - Architecture reference
2. `SCHEMA.md` - Database structure
3. `COMPONENTS.md` - Component library
4. `BEST_PRACTICES.md` - Coding standards

### For Operations
1. `DEPLOYMENT.md` - CI/CD and hosting
2. `SECURITY.md` - Security hardening
3. `PERFORMANCE.md` - Optimization

### For Business
1. `GESCHAEFTSPROZESS.md` - Client process (German)
2. `AI_PROMPTS.md` - AI configuration

---

*Blueprint v3.0 - Complete production-ready reference from agnes-eberhardt.de*
*Now with 18 comprehensive documentation files*
