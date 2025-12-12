# Admin System & Edge Functions Blueprint

## Admin Pages Overview

| Page | Route | Purpose |
|------|-------|---------|
| Dashboard | /admin | Stats, recent activity |
| Services | /admin/services | CRUD for service offerings |
| Events | /admin/events | Workshop management |
| Blog | /admin/blog | Post editor |
| Gallery | /admin/gallery | Image library |
| Testimonials | /admin/testimonials | Client reviews |
| Contacts | /admin/contacts | Form submissions |
| Bookings | /admin/bookings | Event registrations |
| Newsletter | /admin/newsletter | Subscribers |
| Settings | /admin/settings | Site config, theme |
| AI Tools | /admin/ai-tools | Image generation |
| AI Settings | /admin/ai-settings | AI configuration |
| Page Builder | /admin/page-builder | Section ordering |
| Site Content | /admin/site-content | CMS text editor |

---

## Admin Layout Structure

```tsx
function AdminLayout({ children, title }) {
  const [sidebarOpen, setSidebarOpen] = useState(false)

  return (
    <div className="admin-layout">
      {/* Mobile overlay */}
      {sidebarOpen && (
        <div
          className="fixed inset-0 bg-black/50 z-30 lg:hidden"
          onClick={() => setSidebarOpen(false)}
        />
      )}

      {/* Sidebar */}
      <aside className={`admin-sidebar ${sidebarOpen ? 'open' : ''}`}>
        <div className="admin-sidebar-header">
          <Logo />
        </div>

        <nav className="admin-sidebar-nav">
          <NavItem href="/admin" icon={LayoutDashboard}>Dashboard</NavItem>

          <div className="admin-sidebar-nav-divider">
            <span>Content</span>
          </div>
          <NavItem href="/admin/services" icon={Briefcase}>Services</NavItem>
          <NavItem href="/admin/events" icon={Calendar}>Events</NavItem>
          <NavItem href="/admin/blog" icon={FileText}>Blog</NavItem>
          <NavItem href="/admin/gallery" icon={Image}>Gallery</NavItem>
          <NavItem href="/admin/testimonials" icon={Quote}>Testimonials</NavItem>

          <div className="admin-sidebar-nav-divider">
            <span>Inquiries</span>
          </div>
          <NavItem href="/admin/contacts" icon={Mail} badge={newContacts}>Contacts</NavItem>
          <NavItem href="/admin/bookings" icon={Users}>Bookings</NavItem>
          <NavItem href="/admin/newsletter" icon={Send}>Newsletter</NavItem>

          <div className="admin-sidebar-nav-divider">
            <span>Settings</span>
          </div>
          <NavItem href="/admin/page-builder" icon={Layers}>Page Builder</NavItem>
          <NavItem href="/admin/site-content" icon={Type}>Site Content</NavItem>
          <NavItem href="/admin/ai-tools" icon={Sparkles}>AI Tools</NavItem>
          <NavItem href="/admin/settings" icon={Settings}>Settings</NavItem>
        </nav>

        <div className="admin-sidebar-footer">
          <button onClick={logout}>Logout</button>
          <a href="/" target="_blank">View Site</a>
        </div>
      </aside>

      {/* Main content */}
      <div className="admin-main">
        <header className="admin-header">
          <button className="lg:hidden" onClick={() => setSidebarOpen(true)}>
            <Menu />
          </button>
          <h1>{title}</h1>
          <div className="flex items-center gap-3">
            <ThemeToggle />
            <LanguageToggle />
          </div>
        </header>

        <main className="admin-content">
          {children}
        </main>
      </div>
    </div>
  )
}
```

---

## Admin Dashboard

```tsx
function AdminDashboard() {
  const [stats, setStats] = useState({
    services: 0,
    events: 0,
    blogPosts: 0,
    contacts: 0,
    bookings: 0,
    subscribers: 0
  })

  useEffect(() => {
    // Fetch counts from each table
  }, [])

  return (
    <AdminLayout title="Dashboard">
      {/* Stats Grid */}
      <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4 mb-8">
        <StatCard label="Services" value={stats.services} />
        <StatCard label="Events" value={stats.events} />
        <StatCard label="Blog Posts" value={stats.blogPosts} />
        <StatCard label="Contacts" value={stats.contacts} highlight />
        <StatCard label="Bookings" value={stats.bookings} />
        <StatCard label="Subscribers" value={stats.subscribers} />
      </div>

      {/* Recent Activity */}
      <div className="grid lg:grid-cols-2 gap-6">
        <RecentContacts />
        <RecentBookings />
      </div>

      {/* Quick Actions */}
      <div className="admin-card mt-6">
        <h3>Quick Actions</h3>
        <div className="flex flex-wrap gap-3">
          <Link href="/admin/services" className="admin-btn admin-btn-secondary">
            New Service
          </Link>
          <Link href="/admin/events" className="admin-btn admin-btn-secondary">
            New Event
          </Link>
          <Link href="/admin/blog" className="admin-btn admin-btn-secondary">
            New Blog Post
          </Link>
        </div>
      </div>
    </AdminLayout>
  )
}
```

---

## Admin CRUD Pattern

```tsx
function AdminServices() {
  const [services, setServices] = useState([])
  const [editingService, setEditingService] = useState(null)
  const [isFormOpen, setIsFormOpen] = useState(false)
  const [loading, setLoading] = useState(true)

  // Fetch
  useEffect(() => {
    fetchServices()
  }, [])

  async function fetchServices() {
    const { data, error } = await supabase
      .from('services')
      .select('*')
      .order('display_order')
    if (data) setServices(data)
    setLoading(false)
  }

  // Create/Update
  async function handleSave(formData) {
    if (editingService) {
      await supabase
        .from('services')
        .update(formData)
        .eq('id', editingService.id)
    } else {
      await supabase.from('services').insert(formData)
    }
    fetchServices()
    setIsFormOpen(false)
    setEditingService(null)
  }

  // Delete
  async function handleDelete(id) {
    if (!confirm('Delete this service?')) return
    await supabase.from('services').delete().eq('id', id)
    fetchServices()
  }

  // Toggle active
  async function toggleActive(id, currentState) {
    await supabase
      .from('services')
      .update({ is_active: !currentState })
      .eq('id', id)
    fetchServices()
  }

  return (
    <AdminLayout title="Services">
      {/* Toolbar */}
      <div className="admin-toolbar">
        <div className="admin-toolbar-search">
          <Search className="icon" />
          <input
            className="admin-input"
            placeholder="Search services..."
            onChange={(e) => setSearchTerm(e.target.value)}
          />
        </div>
        <button
          className="admin-btn admin-btn-primary"
          onClick={() => setIsFormOpen(true)}
        >
          <Plus className="w-4 h-4" />
          Add Service
        </button>
      </div>

      {/* List */}
      {loading ? (
        <Spinner />
      ) : services.length === 0 ? (
        <EmptyState
          icon={Briefcase}
          title="No services yet"
          description="Create your first service offering"
          action={() => setIsFormOpen(true)}
        />
      ) : (
        <div className="space-y-3">
          {services.map((service) => (
            <div
              key={service.id}
              className={`admin-list-item ${!service.is_active ? 'inactive' : ''}`}
            >
              <div className="flex-1">
                <h3>{service.title_de}</h3>
                <p className="text-sm text-muted">{service.category}</p>
              </div>
              <span className={`admin-badge ${service.is_active ? 'admin-badge-success' : 'admin-badge-neutral'}`}>
                {service.is_active ? 'Active' : 'Inactive'}
              </span>
              <div className="flex gap-2">
                <button
                  className="admin-btn admin-btn-secondary"
                  onClick={() => {
                    setEditingService(service)
                    setIsFormOpen(true)
                  }}
                >
                  Edit
                </button>
                <button
                  className="admin-btn admin-btn-danger"
                  onClick={() => handleDelete(service.id)}
                >
                  Delete
                </button>
              </div>
            </div>
          ))}
        </div>
      )}

      {/* Form Modal */}
      <Modal
        isOpen={isFormOpen}
        onClose={() => {
          setIsFormOpen(false)
          setEditingService(null)
        }}
        title={editingService ? 'Edit Service' : 'New Service'}
        size="lg"
      >
        <ServiceForm
          initial={editingService}
          onSave={handleSave}
          onCancel={() => setIsFormOpen(false)}
        />
      </Modal>
    </AdminLayout>
  )
}
```

---

## Admin Form Pattern

```tsx
function ServiceForm({ initial, onSave, onCancel }) {
  const [formData, setFormData] = useState(
    initial || {
      slug: '',
      title_de: '',
      title_en: '',
      short_description_de: '',
      short_description_en: '',
      long_description_de: '',
      long_description_en: '',
      category: 'einzelcoaching',
      price: '',
      price_unit: '',
      duration: '',
      image_id: null,
      features: [],
      display_order: 0,
      is_active: true
    }
  )
  const [showImagePicker, setShowImagePicker] = useState(false)
  const [saving, setSaving] = useState(false)

  // Auto-generate slug from German title
  useEffect(() => {
    if (!initial && formData.title_de) {
      const slug = formData.title_de
        .toLowerCase()
        .replace(/[äöüß]/g, (c) => ({ ä: 'ae', ö: 'oe', ü: 'ue', ß: 'ss' }[c]))
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-|-$/g, '')
      setFormData((prev) => ({ ...prev, slug }))
    }
  }, [formData.title_de, initial])

  async function handleSubmit(e) {
    e.preventDefault()
    setSaving(true)
    await onSave(formData)
    setSaving(false)
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-6">
      {/* Two-column layout for bilingual fields */}
      <div className="grid md:grid-cols-2 gap-4">
        <div>
          <label className="admin-label">Title (German)</label>
          <input
            className="admin-input"
            value={formData.title_de}
            onChange={(e) => setFormData({ ...formData, title_de: e.target.value })}
            required
          />
        </div>
        <div>
          <label className="admin-label">Title (English)</label>
          <input
            className="admin-input"
            value={formData.title_en}
            onChange={(e) => setFormData({ ...formData, title_en: e.target.value })}
            required
          />
        </div>
      </div>

      {/* Slug */}
      <div>
        <label className="admin-label">URL Slug</label>
        <input
          className="admin-input"
          value={formData.slug}
          onChange={(e) => setFormData({ ...formData, slug: e.target.value })}
          required
        />
      </div>

      {/* Category select */}
      <div>
        <label className="admin-label">Category</label>
        <select
          className="admin-input admin-select"
          value={formData.category}
          onChange={(e) => setFormData({ ...formData, category: e.target.value })}
        >
          <option value="einzelcoaching">Individual Coaching</option>
          <option value="organisation">Organization</option>
          <option value="seminar">Seminar</option>
        </select>
      </div>

      {/* Image picker */}
      <div>
        <label className="admin-label">Image</label>
        <div className="flex items-center gap-4">
          {formData.image_id && (
            <img
              src={getImageUrl(formData.image_id)}
              alt=""
              className="w-20 h-20 object-cover rounded"
            />
          )}
          <button
            type="button"
            className="admin-btn admin-btn-secondary"
            onClick={() => setShowImagePicker(true)}
          >
            {formData.image_id ? 'Change Image' : 'Select Image'}
          </button>
        </div>
      </div>

      {/* Actions */}
      <div className="flex gap-3 pt-4 border-t">
        <button
          type="submit"
          className="admin-btn admin-btn-primary"
          disabled={saving}
        >
          {saving ? <Spinner size="sm" /> : 'Save'}
        </button>
        <button
          type="button"
          className="admin-btn admin-btn-secondary"
          onClick={onCancel}
        >
          Cancel
        </button>
      </div>

      {/* Image picker modal */}
      <ImagePickerModal
        isOpen={showImagePicker}
        onClose={() => setShowImagePicker(false)}
        onSelect={(imageId, imageUrl) => {
          setFormData({ ...formData, image_id: imageId })
          setShowImagePicker(false)
        }}
        currentImageId={formData.image_id}
      />
    </form>
  )
}
```

---

## Edge Functions

### Chat Function

```ts
// supabase/functions/chat/index.ts
import "jsr:@supabase/functions-js/edge-runtime.d.ts"
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { messages, language } = await req.json()

    // Get system prompt from database
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    const { data: settings } = await supabase
      .from('admin_settings')
      .select('chatbot_system_prompt, site_name')
      .eq('id', 1)
      .single()

    // Get site content for context
    const { data: content } = await supabase
      .from('site_content')
      .select('key, content_de, content_en')

    // Get services for context
    const { data: services } = await supabase
      .from('services')
      .select('title_de, title_en, short_description_de, short_description_en')
      .eq('is_active', true)

    // Build system message with context
    const systemMessage = `
${settings?.chatbot_system_prompt || 'You are a helpful assistant.'}

Site: ${settings?.site_name}
Language: ${language}

Available services:
${services?.map(s =>
  language === 'de'
    ? `- ${s.title_de}: ${s.short_description_de}`
    : `- ${s.title_en}: ${s.short_description_en}`
).join('\n')}
    `.trim()

    // Call OpenAI
    const response = await fetch('https://api.openai.com/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'gpt-4o-mini',
        messages: [
          { role: 'system', content: systemMessage },
          ...messages
        ],
        max_tokens: 500,
        temperature: 0.7,
      }),
    })

    const data = await response.json()

    return new Response(
      JSON.stringify({
        message: data.choices[0].message.content
      }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### Image Generation Function

```ts
// supabase/functions/generate-image-replicate/index.ts
import "jsr:@supabase/functions-js/edge-runtime.d.ts"
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { prompt, width = 1024, height = 1024 } = await req.json()

    // Call Replicate API (Flux model)
    const response = await fetch('https://api.replicate.com/v1/predictions', {
      method: 'POST',
      headers: {
        'Authorization': `Token ${Deno.env.get('REPLICATE_API_TOKEN')}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        version: 'black-forest-labs/flux-schnell',
        input: {
          prompt,
          width,
          height,
          num_outputs: 1,
        },
      }),
    })

    const prediction = await response.json()

    // Poll for completion
    let result = prediction
    while (result.status !== 'succeeded' && result.status !== 'failed') {
      await new Promise(resolve => setTimeout(resolve, 1000))
      const pollResponse = await fetch(
        `https://api.replicate.com/v1/predictions/${prediction.id}`,
        {
          headers: {
            'Authorization': `Token ${Deno.env.get('REPLICATE_API_TOKEN')}`,
          },
        }
      )
      result = await pollResponse.json()
    }

    if (result.status === 'failed') {
      throw new Error('Image generation failed')
    }

    const imageUrl = result.output[0]

    // Download image
    const imageResponse = await fetch(imageUrl)
    const imageBlob = await imageResponse.blob()

    // Upload to Supabase storage
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    const fileName = `ai-generated/${Date.now()}.png`
    const { data: uploadData, error: uploadError } = await supabase.storage
      .from('gallery')
      .upload(fileName, imageBlob, {
        contentType: 'image/png',
      })

    if (uploadError) throw uploadError

    // Get public URL
    const { data: { publicUrl } } = supabase.storage
      .from('gallery')
      .getPublicUrl(fileName)

    // Save to gallery_images table
    const { data: imageRecord, error: insertError } = await supabase
      .from('gallery_images')
      .insert({
        src: publicUrl,
        alt_de: prompt,
        alt_en: prompt,
        is_ai_generated: true,
        ai_prompt: prompt,
        ai_model: 'flux-schnell',
        ai_settings: { width, height },
      })
      .select()
      .single()

    if (insertError) throw insertError

    return new Response(
      JSON.stringify({
        success: true,
        image: imageRecord,
      }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

---

## AI Tools Admin Page

```tsx
function AdminAITools() {
  const [prompt, setPrompt] = useState('')
  const [generating, setGenerating] = useState(false)
  const [generatedImages, setGeneratedImages] = useState([])
  const { addToast } = useToast()

  async function handleGenerate() {
    if (!prompt.trim()) return
    setGenerating(true)

    try {
      const { data, error } = await supabase.functions.invoke('generate-image-replicate', {
        body: { prompt, width: 1024, height: 1024 },
      })

      if (error) throw error

      setGeneratedImages([data.image, ...generatedImages])
      addToast({ type: 'success', message: 'Image generated successfully!' })
      setPrompt('')
    } catch (error) {
      addToast({ type: 'error', message: 'Generation failed: ' + error.message })
    } finally {
      setGenerating(false)
    }
  }

  return (
    <AdminLayout title="AI Tools">
      <div className="admin-card">
        <h2 className="admin-card-title mb-4">Generate Image</h2>

        <div className="space-y-4">
          <div>
            <label className="admin-label">Prompt</label>
            <textarea
              className="admin-input resize-none"
              rows={3}
              value={prompt}
              onChange={(e) => setPrompt(e.target.value)}
              placeholder="Describe the image you want to generate..."
            />
          </div>

          <button
            className="admin-btn admin-btn-primary"
            onClick={handleGenerate}
            disabled={generating || !prompt.trim()}
          >
            {generating ? (
              <>
                <Spinner size="sm" />
                Generating...
              </>
            ) : (
              <>
                <Sparkles className="w-4 h-4" />
                Generate
              </>
            )}
          </button>
        </div>
      </div>

      {/* Generated images grid */}
      {generatedImages.length > 0 && (
        <div className="admin-card mt-6">
          <h2 className="admin-card-title mb-4">Generated Images</h2>
          <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            {generatedImages.map((image) => (
              <div key={image.id} className="relative group">
                <img
                  src={image.src}
                  alt={image.alt_de}
                  className="w-full aspect-square object-cover rounded-lg"
                />
                <div className="absolute inset-0 bg-black/50 opacity-0 group-hover:opacity-100 transition-opacity rounded-lg flex items-center justify-center gap-2">
                  <button className="admin-btn admin-btn-secondary">
                    Use
                  </button>
                </div>
              </div>
            ))}
          </div>
        </div>
      )}
    </AdminLayout>
  )
}
```

---

## Image Picker Modal

```tsx
function ImagePickerModal({ isOpen, onClose, onSelect, currentImageId }) {
  const { images, refreshImages } = useImages()
  const [searchTerm, setSearchTerm] = useState('')
  const [selectedCategory, setSelectedCategory] = useState('all')
  const [uploading, setUploading] = useState(false)
  const fileInputRef = useRef(null)

  const filteredImages = images.filter((img) => {
    const matchesSearch =
      img.alt_de.toLowerCase().includes(searchTerm.toLowerCase()) ||
      img.alt_en.toLowerCase().includes(searchTerm.toLowerCase())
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
      const { error: uploadError } = await supabase.storage
        .from('gallery')
        .upload(fileName, file)

      if (uploadError) throw uploadError

      const { data: { publicUrl } } = supabase.storage
        .from('gallery')
        .getPublicUrl(fileName)

      const { data: imageRecord } = await supabase
        .from('gallery_images')
        .insert({
          src: publicUrl,
          alt_de: file.name,
          alt_en: file.name,
        })
        .select()
        .single()

      await refreshImages()
      onSelect(imageRecord.id, publicUrl)
    } catch (error) {
      console.error('Upload failed:', error)
    } finally {
      setUploading(false)
    }
  }

  return (
    <Modal isOpen={isOpen} onClose={onClose} title="Select Image" size="xl">
      {/* Toolbar */}
      <div className="flex flex-wrap gap-3 mb-4">
        <div className="flex-1 min-w-[200px]">
          <input
            className="admin-input"
            placeholder="Search images..."
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
          />
        </div>
        <select
          className="admin-input admin-select w-auto"
          value={selectedCategory}
          onChange={(e) => setSelectedCategory(e.target.value)}
        >
          <option value="all">All Categories</option>
          <option value="hero">Hero</option>
          <option value="about">About</option>
          <option value="services">Services</option>
        </select>
        <button
          className="admin-btn admin-btn-primary"
          onClick={() => fileInputRef.current?.click()}
          disabled={uploading}
        >
          {uploading ? <Spinner size="sm" /> : <Upload className="w-4 h-4" />}
          Upload
        </button>
        <input
          ref={fileInputRef}
          type="file"
          accept="image/*"
          className="hidden"
          onChange={handleUpload}
        />
      </div>

      {/* Image grid */}
      <div className="grid grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3 max-h-[60vh] overflow-y-auto">
        {filteredImages.map((image) => (
          <button
            key={image.id}
            onClick={() => onSelect(image.id, image.src)}
            className={`relative aspect-square rounded-lg overflow-hidden border-2 transition-all ${
              currentImageId === image.id
                ? 'border-accent ring-2 ring-accent/20'
                : 'border-transparent hover:border-accent/50'
            }`}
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
