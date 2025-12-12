# Kickstart Guide: New Project Setup

## Quick Start Checklist

```
[ ] 1. Gather client information
[ ] 2. Create project directory
[ ] 3. Initialize Vite + React + TypeScript
[ ] 4. Install dependencies
[ ] 5. Create Supabase project
[ ] 6. Run database migrations
[ ] 7. Create storage bucket
[ ] 8. Configure environment variables
[ ] 9. Copy blueprint CSS structure
[ ] 10. Customize colors and fonts
[ ] 11. Build components
[ ] 12. Seed initial content
[ ] 13. Deploy
```

---

## Step 1: Client Information Template

Collect before starting:

```yaml
client:
  name: ""
  business_name: ""
  tagline: ""

contact:
  email: ""
  phone: ""
  address: ""
  social_links:
    linkedin: ""
    instagram: ""
    xing: ""

brand:
  primary_color: ""      # Main brand color
  secondary_color: ""    # Supporting warm color
  accent_color: ""       # CTAs, links
  font_preference: ""    # Serif/Sans/Modern

services:
  - name: ""
    category: ""         # einzelcoaching/organisation/seminar
    description: ""
    price: ""

tone:
  keywords: []           # professional, warm, empowering, etc.
  existing_website: ""   # URL for reference

languages:
  primary: "de"          # de or en
  secondary: "en"
```

---

## Step 2: Project Initialization

```bash
# Create project
npm create vite@latest client-name -- --template react-ts
cd client-name

# Install dependencies
npm install @supabase/supabase-js lucide-react date-fns react-markdown clsx

# Install dev dependencies
npm install -D tailwindcss@latest @tailwindcss/vite
```

---

## Step 3: Vite Configuration

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

---

## Step 4: Supabase Setup

1. Go to supabase.com, create new project
2. Note project URL and anon key
3. Run migrations from SCHEMA.md in SQL editor
4. Create storage bucket:
   - Name: `gallery`
   - Public: Yes (for reads)
   - File size limit: 5MB
   - Allowed types: image/*

---

## Step 5: Environment Variables

```env
# .env
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx...
```

---

## Step 6: Copy Core Files

From blueprint, copy these structures:

1. **src/lib/supabase.ts**
```ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

2. **src/lib/router.tsx** - Copy entire custom router

3. **src/index.css** - Copy and customize colors

4. **src/types/database.ts** - Copy type definitions

---

## Step 7: Create Directory Structure

```bash
mkdir -p src/components/{ui,layout,sections,admin}
mkdir -p src/contexts
mkdir -p src/pages/admin
mkdir -p src/hooks
mkdir -p src/lib
mkdir -p src/types
mkdir -p supabase/functions/{chat,generate-image-replicate}
```

---

## Step 8: Build Order

### Phase 1: Foundation
1. index.css (customize colors)
2. lib/supabase.ts
3. lib/router.tsx
4. types/database.ts, types/index.ts

### Phase 2: Contexts
1. ThemeContext.tsx
2. LanguageContext.tsx
3. ToastContext.tsx
4. AdminContext.tsx
5. SiteContentContext.tsx
6. ImagesContext.tsx
7. PageSectionsContext.tsx
8. contexts/index.ts (re-export all)

### Phase 3: UI Components
1. Button.tsx
2. Card.tsx
3. Input.tsx
4. Modal.tsx
5. Toast.tsx
6. Spinner.tsx
7. AnimateOnScroll.tsx
8. ui/index.ts

### Phase 4: Layout
1. Container.tsx
2. Header.tsx
3. Footer.tsx
4. layout/index.ts

### Phase 5: Sections
1. Hero.tsx
2. About.tsx
3. Services.tsx
4. Testimonials.tsx
5. Contact.tsx
6. UpcomingEvents.tsx
7. Approach.tsx
8. sections/index.ts

### Phase 6: Pages
1. HomePage.tsx
2. AboutPage.tsx
3. ServicesPage.tsx, ServiceDetailPage.tsx
4. EventsPage.tsx, EventDetailPage.tsx
5. BlogPage.tsx, BlogPostPage.tsx
6. ContactPage.tsx
7. ImpressumPage.tsx, DatenschutzPage.tsx
8. pages/index.ts

### Phase 7: Admin
1. AdminLayout.tsx
2. AdminLogin.tsx
3. AdminDashboard.tsx
4. AdminServices.tsx
5. AdminEvents.tsx
6. AdminBlog.tsx
7. AdminGallery.tsx
8. AdminSettings.tsx
9. (remaining admin pages)
10. admin/index.ts

### Phase 8: App Assembly
1. SEO.tsx
2. Chatbot.tsx
3. CookieBanner.tsx
4. App.tsx
5. main.tsx

---

## Step 9: Seed Initial Content

```sql
-- Run in Supabase SQL editor

-- Admin settings
INSERT INTO admin_settings (admin_password_hash, site_name, from_email, from_name, notification_email)
VALUES ('changeme123', 'Client Name', 'contact@client.com', 'Client Name', 'contact@client.com');

-- Theme settings
INSERT INTO theme_settings (
  primary_color, primary_light, primary_dark,
  secondary_color, secondary_light, secondary_dark,
  accent_color, accent_light, accent_dark,
  font_display, font_body
) VALUES (
  '#2D9596', '#40B5B6', '#1F7A7B',
  '#D4C4A8', '#E8DCC8', '#C4B090',
  '#2D9596', '#40B5B6', '#1F7A7B',
  'Cormorant Garamond', 'Source Sans 3'
);

-- Site content (add key values)
INSERT INTO site_content (key, content_de, content_en, category) VALUES
('hero.title', 'Willkommen', 'Welcome', 'hero'),
('hero.subtitle', 'Untertitel hier', 'Subtitle here', 'hero'),
('about.title', 'Über mich', 'About me', 'about');
-- Continue for all content keys...

-- Initial page sections
INSERT INTO page_sections (page, section_type, display_order, is_active) VALUES
('home', 'hero', 1, true),
('home', 'about', 2, true),
('home', 'services', 3, true),
('home', 'testimonials', 4, true),
('home', 'events', 5, true),
('home', 'contact', 6, true);
```

---

## Step 10: Deploy Edge Functions

```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Link project
supabase link --project-ref your-project-ref

# Set secrets
supabase secrets set OPENAI_API_KEY=sk-xxx
supabase secrets set REPLICATE_API_TOKEN=r8-xxx

# Deploy functions
supabase functions deploy chat
supabase functions deploy generate-image-replicate
```

---

## Step 11: Deploy Frontend

### Vercel
```bash
npm install -g vercel
vercel
# Follow prompts, add environment variables
```

### Netlify
```bash
npm run build
# Drag dist folder to Netlify
# Add environment variables in settings
```

---

## Step 12: Post-Deploy Checklist

```
[ ] Test contact form submission
[ ] Test newsletter signup
[ ] Test admin login
[ ] Add real content via admin
[ ] Upload/generate images
[ ] Test booking flow
[ ] Verify chatbot responses
[ ] Check mobile responsiveness
[ ] Verify dark mode
[ ] Test language switching
[ ] Run Lighthouse audit
[ ] Check all links work
[ ] Verify SEO meta tags
[ ] Test cookie banner
```

---

## Troubleshooting

### Common Issues

**Supabase connection fails**
- Check .env file has correct values
- Verify VITE_ prefix on variables
- Check RLS policies allow access

**Styles not applying**
- Ensure @import "tailwindcss" at top of index.css
- Check @tailwindcss/vite in vite.config.ts
- Verify Tailwind classes are recognized

**Router not working**
- Check Link component uses correct handler
- Ensure popstate listener is attached
- Verify path patterns match

**Images not loading**
- Check storage bucket is public
- Verify URL format from Supabase
- Check CORS settings

---

## Timeline Estimate

- Foundation + Contexts: 2-3 hours
- UI Components: 2-3 hours
- Layout + Sections: 3-4 hours
- Public Pages: 2-3 hours
- Admin System: 4-5 hours
- Edge Functions: 1-2 hours
- Content + Testing: 2-3 hours

**Total: ~20 hours for full implementation**

---

## Resources

- [Supabase Docs](https://supabase.com/docs)
- [Tailwind CSS 4 Docs](https://tailwindcss.com/docs)
- [React 19 Docs](https://react.dev)
- [Lucide Icons](https://lucide.dev/icons)
- [Google Fonts](https://fonts.google.com)
