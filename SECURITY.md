# Security Best Practices

Comprehensive security documentation for coaching websites. OWASP-aligned, GDPR-compliant.

---

## Security Overview

### Security Layers

```
┌─────────────────────────────────────────────┐
│  1. Network Security (HTTPS, Headers)       │
├─────────────────────────────────────────────┤
│  2. Application Security (Input, XSS, CSRF) │
├─────────────────────────────────────────────┤
│  3. Authentication & Authorization (RLS)    │
├─────────────────────────────────────────────┤
│  4. Data Security (Encryption, Privacy)     │
├─────────────────────────────────────────────┤
│  5. Infrastructure Security (Secrets, Env)  │
└─────────────────────────────────────────────┘
```

### OWASP Top 10 Checklist

| Risk | Status | Implementation |
|------|--------|----------------|
| A01: Broken Access Control | ✅ | RLS policies, admin auth |
| A02: Cryptographic Failures | ✅ | HTTPS, hashed passwords |
| A03: Injection | ✅ | Parameterized queries |
| A04: Insecure Design | ✅ | Security-first architecture |
| A05: Security Misconfiguration | ✅ | Security headers, env vars |
| A06: Vulnerable Components | ⚠️ | Regular updates needed |
| A07: Auth Failures | ✅ | Strong password, rate limiting |
| A08: Data Integrity | ✅ | Input validation |
| A09: Logging Failures | ⚠️ | Basic logging implemented |
| A10: SSRF | ✅ | No server-side requests to user URLs |

---

## Part 1: Network Security

### HTTPS Enforcement

All traffic must use HTTPS. Configured automatically by Vercel/Netlify.

```typescript
// Verify in browser
// Lock icon in address bar
// URL starts with https://
```

### Security Headers

#### Vercel Configuration (vercel.json)

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=31536000; includeSubDomains; preload"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        },
        {
          "key": "Permissions-Policy",
          "value": "camera=(), microphone=(), geolocation=()"
        },
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; script-src 'self' 'unsafe-inline' https://plausible.io; style-src 'self' 'unsafe-inline'; img-src 'self' data: https: blob:; font-src 'self'; connect-src 'self' https://*.supabase.co wss://*.supabase.co https://openrouter.ai https://api.replicate.com; frame-ancestors 'none';"
        }
      ]
    }
  ]
}
```

#### Header Explanations

| Header | Purpose | Value |
|--------|---------|-------|
| `Strict-Transport-Security` | Force HTTPS | 1 year, include subdomains |
| `X-Content-Type-Options` | Prevent MIME sniffing | nosniff |
| `X-Frame-Options` | Prevent clickjacking | DENY |
| `X-XSS-Protection` | XSS filter | Enabled |
| `Referrer-Policy` | Control referrer info | Strict origin |
| `Permissions-Policy` | Disable unused APIs | No camera/mic/geo |
| `Content-Security-Policy` | Control resource loading | Whitelist approach |

### CSP Deep Dive

```
Content-Security-Policy:
  default-src 'self';                    # Default: only same origin
  script-src 'self' 'unsafe-inline'      # Scripts: self + inline (React)
    https://plausible.io;                # + Analytics
  style-src 'self' 'unsafe-inline';      # Styles: self + inline (Tailwind)
  img-src 'self' data: https: blob:;     # Images: self + data URIs + any HTTPS
  font-src 'self';                       # Fonts: only self (local)
  connect-src 'self'                     # API calls: self
    https://*.supabase.co                # + Supabase
    wss://*.supabase.co                  # + Supabase realtime
    https://openrouter.ai                # + Chat API
    https://api.replicate.com;           # + Image API
  frame-ancestors 'none';                # No embedding allowed
```

---

## Part 2: Application Security

### Input Validation

#### Client-Side Validation

```typescript
// Form validation pattern
interface FormData {
  name: string
  email: string
  phone?: string
  message: string
}

function validateForm(data: FormData): ValidationResult {
  const errors: Record<string, string> = {}

  // Name: Required, 2-100 chars, no special chars
  if (!data.name || data.name.length < 2) {
    errors.name = 'Name is required (min 2 characters)'
  }
  if (data.name && data.name.length > 100) {
    errors.name = 'Name is too long (max 100 characters)'
  }
  if (data.name && !/^[\p{L}\s\-']+$/u.test(data.name)) {
    errors.name = 'Name contains invalid characters'
  }

  // Email: Required, valid format
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!data.email || !emailRegex.test(data.email)) {
    errors.email = 'Valid email is required'
  }

  // Phone: Optional, but if provided, validate format
  if (data.phone && !/^[\d\s\-+()]+$/.test(data.phone)) {
    errors.phone = 'Invalid phone format'
  }

  // Message: Required, 10-5000 chars
  if (!data.message || data.message.length < 10) {
    errors.message = 'Message is required (min 10 characters)'
  }
  if (data.message && data.message.length > 5000) {
    errors.message = 'Message is too long (max 5000 characters)'
  }

  return {
    isValid: Object.keys(errors).length === 0,
    errors
  }
}
```

#### Server-Side Validation (Edge Functions)

```typescript
// Always validate on server too!
function validateContactSubmission(body: unknown): ContactData {
  if (!body || typeof body !== 'object') {
    throw new ValidationError('Invalid request body')
  }

  const { name, email, phone, message } = body as Record<string, unknown>

  // Type checks
  if (typeof name !== 'string' || typeof email !== 'string' || typeof message !== 'string') {
    throw new ValidationError('Invalid data types')
  }

  // Length checks
  if (name.length < 2 || name.length > 100) {
    throw new ValidationError('Invalid name length')
  }
  if (message.length < 10 || message.length > 5000) {
    throw new ValidationError('Invalid message length')
  }

  // Email validation
  if (!isValidEmail(email)) {
    throw new ValidationError('Invalid email format')
  }

  // Sanitize
  return {
    name: sanitizeString(name),
    email: email.toLowerCase().trim(),
    phone: phone ? sanitizeString(String(phone)) : null,
    message: sanitizeString(message)
  }
}
```

### XSS Prevention

#### React's Built-in Protection

React automatically escapes content in JSX:

```typescript
// Safe - React escapes this
const userInput = '<script>alert("xss")</script>'
return <div>{userInput}</div>
// Renders as text: <script>alert("xss")</script>
```

#### Dangerous Patterns to Avoid

```typescript
// ❌ NEVER do this
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ❌ NEVER do this
const script = document.createElement('script')
script.innerHTML = userInput

// ❌ NEVER do this
eval(userInput)
```

#### Safe Markdown Rendering

```typescript
// Use react-markdown with sanitization
import ReactMarkdown from 'react-markdown'
import rehypeSanitize from 'rehype-sanitize'

<ReactMarkdown rehypePlugins={[rehypeSanitize]}>
  {userContent}
</ReactMarkdown>
```

### SQL Injection Prevention

#### Using Supabase Client (Safe)

```typescript
// ✅ Safe - parameterized automatically
const { data } = await supabase
  .from('contacts')
  .select('*')
  .eq('email', userEmail)  // Escaped automatically
  .single()

// ✅ Safe - parameters in RPC
const { data } = await supabase.rpc('search_posts', {
  search_term: userInput  // Escaped automatically
})
```

#### Never Build Raw SQL Strings

```typescript
// ❌ NEVER do this
const query = `SELECT * FROM users WHERE email = '${userEmail}'`

// ❌ NEVER do this
await supabase.rpc('raw_query', { sql: userProvidedSQL })
```

### CSRF Protection

For cookie-based auth, CSRF tokens are needed. Supabase uses JWT tokens in headers, which provides inherent CSRF protection.

```typescript
// Supabase client automatically handles auth tokens
const { data, error } = await supabase
  .from('table')
  .insert({ ... })
// Auth token sent in Authorization header, not cookies
```

---

## Part 3: Authentication & Authorization

### Admin Authentication

#### Password Requirements

```typescript
const PASSWORD_REQUIREMENTS = {
  minLength: 12,
  requireUppercase: true,
  requireLowercase: true,
  requireNumbers: true,
  requireSpecial: true,
}

function isStrongPassword(password: string): boolean {
  if (password.length < PASSWORD_REQUIREMENTS.minLength) return false
  if (!/[A-Z]/.test(password)) return false
  if (!/[a-z]/.test(password)) return false
  if (!/[0-9]/.test(password)) return false
  if (!/[!@#$%^&*(),.?":{}|<>]/.test(password)) return false
  return true
}
```

#### Secure Password Hashing

```typescript
// In database - passwords hashed with bcrypt
// admin_settings.admin_password_hash stores bcrypt hash

// Edge function verification
import * as bcrypt from 'https://deno.land/x/bcrypt@v0.4.1/mod.ts'

async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return await bcrypt.compare(password, hash)
}
```

#### Session Management

```typescript
// Admin session stored in localStorage
const SESSION_KEY = 'admin_session'
const SESSION_DURATION = 24 * 60 * 60 * 1000 // 24 hours

interface AdminSession {
  authenticated: boolean
  timestamp: number
  expiresAt: number
}

function createSession(): AdminSession {
  const now = Date.now()
  return {
    authenticated: true,
    timestamp: now,
    expiresAt: now + SESSION_DURATION
  }
}

function isSessionValid(session: AdminSession | null): boolean {
  if (!session) return false
  if (!session.authenticated) return false
  if (Date.now() > session.expiresAt) return false
  return true
}
```

### Row Level Security (RLS)

#### Policy Patterns

```sql
-- Public read access
CREATE POLICY "Public can read published content"
ON services FOR SELECT
USING (status = 'published');

-- Authenticated write access
CREATE POLICY "Authenticated users can insert"
ON contact_submissions FOR INSERT
WITH CHECK (true);  -- Anyone can submit contact form

-- Admin-only access
CREATE POLICY "Only admins can update"
ON services FOR UPDATE
USING (auth.role() = 'authenticated')
WITH CHECK (auth.role() = 'authenticated');

-- Row-level restrictions
CREATE POLICY "Users see own submissions"
ON contact_submissions FOR SELECT
USING (email = auth.jwt() ->> 'email');
```

#### RLS Verification

```sql
-- Check RLS is enabled
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- Test policies (as anonymous)
SET ROLE anon;
SELECT * FROM services;  -- Should only see published
INSERT INTO services (...) VALUES (...);  -- Should fail
RESET ROLE;
```

### Rate Limiting

#### Contact Form Rate Limiting

```typescript
// Rate limit table
interface RateLimit {
  identifier: string  // IP or email
  action: string      // 'contact_form', 'newsletter', etc.
  count: number
  window_start: string
}

// Check rate limit
async function checkRateLimit(
  identifier: string,
  action: string,
  limit: number = 5,
  windowMinutes: number = 60
): Promise<boolean> {
  const { data } = await supabase
    .from('rate_limits')
    .select('*')
    .eq('identifier', identifier)
    .eq('action', action)
    .gte('window_start', new Date(Date.now() - windowMinutes * 60000).toISOString())
    .single()

  if (!data) return true  // No record, allow
  return data.count < limit
}
```

#### Edge Function Rate Limiting

```typescript
// supabase/functions/chat/index.ts
const RATE_LIMIT = {
  maxRequests: 10,
  windowMs: 60000  // 1 minute
}

const rateLimitMap = new Map<string, { count: number; resetTime: number }>()

function checkRateLimit(clientIP: string): boolean {
  const now = Date.now()
  const record = rateLimitMap.get(clientIP)

  if (!record || now > record.resetTime) {
    rateLimitMap.set(clientIP, { count: 1, resetTime: now + RATE_LIMIT.windowMs })
    return true
  }

  if (record.count >= RATE_LIMIT.maxRequests) {
    return false
  }

  record.count++
  return true
}
```

---

## Part 4: Data Security

### Sensitive Data Handling

#### What's Sensitive

| Data Type | Sensitivity | Storage |
|-----------|-------------|---------|
| Admin password | Critical | Hashed (bcrypt) |
| API keys | Critical | Environment only |
| User emails | PII | Database (RLS) |
| Contact messages | PII | Database (RLS) |
| IP addresses | PII | Logs only |
| Session tokens | High | Memory/localStorage |

#### Data Encryption

```
At Rest:
- Supabase encrypts all data at rest (AES-256)
- Backups are encrypted

In Transit:
- All connections use TLS 1.3
- HTTPS enforced everywhere
- WebSocket connections use WSS
```

### GDPR Data Handling

#### Data Minimization

```typescript
// Only collect what's needed
interface ContactSubmission {
  name: string       // Required for response
  email: string      // Required for response
  phone?: string     // Optional
  message: string    // Required for context
  // Don't collect:
  // - IP address (unless legally required)
  // - Browser fingerprint
  // - Unnecessary demographics
}
```

#### Data Retention

```sql
-- Automatic cleanup of old data
CREATE OR REPLACE FUNCTION cleanup_old_data()
RETURNS void AS $$
BEGIN
  -- Delete contact submissions older than 2 years
  DELETE FROM contact_submissions
  WHERE created_at < NOW() - INTERVAL '2 years';

  -- Delete unconfirmed newsletter signups older than 30 days
  DELETE FROM newsletter_subscribers
  WHERE confirmed = false
  AND created_at < NOW() - INTERVAL '30 days';

  -- Delete old rate limit records
  DELETE FROM rate_limits
  WHERE window_start < NOW() - INTERVAL '1 day';
END;
$$ LANGUAGE plpgsql;

-- Schedule daily cleanup
SELECT cron.schedule('cleanup-old-data', '0 3 * * *', 'SELECT cleanup_old_data()');
```

#### Right to Deletion

```typescript
// GDPR data deletion endpoint
async function deleteUserData(email: string): Promise<void> {
  // Delete from all tables containing user data
  await supabase.from('contact_submissions').delete().eq('email', email)
  await supabase.from('bookings').delete().eq('email', email)
  await supabase.from('newsletter_subscribers').delete().eq('email', email)

  // Log deletion for compliance
  await logGDPRAction('deletion', email)
}
```

---

## Part 5: Infrastructure Security

### Environment Variables

#### Never Commit Secrets

```gitignore
# .gitignore
.env
.env.local
.env.*.local
*.pem
*.key
```

#### Environment Variable Security

```typescript
// ✅ Access via import.meta.env (Vite)
const supabaseUrl = import.meta.env.VITE_SUPABASE_URL

// ✅ Only VITE_ prefixed vars are exposed to client
// Non-prefixed vars stay server-side only

// ❌ Never log secrets
console.log(import.meta.env.VITE_SUPABASE_ANON_KEY) // Bad!
```

#### Secret Rotation

```bash
# Rotate Supabase keys
# 1. Generate new key in Supabase dashboard
# 2. Update in hosting provider
# 3. Deploy
# 4. Revoke old key

# Rotate API keys
supabase secrets set OPENROUTER_API_KEY=new_key
# Deploy edge functions
supabase functions deploy
```

### Dependency Security

#### Regular Updates

```bash
# Check for vulnerabilities
npm audit

# Update dependencies
npm update

# Update to latest (careful with breaking changes)
npm outdated
npx npm-check-updates -u
npm install
```

#### Audit Schedule

```yaml
# GitHub Dependabot config (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Access Control

#### Principle of Least Privilege

```
Developer Access:
- GitHub: Write access to repository
- Vercel: Member (not Admin)
- Supabase: Developer role

Client Access:
- Admin dashboard only
- No direct database access
- No deployment access

Production:
- Secrets only in environment
- No direct database queries
- All changes through migrations
```

---

## Part 6: Security Checklist

### Pre-Launch Security Audit

#### Authentication
- [ ] Admin password meets strength requirements
- [ ] Password stored as bcrypt hash
- [ ] Session expires appropriately
- [ ] Failed login attempts logged

#### Authorization
- [ ] RLS enabled on all tables
- [ ] Policies tested for each role
- [ ] Admin routes protected
- [ ] API endpoints require auth where needed

#### Data Protection
- [ ] HTTPS enforced
- [ ] Security headers configured
- [ ] Sensitive data encrypted
- [ ] Input validated client and server side
- [ ] XSS prevention verified
- [ ] SQL injection impossible

#### Infrastructure
- [ ] Environment variables secured
- [ ] Secrets not in code
- [ ] Dependencies updated
- [ ] No known vulnerabilities

#### Compliance
- [ ] GDPR requirements met
- [ ] Privacy policy accurate
- [ ] Cookie consent implemented
- [ ] Data retention policies defined

### Monthly Security Tasks

- [ ] Review access logs
- [ ] Check for failed login attempts
- [ ] Update dependencies
- [ ] Review and rotate API keys
- [ ] Verify backups working
- [ ] Test restore procedure

### Annual Security Tasks

- [ ] Full security audit
- [ ] Penetration testing (optional)
- [ ] Review all policies
- [ ] Update security documentation
- [ ] Train client on security basics

---

## Part 7: Incident Response

### Security Incident Types

| Severity | Example | Response Time |
|----------|---------|---------------|
| Critical | Data breach, admin compromise | Immediate |
| High | Vulnerability discovered | 24 hours |
| Medium | Failed attack attempts | 1 week |
| Low | Minor misconfiguration | 1 month |

### Incident Response Steps

```
1. DETECT
   - Monitor logs
   - Set up alerts
   - User reports

2. CONTAIN
   - Revoke compromised credentials
   - Take affected systems offline if needed
   - Preserve evidence

3. ANALYZE
   - Determine scope
   - Identify root cause
   - Document timeline

4. REMEDIATE
   - Fix vulnerability
   - Rotate credentials
   - Update affected systems

5. RECOVER
   - Restore services
   - Verify fix
   - Monitor closely

6. DOCUMENT
   - Write incident report
   - Update procedures
   - Notify affected parties (GDPR: 72 hours)
```

### Emergency Contacts

Document for each project:
```
Security Incident Contact: [Your contact]
Supabase Support: support@supabase.io
Vercel Support: [Dashboard ticket]
Domain Registrar: [Support info]
Client Contact: [Client info]
```

---

## Part 8: Security Tools

### Testing Tools

| Tool | Purpose | Usage |
|------|---------|-------|
| OWASP ZAP | Vulnerability scanning | Monthly scans |
| Lighthouse | Security audit | Every deployment |
| npm audit | Dependency check | Before deployment |
| securityheaders.com | Header check | After deployment |
| SSL Labs | SSL configuration | After SSL changes |

### Browser Testing

```bash
# Check security headers
curl -I https://your-domain.de

# Check SSL configuration
# Visit: https://www.ssllabs.com/ssltest/

# Check security headers
# Visit: https://securityheaders.com/
```

### Automated Checks

```yaml
# Add to CI/CD pipeline
security-check:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - name: Run npm audit
      run: npm audit --audit-level=high

    - name: Run security linting
      run: npx eslint-plugin-security

    - name: Check for secrets in code
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
```

---

## Quick Reference

### Secure Coding Cheatsheet

```typescript
// ✅ DO
const { data } = await supabase.from('table').select().eq('id', id)
const sanitized = DOMPurify.sanitize(userInput)
if (!isValidEmail(email)) throw new Error('Invalid email')
const hash = await bcrypt.hash(password, 12)

// ❌ DON'T
const query = `SELECT * FROM table WHERE id = '${id}'`
element.innerHTML = userInput
eval(userInput)
localStorage.setItem('password', password)
console.log(apiKey)
```

### Security Headers Cheatsheet

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

*SECURITY.md v1.0 - Comprehensive security guide for coaching websites*
