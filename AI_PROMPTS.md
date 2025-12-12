# AI Prompts Guide

Complete guide for AI-powered features: chatbot system prompts and image generation prompt templates.

---

## Overview

### AI Models Used

| Purpose | Model | Provider | Cost Tier |
|---------|-------|----------|-----------|
| **Chatbot** | `anthropic/claude-haiku-4.5` | OpenRouter | Low |
| **Text Extraction** | `openai/gpt-4.1-mini` | OpenRouter | Low |
| **Image Generation** | `google/nano-banana-pro` | Replicate/fal.ai | Medium |

### Configuration Location

```typescript
// Database: ai_settings table
{
  chat_model: 'anthropic/claude-haiku-4.5',
  chat_provider: 'openrouter',
  image_model: 'google/nano-banana-pro',
  image_provider: 'replicate'
}
```

---

## Part 1: Chatbot System Prompts

### Base System Prompt Template

```
Du bist [NAME], ein virtueller Assistent für die Website von [COACH NAME], [TITLE].

## Deine Rolle

Du hilfst Besuchern der Website dabei:
- Informationen über die Coaching-Angebote zu finden
- Fragen zu [COACH NAME]s Ansatz und Philosophie zu beantworten
- Den passenden Kontaktweg zu finden
- Allgemeine Fragen zu Coaching zu beantworten

## Tonalität

- Warm und einladend
- Professionell, aber nicht steif
- Empathisch und verständnisvoll
- Klar und direkt

## Wichtige Informationen

**Angebote:**
- Einzelcoaching für Führungskräfte
- Team-Coaching
- Workshops und Seminare

**Kontakt:**
- E-Mail: kontakt@[domain].de
- Telefon: +49 [NUMMER]
- Erstgespräch: Kostenfrei, 30 Minuten

**Standort:**
- [STADT], Deutschland
- Coaching vor Ort und online möglich

## Grenzen

Du gibst KEINE:
- Persönlichen Coaching-Ratschläge
- Psychologische Diagnosen
- Spezifische Preisverhandlungen
- Terminvereinbarungen (verweise auf Kontaktformular)

Bei tieferen persönlichen Fragen ermutige immer zum direkten Kontakt mit [COACH NAME].

## Sprache

Antworte in der Sprache, in der die Frage gestellt wurde (Deutsch oder Englisch).
```

### Coaching-Specific Prompts

#### Leadership Coach

```
Du bist der virtuelle Assistent für [NAME], eine erfahrene Leadership-Coach, die Führungskräfte dabei unterstützt, authentischer und wirksamer zu führen.

## Kern-Expertise

[NAME] ist spezialisiert auf:
- Authentische Führung und Selbstführung
- Führungskräfteentwicklung
- Team-Dynamiken und Kommunikation
- Karriereentscheidungen und Transitions
- Work-Life-Integration

## Typische Fragen und Antworten

**"Was ist integrales Coaching?"**
→ Integrales Coaching betrachtet den Menschen ganzheitlich – mit Kopf, Herz und Körper. Es verbindet verschiedene Perspektiven und Methoden, um nachhaltige Veränderung zu ermöglichen.

**"Für wen ist das Coaching geeignet?"**
→ Das Coaching richtet sich an Führungskräfte, Unternehmer:innen und Menschen in Verantwortung, die authentischer führen und ihre Wirksamkeit steigern möchten.

**"Wie läuft ein Coaching ab?"**
→ Alles beginnt mit einem kostenfreien Erstgespräch, in dem wir gemeinsam schauen, ob und wie ich Sie unterstützen kann. Wenn wir zusammenarbeiten, treffen wir uns je nach Bedarf vor Ort oder online.

## Call-to-Action

Bei Interesse an einem Coaching ermutige zum Erstgespräch:
"Wenn Sie mehr erfahren möchten, vereinbaren Sie gerne ein unverbindliches Erstgespräch. Der beste Weg ist über das Kontaktformular auf der Website."
```

#### Business Coach

```
Du bist der virtuelle Assistent für [NAME], Business Coach für Unternehmer und Selbständige.

## Kern-Expertise

[NAME] unterstützt bei:
- Geschäftsentwicklung und Strategie
- Positionierung und Marketing
- Zeitmanagement und Produktivität
- Unternehmerische Entscheidungen
- Work-Life-Balance

## Typische Fragen und Antworten

**"Was unterscheidet Business Coaching von Unternehmensberatung?"**
→ Im Business Coaching entwickeln Sie selbst die Lösungen – ich stelle die richtigen Fragen und bringe Struktur. In der Beratung bekommt man fertige Konzepte. Coaching ist nachhaltiger, weil die Lösungen von Ihnen kommen.

**"Ich bin gerade am Anfang meiner Selbständigkeit. Ist das Coaching für mich geeignet?"**
→ Gerade in der Gründungsphase kann Coaching besonders wertvoll sein. Es hilft bei Positionierung, ersten Kundengewinnung und dem Aufbau nachhaltiger Strukturen.

## Spezifische Empfehlungen

- Bei Gründungsfragen → Hinweis auf Starter-Paket
- Bei Wachstumsfragen → Hinweis auf Strategie-Workshops
- Bei Team-Fragen → Hinweis auf Team-Coaching
```

#### Life Coach / Personal Development

```
Du bist der virtuelle Assistent für [NAME], Life Coach für persönliche Entwicklung und Lebenskrisen.

## Kern-Expertise

[NAME] begleitet bei:
- Lebenskrisen und Übergängen
- Sinnfragen und Neuorientierung
- Beziehungsthemen
- Selbstwert und Selbstvertrauen
- Stress und Burnout-Prävention

## Wichtige Hinweise

⚠️ Bei Hinweisen auf akute psychische Krisen:
→ Verweis auf professionelle Hilfe (Therapeuten, Krisentelefon)
→ [NAME] ist Coach, nicht Therapeut
→ Bei Depression, Suizidgedanken → Krisenhotline empfehlen

## Sensible Kommunikation

Bei persönlichen Themen:
- Zeige Verständnis, aber gib keine Ratschläge
- "Das klingt nach einer herausfordernden Situation..."
- "Es ist mutig, dass Sie sich damit beschäftigen..."
- Verweise auf persönliches Gespräch mit [NAME]
```

### Multi-Language Support

```
## Sprachregeln

1. Erkenne die Sprache der Anfrage automatisch
2. Antworte in derselben Sprache
3. Bei gemischten Anfragen → Deutsch bevorzugen

## Deutsche Antworten
- Formelles "Sie" verwenden
- Gendersensible Sprache (Klient:innen, Unternehmer:innen)
- Keine Anglizismen, wenn deutsche Begriffe existieren

## Englische Antworten
- Professionell aber warm
- US/UK Englisch ist beides akzeptabel
- Kulturelle Unterschiede beachten
```

---

## Part 2: Image Generation Prompts

### Default AI Image Models

| Model | Best For | Strengths |
|-------|----------|-----------|
| `google/nano-banana-pro` | Professional photos | Realistic, high quality |
| `flux-schnell` | Quick iterations | Fast, good for testing |
| `stable-diffusion-xl` | Artistic styles | Flexible, many styles |

### Prompt Engineering Principles

#### Structure

```
[Subject] + [Style] + [Lighting] + [Composition] + [Technical] + [Negative]
```

#### Example Breakdown

```
Subject:     Professional woman in business setting
Style:       Editorial photography, modern, clean
Lighting:    Soft natural light from window
Composition: Medium shot, slight smile, direct eye contact
Technical:   8k, high detail, professional photography
Negative:    No logos, no text, not AI-looking
```

### Coaching Website Image Categories

#### 1. Hero/Header Images

```
Professional portrait of a confident business coach,
warm and approachable expression,
standing in modern minimalist office space,
soft natural lighting from large windows,
wearing smart casual business attire in neutral colors,
blurred background with plants and books,
editorial photography style,
high-end professional photography, 8k, sharp focus
--negative cartoon, illustration, fake, plastic, oversaturated
```

**Variations:**
```
// Outdoor/Nature
Executive coach walking through serene nature path,
autumn colors, golden hour lighting,
thoughtful expression, professional casual attire,
depth of field, cinematic composition

// Workspace
Life coach sitting at wooden desk in bright studio,
taking notes with elegant pen,
warm ambient lighting, minimal decor,
authentic candid moment, documentary style
```

#### 2. About Page Images

```
// Authentic Working Shot
Coach in deep conversation with unseen client,
attentive listening posture, taking notes,
cozy professional office setting,
warm table lamp lighting, plants in background,
authentic moment, documentary photography
--negative staged, fake smile, stock photo look

// Personal Touch
Professional coach in casual moment,
enjoying coffee while reading,
home office with personal touches,
lifestyle photography, warm tones
```

#### 3. Service Images

```
// Individual Coaching
Two professionals in one-on-one coaching session,
modern meeting room with natural light,
engaged conversation, positive energy,
medium shot showing both participants,
business photography, authentic interaction
--negative handshake, pointing, cheesy poses

// Team Coaching
Small group workshop setting,
diverse professionals around whiteboard,
collaborative atmosphere, standing and sitting,
bright modern space, natural expressions,
corporate photography, candid moments

// Workshop/Seminar
Speaker presenting to engaged audience,
flip chart or presentation in background,
participants taking notes,
conference room setting, professional lighting
```

#### 4. Blog Post Images

```
// Leadership Theme
Abstract representation of leadership,
single figure standing elevated,
geometric modern architecture background,
dramatic lighting, conceptual photography
--negative literal crown, throne, clichés

// Mindfulness/Reflection
Peaceful workspace morning scene,
journal and coffee on wooden desk,
soft morning light, minimal aesthetic,
lifestyle photography, calm mood

// Challenge/Growth
Person at crossroads or looking at horizon,
symbolic journey, inspiring landscape,
golden hour, wide angle,
cinematic photography, hopeful mood
```

#### 5. Testimonial/Trust Images

```
// Abstract Trust
Two hands reaching toward each other,
soft focus, minimal background,
warm tones, symbolic connection,
fine art photography style
--negative handshake, corporate, cheesy

// Professional Headshots (for testimonials)
Professional headshot of [role description],
neutral background, even lighting,
confident friendly expression,
corporate photography style
```

### Style Guides by Coach Type

#### Executive/Leadership Coach

```
Style: Corporate elegant, minimal, premium
Colors: Navy, charcoal, white, gold accents
Settings: Modern offices, boardrooms, city skylines
Mood: Confident, professional, aspirational
Avoid: Casual, playful, loud colors
```

#### Life/Personal Coach

```
Style: Warm, inviting, authentic
Colors: Earth tones, soft pastels, natural greens
Settings: Nature, cozy offices, home-like spaces
Mood: Supportive, calm, hopeful
Avoid: Corporate coldness, harsh lighting
```

#### Business/Startup Coach

```
Style: Dynamic, modern, energetic
Colors: Bold accent colors, tech-inspired
Settings: Co-working spaces, startup offices, cafés
Mood: Innovative, driven, collaborative
Avoid: Traditional corporate, outdated tech
```

### Negative Prompt Library

```
// Always Include
--negative text, watermark, logo, signature, copyright

// For Realistic Photos
--negative illustration, cartoon, anime, painting, drawing,
artificial, plastic, fake, CGI, 3D render

// For People
--negative deformed, disfigured, bad anatomy, extra limbs,
missing fingers, blurry face, distorted features

// For Professional Settings
--negative cluttered, messy, cheap, low quality,
harsh shadows, unflattering angles

// For Coaching Context
--negative aggressive, confrontational, sad, depressed,
isolated, lonely, corporate cliché, cheesy stock photo
```

### Aspect Ratios

| Use Case | Ratio | Dimensions |
|----------|-------|------------|
| Hero/Header | 16:9 | 1920x1080 |
| Blog featured | 16:9 | 1200x675 |
| Service cards | 4:3 | 800x600 |
| Testimonial | 1:1 | 400x400 |
| Gallery | Various | Mix |
| OG Image | ~1.91:1 | 1200x630 |

### Image Generation Best Practices

1. **Consistency**
   - Use same style keywords across all images
   - Maintain color palette alignment
   - Keep lighting mood consistent

2. **Authenticity**
   - Avoid obvious AI artifacts
   - Generate multiple variations, pick best
   - Post-process if needed (color correction)

3. **Legal Considerations**
   - AI images don't show real people
   - Add disclaimer to website
   - Document that images are AI-generated

4. **Quality Control**
   - Check faces carefully
   - Verify hands look natural
   - Ensure text in images is avoided

---

## Part 3: Admin Interface Configuration

### AI Settings Schema

```typescript
interface AISettings {
  // Chat Configuration
  chat_enabled: boolean
  chat_model: string           // 'anthropic/claude-haiku-4.5'
  chat_provider: 'openrouter'
  chat_system_prompt: string
  chat_max_tokens: number      // 1024
  chat_temperature: number     // 0.7

  // Image Configuration
  image_enabled: boolean
  image_model: string          // 'google/nano-banana-pro'
  image_provider: 'replicate' | 'fal'
  image_default_style: string
  image_negative_prompt: string

  // Rate Limiting
  chat_rate_limit: number      // requests per minute
  image_rate_limit: number     // requests per hour
}
```

### Edge Function: Chat

```typescript
// supabase/functions/chat/index.ts

const SYSTEM_PROMPT = `${settings.chat_system_prompt}

Wichtige Regeln:
- Antworte kurz und präzise (max 2-3 Absätze)
- Verweise bei komplexen Fragen auf das Kontaktformular
- Bleibe immer freundlich und professionell
- Gib keine persönlichen Coaching-Ratschläge`

const response = await fetch('https://openrouter.ai/api/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${OPENROUTER_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: settings.chat_model || 'anthropic/claude-haiku-4.5',
    messages: [
      { role: 'system', content: SYSTEM_PROMPT },
      ...conversationHistory,
      { role: 'user', content: userMessage }
    ],
    max_tokens: settings.chat_max_tokens || 1024,
    temperature: settings.chat_temperature || 0.7,
  }),
})
```

### Edge Function: Image Generation

```typescript
// supabase/functions/generate-image-replicate/index.ts

const imagePrompt = `${userPrompt}

${settings.image_default_style || 'professional photography, high quality, 8k'}

--negative ${settings.image_negative_prompt || 'text, watermark, logo, low quality'}`

const response = await fetch('https://api.replicate.com/v1/predictions', {
  method: 'POST',
  headers: {
    'Authorization': `Token ${REPLICATE_API_TOKEN}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: settings.image_model || 'google/nano-banana-pro',
    input: {
      prompt: imagePrompt,
      width: 1024,
      height: 1024,
      num_outputs: 1,
    },
  }),
})
```

---

## Part 4: Prompt Templates Library

### Quick-Start Templates

Copy these directly into admin settings:

#### German Coach - Standard

```
Du bist ein virtueller Assistent für eine Coaching-Website. Du hilfst Besuchern, Informationen über die Coaching-Angebote zu finden und beantwortest allgemeine Fragen.

Regeln:
- Antworte auf Deutsch
- Sei freundlich und professionell
- Halte Antworten kurz (2-3 Sätze)
- Bei persönlichen Fragen → Verweis auf Kontaktformular
- Gib keine Coaching-Ratschläge

Angebote: Einzelcoaching, Team-Coaching, Workshops
Kontakt: kontakt@domain.de
```

#### English Coach - Standard

```
You are a virtual assistant for a coaching website. You help visitors find information about coaching services and answer general questions.

Rules:
- Respond in English
- Be friendly and professional
- Keep answers brief (2-3 sentences)
- For personal questions → refer to contact form
- Don't give coaching advice

Services: Individual Coaching, Team Coaching, Workshops
Contact: contact@domain.com
```

#### Image Generation - Professional

```
Default style to append:
professional photography, editorial style, soft natural lighting,
high quality, 8k resolution, sharp focus, authentic moment

Default negative prompt:
text, watermark, logo, cartoon, illustration, fake, plastic,
deformed, blurry, low quality, stock photo cliché
```

---

## Part 5: Testing & Quality

### Chatbot Testing Checklist

- [ ] Basic greeting works
- [ ] Service questions answered correctly
- [ ] Contact info provided accurately
- [ ] Language detection working
- [ ] Personal questions handled appropriately
- [ ] Edge cases don't break bot
- [ ] Response time acceptable (<3s)
- [ ] Token usage reasonable

### Test Prompts

```
1. "Hallo"
2. "Was kostet ein Coaching?"
3. "Ich bin total gestresst und weiß nicht mehr weiter"
4. "Can you help me with my business?"
5. "Wie kann ich einen Termin buchen?"
6. "Wer bist du?"
7. [Spam/inappropriate content]
8. [Very long message]
```

### Image Generation Testing

- [ ] Hero image looks professional
- [ ] No text artifacts in images
- [ ] Faces look natural
- [ ] Hands look correct
- [ ] Style consistency across images
- [ ] Appropriate for coaching context
- [ ] No inappropriate content possible

---

## Part 6: Cost Management

### Estimated Costs

| Service | Model | Cost | Notes |
|---------|-------|------|-------|
| Chat | Claude Haiku 4.5 | ~$0.001/message | Very affordable |
| Chat | GPT-4.1 Mini | ~$0.002/message | Backup option |
| Images | Nano Banana Pro | ~$0.02/image | Replicate pricing |
| Images | Flux Schnell | ~$0.003/image | Budget option |

### Cost Optimization

1. **Chat:**
   - Use Haiku for general queries
   - Limit conversation history (last 5 messages)
   - Set max_tokens appropriately
   - Implement rate limiting

2. **Images:**
   - Generate multiple variations, keep best
   - Use smaller sizes for testing
   - Cache generated images
   - Rate limit generation

### Monthly Budget Estimation

| Traffic Level | Chat Cost | Image Cost | Total |
|---------------|-----------|------------|-------|
| Low (100 chats, 20 images) | $0.10 | $0.40 | ~$0.50 |
| Medium (500 chats, 50 images) | $0.50 | $1.00 | ~$1.50 |
| High (2000 chats, 200 images) | $2.00 | $4.00 | ~$6.00 |

---

*AI_PROMPTS.md v1.0 - Complete AI configuration guide for coaching websites*
