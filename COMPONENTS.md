# Component Patterns Blueprint v2.0

## Overview

This document contains complete component implementations, patterns, and code examples for the coaching website blueprint. All components use TypeScript, React 19, and Tailwind CSS 4.

---

## UI Components (`src/components/ui/`)

### Button.tsx

Versatile button component with multiple variants and sizes.

```tsx
import { ReactNode, ButtonHTMLAttributes } from 'react'
import { Spinner } from './Spinner'
import clsx from 'clsx'

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  isLoading?: boolean
  leftIcon?: ReactNode
  rightIcon?: ReactNode
  fullWidth?: boolean
  children: ReactNode
}

export function Button({
  variant = 'primary',
  size = 'md',
  isLoading = false,
  leftIcon,
  rightIcon,
  fullWidth = false,
  children,
  className,
  disabled,
  ...props
}: ButtonProps) {
  const baseClasses = 'inline-flex items-center justify-center font-medium rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed'

  const variantClasses = {
    primary: 'bg-[var(--color-accent)] text-white hover:bg-[var(--color-accent-dark)] focus:ring-[var(--color-accent)] shadow-sm hover:shadow-md',
    secondary: 'bg-[var(--color-surface-secondary)] text-[var(--color-text-primary)] hover:bg-[var(--color-border)] focus:ring-[var(--color-accent)]',
    outline: 'border-2 border-[var(--color-border)] text-[var(--color-text-primary)] hover:border-[var(--color-accent)] hover:text-[var(--color-accent)] focus:ring-[var(--color-accent)]',
    ghost: 'text-[var(--color-text-primary)] hover:bg-[var(--color-surface-secondary)] focus:ring-[var(--color-accent)]',
    danger: 'bg-red-500 text-white hover:bg-red-600 focus:ring-red-500'
  }

  const sizeClasses = {
    sm: 'px-3 py-1.5 text-sm gap-1.5',
    md: 'px-4 py-2.5 text-base gap-2',
    lg: 'px-6 py-3 text-lg gap-2.5'
  }

  return (
    <button
      className={clsx(
        baseClasses,
        variantClasses[variant],
        sizeClasses[size],
        fullWidth && 'w-full',
        className
      )}
      disabled={disabled || isLoading}
      {...props}
    >
      {isLoading ? (
        <Spinner size="sm" className="mr-2" />
      ) : leftIcon ? (
        <span className="flex-shrink-0">{leftIcon}</span>
      ) : null}
      {children}
      {rightIcon && !isLoading && (
        <span className="flex-shrink-0">{rightIcon}</span>
      )}
    </button>
  )
}
```

**Usage Examples**:
```tsx
// Primary CTA
<Button variant="primary" size="lg">
  Kontakt aufnehmen
</Button>

// With icon
<Button variant="outline" leftIcon={<Plus className="w-4 h-4" />}>
  Hinzufuegen
</Button>

// Loading state
<Button variant="primary" isLoading>
  Speichern...
</Button>

// Danger action
<Button variant="danger" size="sm">
  <Trash2 className="w-4 h-4" />
  Loeschen
</Button>
```

---

### Card.tsx

Flexible card container with optional hover effects.

```tsx
import { ReactNode } from 'react'
import clsx from 'clsx'

interface CardProps {
  children: ReactNode
  className?: string
  hover?: boolean
  onClick?: () => void
  padding?: 'none' | 'sm' | 'md' | 'lg'
}

export function Card({
  children,
  className,
  hover = false,
  onClick,
  padding = 'md'
}: CardProps) {
  const paddingClasses = {
    none: '',
    sm: 'p-4',
    md: 'p-6',
    lg: 'p-8'
  }

  return (
    <div
      className={clsx(
        'bg-[var(--color-surface)] rounded-xl border border-[var(--color-border)]',
        paddingClasses[padding],
        hover && 'hover-card cursor-pointer',
        onClick && 'cursor-pointer',
        className
      )}
      onClick={onClick}
    >
      {children}
    </div>
  )
}
```

**Usage**:
```tsx
// Simple card
<Card>
  <h3>Title</h3>
  <p>Content here</p>
</Card>

// Clickable card with hover
<Card hover onClick={() => navigate('/details')}>
  <h3>Click me</h3>
</Card>

// Custom padding
<Card padding="lg" className="text-center">
  <h2>Featured</h2>
</Card>
```

---

### Input.tsx

Form input component with label, error state, and textarea support.

```tsx
import { InputHTMLAttributes, TextareaHTMLAttributes, forwardRef } from 'react'
import clsx from 'clsx'

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string
  error?: string
  helperText?: string
}

interface TextareaProps extends TextareaHTMLAttributes<HTMLTextAreaElement> {
  label?: string
  error?: string
  helperText?: string
}

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, helperText, className, id, ...props }, ref) => {
    const inputId = id || `input-${Math.random().toString(36).substr(2, 9)}`

    return (
      <div className="w-full">
        {label && (
          <label
            htmlFor={inputId}
            className="block text-sm font-medium text-[var(--color-text-primary)] mb-1.5"
          >
            {label}
          </label>
        )}
        <input
          ref={ref}
          id={inputId}
          className={clsx(
            'w-full px-4 py-3 rounded-xl border bg-[var(--color-surface)] text-[var(--color-text-primary)]',
            'transition-all duration-200',
            'focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)] focus:border-transparent',
            'placeholder:text-[var(--color-text-tertiary)]',
            error
              ? 'border-red-500 focus:ring-red-500'
              : 'border-[var(--color-border)]',
            className
          )}
          {...props}
        />
        {error && (
          <p className="mt-1.5 text-sm text-red-500">{error}</p>
        )}
        {helperText && !error && (
          <p className="mt-1.5 text-sm text-[var(--color-text-tertiary)]">{helperText}</p>
        )}
      </div>
    )
  }
)

export const Textarea = forwardRef<HTMLTextAreaElement, TextareaProps>(
  ({ label, error, helperText, className, id, rows = 4, ...props }, ref) => {
    const textareaId = id || `textarea-${Math.random().toString(36).substr(2, 9)}`

    return (
      <div className="w-full">
        {label && (
          <label
            htmlFor={textareaId}
            className="block text-sm font-medium text-[var(--color-text-primary)] mb-1.5"
          >
            {label}
          </label>
        )}
        <textarea
          ref={ref}
          id={textareaId}
          rows={rows}
          className={clsx(
            'w-full px-4 py-3 rounded-xl border bg-[var(--color-surface)] text-[var(--color-text-primary)]',
            'transition-all duration-200 resize-y',
            'focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)] focus:border-transparent',
            'placeholder:text-[var(--color-text-tertiary)]',
            error
              ? 'border-red-500 focus:ring-red-500'
              : 'border-[var(--color-border)]',
            className
          )}
          {...props}
        />
        {error && (
          <p className="mt-1.5 text-sm text-red-500">{error}</p>
        )}
        {helperText && !error && (
          <p className="mt-1.5 text-sm text-[var(--color-text-tertiary)]">{helperText}</p>
        )}
      </div>
    )
  }
)

Input.displayName = 'Input'
Textarea.displayName = 'Textarea'
```

**Usage**:
```tsx
// Basic input
<Input
  label="E-Mail"
  type="email"
  placeholder="ihre@email.de"
  required
/>

// With error
<Input
  label="Name"
  value={name}
  onChange={e => setName(e.target.value)}
  error={errors.name}
/>

// Textarea
<Textarea
  label="Nachricht"
  rows={6}
  placeholder="Ihre Nachricht..."
/>
```

---

### Modal.tsx

Accessible modal dialog with backdrop, close handlers, and size variants.

```tsx
import { ReactNode, useEffect, useCallback } from 'react'
import { X } from 'lucide-react'
import clsx from 'clsx'

interface ModalProps {
  isOpen: boolean
  onClose: () => void
  title?: string
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  children: ReactNode
  showCloseButton?: boolean
}

export function Modal({
  isOpen,
  onClose,
  title,
  size = 'md',
  children,
  showCloseButton = true
}: ModalProps) {
  // Close on Escape key
  const handleKeyDown = useCallback((e: KeyboardEvent) => {
    if (e.key === 'Escape') onClose()
  }, [onClose])

  useEffect(() => {
    if (isOpen) {
      document.addEventListener('keydown', handleKeyDown)
      document.body.style.overflow = 'hidden'
    }
    return () => {
      document.removeEventListener('keydown', handleKeyDown)
      document.body.style.overflow = ''
    }
  }, [isOpen, handleKeyDown])

  if (!isOpen) return null

  const sizeClasses = {
    sm: 'max-w-sm',
    md: 'max-w-lg',
    lg: 'max-w-2xl',
    xl: 'max-w-4xl',
    full: 'max-w-[95vw]'
  }

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4">
      {/* Backdrop */}
      <div
        className="fixed inset-0 bg-black/50 backdrop-blur-sm animate-fade-in"
        onClick={onClose}
      />

      {/* Modal content */}
      <div
        className={clsx(
          'relative w-full bg-[var(--color-surface)] rounded-2xl shadow-elevated',
          'max-h-[90vh] overflow-auto',
          'animate-scale-in',
          sizeClasses[size]
        )}
        onClick={e => e.stopPropagation()}
      >
        {/* Header */}
        {(title || showCloseButton) && (
          <div className="sticky top-0 flex items-center justify-between p-6 pb-4 border-b border-[var(--color-border)] bg-[var(--color-surface)] z-10">
            {title && (
              <h2 className="text-xl font-semibold text-[var(--color-text-primary)]">
                {title}
              </h2>
            )}
            {showCloseButton && (
              <button
                onClick={onClose}
                className="p-2 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors"
                aria-label="Schliessen"
              >
                <X className="w-5 h-5 text-[var(--color-text-secondary)]" />
              </button>
            )}
          </div>
        )}

        {/* Body */}
        <div className="p-6">
          {children}
        </div>
      </div>
    </div>
  )
}
```

**Usage**:
```tsx
const [isOpen, setIsOpen] = useState(false)

<Button onClick={() => setIsOpen(true)}>Open Modal</Button>

<Modal
  isOpen={isOpen}
  onClose={() => setIsOpen(false)}
  title="Edit Item"
  size="lg"
>
  <form>
    <Input label="Name" />
    <div className="flex gap-3 mt-6">
      <Button variant="primary">Save</Button>
      <Button variant="secondary" onClick={() => setIsOpen(false)}>Cancel</Button>
    </div>
  </form>
</Modal>
```

---

### Toast.tsx & ToastContext

Toast notification system with multiple types.

```tsx
// ToastContext.tsx
import { createContext, useContext, useState, useCallback, ReactNode } from 'react'

interface Toast {
  id: string
  type: 'success' | 'error' | 'info' | 'warning'
  message: string
}

interface ToastContextValue {
  toasts: Toast[]
  showToast: (message: string, type?: Toast['type']) => void
  removeToast: (id: string) => void
}

const ToastContext = createContext<ToastContextValue | undefined>(undefined)

export function ToastProvider({ children }: { children: ReactNode }) {
  const [toasts, setToasts] = useState<Toast[]>([])

  const showToast = useCallback((message: string, type: Toast['type'] = 'info') => {
    const id = Math.random().toString(36).substr(2, 9)
    setToasts(prev => [...prev, { id, type, message }])

    // Auto-remove after 5 seconds
    setTimeout(() => {
      setToasts(prev => prev.filter(t => t.id !== id))
    }, 5000)
  }, [])

  const removeToast = useCallback((id: string) => {
    setToasts(prev => prev.filter(t => t.id !== id))
  }, [])

  return (
    <ToastContext.Provider value={{ toasts, showToast, removeToast }}>
      {children}
    </ToastContext.Provider>
  )
}

export function useToast() {
  const context = useContext(ToastContext)
  if (!context) throw new Error('useToast must be used within ToastProvider')
  return context
}

// ToastContainer.tsx - Renders the toasts
import { useToast } from '../contexts'
import { CheckCircle, XCircle, Info, AlertTriangle, X } from 'lucide-react'
import clsx from 'clsx'

export function ToastContainer() {
  const { toasts, removeToast } = useToast()

  if (toasts.length === 0) return null

  const icons = {
    success: CheckCircle,
    error: XCircle,
    info: Info,
    warning: AlertTriangle
  }

  const colors = {
    success: 'bg-green-50 border-green-200 text-green-800 dark:bg-green-900/20 dark:border-green-800 dark:text-green-200',
    error: 'bg-red-50 border-red-200 text-red-800 dark:bg-red-900/20 dark:border-red-800 dark:text-red-200',
    info: 'bg-blue-50 border-blue-200 text-blue-800 dark:bg-blue-900/20 dark:border-blue-800 dark:text-blue-200',
    warning: 'bg-yellow-50 border-yellow-200 text-yellow-800 dark:bg-yellow-900/20 dark:border-yellow-800 dark:text-yellow-200'
  }

  return (
    <div className="fixed bottom-4 right-4 z-50 flex flex-col gap-2">
      {toasts.map(toast => {
        const Icon = icons[toast.type]
        return (
          <div
            key={toast.id}
            className={clsx(
              'flex items-center gap-3 px-4 py-3 rounded-lg border shadow-md animate-slide-left',
              colors[toast.type]
            )}
          >
            <Icon className="w-5 h-5 flex-shrink-0" />
            <p className="text-sm font-medium">{toast.message}</p>
            <button
              onClick={() => removeToast(toast.id)}
              className="ml-2 p-1 rounded hover:bg-black/10 transition-colors"
            >
              <X className="w-4 h-4" />
            </button>
          </div>
        )
      })}
    </div>
  )
}
```

**Usage**:
```tsx
const { showToast } = useToast()

// Success message
showToast('Erfolgreich gespeichert', 'success')

// Error message
showToast('Fehler beim Speichern', 'error')

// Info message
showToast('Neue Nachricht eingegangen', 'info')
```

---

### Spinner.tsx

Loading indicator with size variants.

```tsx
import clsx from 'clsx'

interface SpinnerProps {
  size?: 'sm' | 'md' | 'lg'
  className?: string
}

export function Spinner({ size = 'md', className }: SpinnerProps) {
  const sizeClasses = {
    sm: 'w-4 h-4',
    md: 'w-6 h-6',
    lg: 'w-10 h-10'
  }

  return (
    <svg
      className={clsx('animate-spin', sizeClasses[size], className)}
      viewBox="0 0 24 24"
      fill="none"
    >
      <circle
        className="opacity-25"
        cx="12"
        cy="12"
        r="10"
        stroke="currentColor"
        strokeWidth="4"
      />
      <path
        className="opacity-75"
        fill="currentColor"
        d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
      />
    </svg>
  )
}
```

---

### AnimateOnScroll.tsx

Intersection Observer wrapper for scroll-triggered animations.

```tsx
import { ReactNode, useRef, useEffect, useState } from 'react'
import clsx from 'clsx'

interface AnimateOnScrollProps {
  children: ReactNode
  animation?: 'fade-in' | 'slide-up' | 'slide-left' | 'slide-right' | 'scale-in' | 'blur-in'
  delay?: number  // 0-6
  threshold?: number
  className?: string
  once?: boolean  // Only animate once (default true)
}

export function AnimateOnScroll({
  children,
  animation = 'slide-up',
  delay = 0,
  threshold = 0.1,
  className,
  once = true
}: AnimateOnScrollProps) {
  const ref = useRef<HTMLDivElement>(null)
  const [isVisible, setIsVisible] = useState(false)

  useEffect(() => {
    const element = ref.current
    if (!element) return

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsVisible(true)
          if (once) observer.unobserve(element)
        } else if (!once) {
          setIsVisible(false)
        }
      },
      { threshold, rootMargin: '0px 0px -50px 0px' }
    )

    observer.observe(element)
    return () => observer.disconnect()
  }, [threshold, once])

  const animationClasses = {
    'fade-in': 'animate-fade-in',
    'slide-up': 'animate-slide-up',
    'slide-left': 'animate-slide-left',
    'slide-right': 'animate-slide-right',
    'scale-in': 'animate-scale-in',
    'blur-in': 'animate-blur-in'
  }

  const delayClasses = ['', 'animate-delay-1', 'animate-delay-2', 'animate-delay-3', 'animate-delay-4', 'animate-delay-5', 'animate-delay-6']

  return (
    <div
      ref={ref}
      className={clsx(
        'opacity-0',  // Hidden by default
        isVisible && [animationClasses[animation], delayClasses[delay], 'animate-fill-forwards'],
        className
      )}
    >
      {children}
    </div>
  )
}
```

**Usage**:
```tsx
// Single element
<AnimateOnScroll animation="slide-up">
  <Card>Content</Card>
</AnimateOnScroll>

// Staggered list
{items.map((item, index) => (
  <AnimateOnScroll key={item.id} animation="slide-up" delay={Math.min(index, 6)}>
    <Card>{item.title}</Card>
  </AnimateOnScroll>
))}
```

---

### Chatbot.tsx

Floating AI chat widget with message history.

```tsx
import { useState, useRef, useEffect } from 'react'
import { MessageCircle, X, Send, Loader2 } from 'lucide-react'
import { useLanguage } from '../contexts'

interface Message {
  role: 'user' | 'assistant'
  content: string
}

export function Chatbot() {
  const { language } = useLanguage()
  const [isOpen, setIsOpen] = useState(false)
  const [messages, setMessages] = useState<Message[]>([])
  const [input, setInput] = useState('')
  const [isLoading, setIsLoading] = useState(false)
  const messagesEndRef = useRef<HTMLDivElement>(null)

  // Load history from localStorage
  useEffect(() => {
    const saved = localStorage.getItem('chatbot_history')
    if (saved) {
      try {
        setMessages(JSON.parse(saved))
      } catch {}
    }
  }, [])

  // Save history
  useEffect(() => {
    if (messages.length > 0) {
      localStorage.setItem('chatbot_history', JSON.stringify(messages.slice(-20)))
    }
  }, [messages])

  // Scroll to bottom
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' })
  }, [messages])

  async function sendMessage() {
    if (!input.trim() || isLoading) return

    const userMessage = input.trim()
    setInput('')
    setMessages(prev => [...prev, { role: 'user', content: userMessage }])
    setIsLoading(true)

    try {
      const response = await fetch(`${import.meta.env.VITE_SUPABASE_URL}/functions/v1/chat`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${import.meta.env.VITE_SUPABASE_ANON_KEY}`
        },
        body: JSON.stringify({
          message: userMessage,
          history: messages.slice(-10),
          language
        })
      })

      const data = await response.json()

      if (data.success && data.message) {
        setMessages(prev => [...prev, { role: 'assistant', content: data.message }])
      } else {
        throw new Error(data.error || 'Unknown error')
      }
    } catch (error) {
      setMessages(prev => [...prev, {
        role: 'assistant',
        content: language === 'de'
          ? 'Entschuldigung, es ist ein Fehler aufgetreten. Bitte versuchen Sie es spaeter erneut.'
          : 'Sorry, an error occurred. Please try again later.'
      }])
    } finally {
      setIsLoading(false)
    }
  }

  // Collapsed state - just the button
  if (!isOpen) {
    return (
      <button
        onClick={() => setIsOpen(true)}
        className="fixed bottom-6 right-6 z-40 w-14 h-14 rounded-full bg-[var(--color-accent)] text-white shadow-lg hover:bg-[var(--color-accent-dark)] transition-all hover:scale-105"
        aria-label={language === 'de' ? 'Chat oeffnen' : 'Open chat'}
      >
        <MessageCircle className="w-6 h-6 mx-auto" />
      </button>
    )
  }

  // Expanded state - chat window
  return (
    <div className="fixed bottom-6 right-6 z-40 w-80 sm:w-96 max-h-[500px] flex flex-col bg-[var(--color-surface)] rounded-2xl shadow-elevated border border-[var(--color-border)] animate-scale-in">
      {/* Header */}
      <div className="flex items-center justify-between p-4 border-b border-[var(--color-border)]">
        <div className="flex items-center gap-2">
          <div className="w-3 h-3 rounded-full bg-green-500" />
          <span className="font-medium text-[var(--color-text-primary)]">
            {language === 'de' ? 'Assistent' : 'Assistant'}
          </span>
        </div>
        <button
          onClick={() => setIsOpen(false)}
          className="p-1 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors"
        >
          <X className="w-5 h-5 text-[var(--color-text-secondary)]" />
        </button>
      </div>

      {/* Messages */}
      <div className="flex-1 overflow-y-auto p-4 space-y-3 min-h-[200px] max-h-[300px]">
        {messages.length === 0 && (
          <p className="text-center text-[var(--color-text-tertiary)] text-sm">
            {language === 'de'
              ? 'Wie kann ich Ihnen helfen?'
              : 'How can I help you?'}
          </p>
        )}
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}
          >
            <div
              className={`max-w-[80%] px-4 py-2 rounded-2xl text-sm ${
                msg.role === 'user'
                  ? 'bg-[var(--color-accent)] text-white'
                  : 'bg-[var(--color-surface-secondary)] text-[var(--color-text-primary)]'
              }`}
            >
              {msg.content}
            </div>
          </div>
        ))}
        {isLoading && (
          <div className="flex justify-start">
            <div className="bg-[var(--color-surface-secondary)] px-4 py-2 rounded-2xl">
              <Loader2 className="w-4 h-4 animate-spin text-[var(--color-text-secondary)]" />
            </div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>

      {/* Input */}
      <div className="p-4 border-t border-[var(--color-border)]">
        <form
          onSubmit={e => { e.preventDefault(); sendMessage() }}
          className="flex gap-2"
        >
          <input
            type="text"
            value={input}
            onChange={e => setInput(e.target.value)}
            placeholder={language === 'de' ? 'Nachricht eingeben...' : 'Type a message...'}
            className="flex-1 px-4 py-2 rounded-xl border border-[var(--color-border)] bg-[var(--color-surface)] text-[var(--color-text-primary)] text-sm focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)]"
            disabled={isLoading}
          />
          <button
            type="submit"
            disabled={!input.trim() || isLoading}
            className="p-2 rounded-xl bg-[var(--color-accent)] text-white disabled:opacity-50 hover:bg-[var(--color-accent-dark)] transition-colors"
          >
            <Send className="w-5 h-5" />
          </button>
        </form>
      </div>
    </div>
  )
}
```

---

### CookieBanner.tsx

GDPR-compliant cookie consent banner.

```tsx
import { useState, useEffect } from 'react'
import { useLanguage } from '../contexts'
import { Button } from './Button'
import { Link } from '../lib/router'

export function CookieBanner() {
  const { language } = useLanguage()
  const [isVisible, setIsVisible] = useState(false)

  useEffect(() => {
    const consent = localStorage.getItem('cookie-consent')
    if (!consent) {
      // Small delay for better UX
      setTimeout(() => setIsVisible(true), 1000)
    }
  }, [])

  function handleAccept() {
    localStorage.setItem('cookie-consent', 'accepted')
    setIsVisible(false)
  }

  function handleReject() {
    localStorage.setItem('cookie-consent', 'rejected')
    setIsVisible(false)
  }

  if (!isVisible) return null

  const content = {
    de: {
      title: 'Cookie-Einstellungen',
      text: 'Wir verwenden Cookies, um Ihnen die beste Erfahrung auf unserer Website zu bieten. Einige Cookies sind notwendig fuer den Betrieb der Website, waehrend andere uns helfen, die Website zu verbessern.',
      accept: 'Alle akzeptieren',
      reject: 'Nur notwendige',
      privacy: 'Datenschutz'
    },
    en: {
      title: 'Cookie Settings',
      text: 'We use cookies to provide you with the best experience on our website. Some cookies are necessary for the operation of the site, while others help us improve it.',
      accept: 'Accept All',
      reject: 'Essential Only',
      privacy: 'Privacy Policy'
    }
  }

  const t = content[language]

  return (
    <div className="fixed bottom-0 left-0 right-0 z-50 p-4 bg-[var(--color-surface)]/95 backdrop-blur-sm border-t border-[var(--color-border)] animate-slide-up safe-bottom">
      <div className="max-w-4xl mx-auto">
        <div className="flex flex-col sm:flex-row items-start sm:items-center gap-4">
          <div className="flex-1">
            <h3 className="font-semibold text-[var(--color-text-primary)] mb-1">
              {t.title}
            </h3>
            <p className="text-sm text-[var(--color-text-secondary)]">
              {t.text}{' '}
              <Link href="/datenschutz" className="text-[var(--color-accent)] hover:underline">
                {t.privacy}
              </Link>
            </p>
          </div>
          <div className="flex gap-3 w-full sm:w-auto">
            <Button variant="outline" size="sm" onClick={handleReject} className="flex-1 sm:flex-none">
              {t.reject}
            </Button>
            <Button variant="primary" size="sm" onClick={handleAccept} className="flex-1 sm:flex-none">
              {t.accept}
            </Button>
          </div>
        </div>
      </div>
    </div>
  )
}
```

---

## Layout Components (`src/components/layout/`)

### Header.tsx

Responsive navigation header with mobile menu.

```tsx
import { useState, useEffect } from 'react'
import { Menu, X, Moon, Sun, Globe } from 'lucide-react'
import { Link, useRouter } from '../../lib/router'
import { useTheme, useLanguage, useSiteContent } from '../../contexts'

export function Header() {
  const { route } = useRouter()
  const { theme, toggleTheme } = useTheme()
  const { language, setLanguage } = useLanguage()
  const { getContent } = useSiteContent()
  const [isMenuOpen, setIsMenuOpen] = useState(false)
  const [isScrolled, setIsScrolled] = useState(false)

  // Track scroll for header styling
  useEffect(() => {
    const handleScroll = () => setIsScrolled(window.scrollY > 20)
    window.addEventListener('scroll', handleScroll)
    return () => window.removeEventListener('scroll', handleScroll)
  }, [])

  // Close menu on route change
  useEffect(() => {
    setIsMenuOpen(false)
  }, [route.path])

  const navItems = [
    { href: '/', label: { de: 'Start', en: 'Home' } },
    { href: '/ueber-mich', label: { de: 'Ueber mich', en: 'About' } },
    { href: '/angebote', label: { de: 'Angebote', en: 'Services' } },
    { href: '/veranstaltungen', label: { de: 'Veranstaltungen', en: 'Events' } },
    { href: '/blog', label: { de: 'Blog', en: 'Blog' } },
    { href: '/kontakt', label: { de: 'Kontakt', en: 'Contact' } }
  ]

  const isActive = (href: string) => {
    if (href === '/') return route.path === '/'
    return route.path.startsWith(href)
  }

  return (
    <>
      <header
        className={`fixed top-0 left-0 right-0 z-40 transition-all duration-300 ${
          isScrolled
            ? 'bg-[var(--color-surface)]/95 backdrop-blur-md shadow-soft'
            : 'bg-transparent'
        }`}
      >
        <nav className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex items-center justify-between h-16 md:h-20">
            {/* Logo */}
            <Link href="/" className="flex-shrink-0">
              <span className="text-xl font-display font-semibold text-[var(--color-text-primary)]">
                {getContent('meta.site_title')}
              </span>
            </Link>

            {/* Desktop Navigation */}
            <div className="hidden md:flex items-center gap-8">
              {navItems.map(item => (
                <Link
                  key={item.href}
                  href={item.href}
                  className={`text-sm font-medium transition-colors ${
                    isActive(item.href)
                      ? 'text-[var(--color-accent)]'
                      : 'text-[var(--color-text-secondary)] hover:text-[var(--color-text-primary)]'
                  }`}
                >
                  {item.label[language]}
                </Link>
              ))}
            </div>

            {/* Actions */}
            <div className="flex items-center gap-2">
              {/* Language toggle */}
              <button
                onClick={() => setLanguage(language === 'de' ? 'en' : 'de')}
                className="p-2 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors"
                aria-label="Toggle language"
              >
                <span className="text-sm font-medium text-[var(--color-text-secondary)]">
                  {language.toUpperCase()}
                </span>
              </button>

              {/* Theme toggle */}
              <button
                onClick={toggleTheme}
                className="p-2 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors"
                aria-label="Toggle theme"
              >
                {theme === 'dark' ? (
                  <Sun className="w-5 h-5 text-[var(--color-text-secondary)]" />
                ) : (
                  <Moon className="w-5 h-5 text-[var(--color-text-secondary)]" />
                )}
              </button>

              {/* Mobile menu button */}
              <button
                onClick={() => setIsMenuOpen(!isMenuOpen)}
                className="md:hidden p-2 rounded-lg hover:bg-[var(--color-surface-secondary)] transition-colors"
                aria-label="Toggle menu"
              >
                {isMenuOpen ? (
                  <X className="w-6 h-6 text-[var(--color-text-primary)]" />
                ) : (
                  <Menu className="w-6 h-6 text-[var(--color-text-primary)]" />
                )}
              </button>
            </div>
          </div>
        </nav>
      </header>

      {/* Mobile Menu Overlay */}
      {isMenuOpen && (
        <div className="fixed inset-0 z-30 md:hidden">
          <div className="fixed inset-0 bg-black/50" onClick={() => setIsMenuOpen(false)} />
          <div className="fixed right-0 top-0 bottom-0 w-72 bg-[var(--color-surface)] shadow-elevated animate-slide-left">
            <div className="pt-20 px-6 space-y-2">
              {navItems.map(item => (
                <Link
                  key={item.href}
                  href={item.href}
                  className={`block py-3 px-4 rounded-lg font-medium transition-colors ${
                    isActive(item.href)
                      ? 'bg-[var(--color-surface-secondary)] text-[var(--color-accent)]'
                      : 'text-[var(--color-text-primary)] hover:bg-[var(--color-surface-secondary)]'
                  }`}
                  onClick={() => setIsMenuOpen(false)}
                >
                  {item.label[language]}
                </Link>
              ))}
            </div>
          </div>
        </div>
      )}

      {/* Spacer for fixed header */}
      <div className="h-16 md:h-20" />
    </>
  )
}
```

---

### Footer.tsx

Multi-column footer with newsletter signup.

```tsx
import { useState } from 'react'
import { Link } from '../../lib/router'
import { useLanguage, useSiteContent, useToast } from '../../contexts'
import { supabase } from '../../lib/supabase'
import { Mail, Phone, MapPin, Linkedin, Instagram } from 'lucide-react'
import { Button } from '../ui/Button'
import { Input } from '../ui/Input'

export function Footer() {
  const { language } = useLanguage()
  const { getContent } = useSiteContent()
  const { showToast } = useToast()
  const [email, setEmail] = useState('')
  const [isSubmitting, setIsSubmitting] = useState(false)

  async function handleNewsletterSubmit(e: React.FormEvent) {
    e.preventDefault()
    if (!email.trim()) return

    setIsSubmitting(true)
    try {
      const { error } = await supabase
        .from('newsletter_subscribers')
        .insert({ email: email.trim(), language })

      if (error) {
        if (error.code === '23505') {
          showToast(language === 'de' ? 'Sie sind bereits angemeldet' : 'You are already subscribed', 'info')
        } else {
          throw error
        }
      } else {
        showToast(
          language === 'de' ? 'Erfolgreich angemeldet!' : 'Successfully subscribed!',
          'success'
        )
        setEmail('')
      }
    } catch {
      showToast(
        language === 'de' ? 'Fehler bei der Anmeldung' : 'Subscription failed',
        'error'
      )
    } finally {
      setIsSubmitting(false)
    }
  }

  const currentYear = new Date().getFullYear()

  return (
    <footer className="bg-[var(--color-surface-secondary)] border-t border-[var(--color-border)]">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-16">
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-12">
          {/* Column 1: About */}
          <div>
            <h3 className="font-display text-xl font-semibold text-[var(--color-text-primary)] mb-4">
              {getContent('meta.site_title')}
            </h3>
            <p className="text-[var(--color-text-secondary)] text-sm leading-relaxed mb-4">
              {getContent('footer.tagline')}
            </p>
          </div>

          {/* Column 2: Navigation */}
          <div>
            <h4 className="font-semibold text-[var(--color-text-primary)] mb-4">
              {language === 'de' ? 'Navigation' : 'Navigation'}
            </h4>
            <ul className="space-y-2">
              <li><Link href="/ueber-mich" className="text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)]">{language === 'de' ? 'Ueber mich' : 'About'}</Link></li>
              <li><Link href="/angebote" className="text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)]">{language === 'de' ? 'Angebote' : 'Services'}</Link></li>
              <li><Link href="/veranstaltungen" className="text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)]">{language === 'de' ? 'Veranstaltungen' : 'Events'}</Link></li>
              <li><Link href="/blog" className="text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)]">Blog</Link></li>
              <li><Link href="/kontakt" className="text-sm text-[var(--color-text-secondary)] hover:text-[var(--color-accent)]">{language === 'de' ? 'Kontakt' : 'Contact'}</Link></li>
            </ul>
          </div>

          {/* Column 3: Contact */}
          <div>
            <h4 className="font-semibold text-[var(--color-text-primary)] mb-4">
              {language === 'de' ? 'Kontakt' : 'Contact'}
            </h4>
            <ul className="space-y-3">
              <li className="flex items-start gap-2 text-sm text-[var(--color-text-secondary)]">
                <Mail className="w-4 h-4 mt-0.5 text-[var(--color-accent)]" />
                <span>{getContent('contact.email')}</span>
              </li>
              <li className="flex items-start gap-2 text-sm text-[var(--color-text-secondary)]">
                <Phone className="w-4 h-4 mt-0.5 text-[var(--color-accent)]" />
                <span>{getContent('contact.phone')}</span>
              </li>
              <li className="flex items-start gap-2 text-sm text-[var(--color-text-secondary)]">
                <MapPin className="w-4 h-4 mt-0.5 text-[var(--color-accent)]" />
                <span>{getContent('contact.address')}</span>
              </li>
            </ul>
          </div>

          {/* Column 4: Newsletter */}
          <div>
            <h4 className="font-semibold text-[var(--color-text-primary)] mb-4">
              Newsletter
            </h4>
            <p className="text-sm text-[var(--color-text-secondary)] mb-4">
              {language === 'de'
                ? 'Bleiben Sie auf dem Laufenden mit unseren neuesten Updates.'
                : 'Stay up to date with our latest updates.'}
            </p>
            <form onSubmit={handleNewsletterSubmit} className="flex gap-2">
              <Input
                type="email"
                value={email}
                onChange={e => setEmail(e.target.value)}
                placeholder={language === 'de' ? 'Ihre E-Mail' : 'Your email'}
                className="flex-1 text-sm"
                required
              />
              <Button type="submit" variant="primary" size="sm" isLoading={isSubmitting}>
                {language === 'de' ? 'Anmelden' : 'Subscribe'}
              </Button>
            </form>
          </div>
        </div>

        {/* Bottom */}
        <div className="mt-12 pt-8 border-t border-[var(--color-border)] flex flex-col sm:flex-row items-center justify-between gap-4">
          <p className="text-sm text-[var(--color-text-tertiary)]">
            {currentYear} {getContent('meta.site_title')}. {getContent('footer.copyright')}
          </p>
          <div className="flex items-center gap-6">
            <Link href="/impressum" className="text-sm text-[var(--color-text-tertiary)] hover:text-[var(--color-accent)]">
              Impressum
            </Link>
            <Link href="/datenschutz" className="text-sm text-[var(--color-text-tertiary)] hover:text-[var(--color-accent)]">
              {language === 'de' ? 'Datenschutz' : 'Privacy'}
            </Link>
          </div>
        </div>
      </div>
    </footer>
  )
}
```

---

### Container.tsx

Max-width wrapper with consistent padding.

```tsx
import { ReactNode } from 'react'
import clsx from 'clsx'

interface ContainerProps {
  children: ReactNode
  size?: 'narrow' | 'default' | 'wide'
  className?: string
}

export function Container({ children, size = 'default', className }: ContainerProps) {
  const sizeClasses = {
    narrow: 'max-w-3xl',   // 768px
    default: 'max-w-5xl', // 1024px
    wide: 'max-w-7xl'     // 1280px
  }

  return (
    <div className={clsx(
      'mx-auto px-4 sm:px-6 lg:px-8',
      sizeClasses[size],
      className
    )}>
      {children}
    </div>
  )
}
```

---

## Section Components (`src/components/sections/`)

### Hero.tsx

```tsx
import { useLanguage, useSiteContent, useImages } from '../../contexts'
import { Link } from '../../lib/router'
import { Button } from '../ui/Button'
import { ArrowRight } from 'lucide-react'

export function Hero() {
  const { language } = useLanguage()
  const { getContent } = useSiteContent()
  const { getImagesBySection } = useImages()

  const heroImage = getImagesBySection('homepage-hero')[0]

  return (
    <section className="relative min-h-[80vh] flex items-center py-16 md:py-24 overflow-hidden">
      {/* Background gradient */}
      <div className="absolute inset-0 bg-gradient-to-br from-[var(--color-secondary)]/20 to-[var(--color-surface)]" />

      <div className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid md:grid-cols-2 gap-12 items-center">
          {/* Content */}
          <div className="text-center md:text-left">
            <h1 className="hero-animate font-display text-4xl sm:text-5xl lg:text-6xl font-semibold text-[var(--color-text-primary)] mb-6 leading-tight">
              {getContent('hero.title')}
            </h1>
            <p className="hero-animate text-lg sm:text-xl text-[var(--color-text-secondary)] mb-8 leading-relaxed" style={{ animationDelay: '0.1s' }}>
              {getContent('hero.subtitle')}
            </p>
            <div className="hero-animate flex flex-col sm:flex-row gap-4 justify-center md:justify-start" style={{ animationDelay: '0.2s' }}>
              <Link href="/kontakt">
                <Button variant="primary" size="lg" rightIcon={<ArrowRight className="w-5 h-5" />}>
                  {getContent('hero.cta_primary')}
                </Button>
              </Link>
              <Link href="/angebote">
                <Button variant="outline" size="lg">
                  {getContent('hero.cta_secondary')}
                </Button>
              </Link>
            </div>
          </div>

          {/* Image */}
          {heroImage && (
            <div className="hero-animate hidden md:block" style={{ animationDelay: '0.3s' }}>
              <img
                src={heroImage.src}
                alt={language === 'de' ? heroImage.alt_de : heroImage.alt_en}
                className="w-full h-auto rounded-2xl shadow-elevated"
              />
            </div>
          )}
        </div>
      </div>
    </section>
  )
}
```

---

### Services.tsx

```tsx
import { useState, useEffect } from 'react'
import { useLanguage, useSiteContent } from '../../contexts'
import { supabase } from '../../lib/supabase'
import { Link } from '../../lib/router'
import { Container } from '../layout/Container'
import { Card } from '../ui/Card'
import { AnimateOnScroll } from '../ui/AnimateOnScroll'
import { ArrowRight } from 'lucide-react'
import type { Service } from '../../types/database'

export function Services() {
  const { language } = useLanguage()
  const { getContent } = useSiteContent()
  const [services, setServices] = useState<Service[]>([])

  useEffect(() => {
    async function fetchServices() {
      const { data } = await supabase
        .from('services')
        .select('*')
        .eq('is_active', true)
        .order('display_order')
        .limit(6)

      setServices(data || [])
    }
    fetchServices()
  }, [])

  if (services.length === 0) return null

  return (
    <section id="services" className="py-16 md:py-24 bg-[var(--color-surface-secondary)]">
      <Container>
        <AnimateOnScroll animation="slide-up">
          <div className="text-center mb-12">
            <h2 className="font-display text-3xl md:text-4xl font-semibold text-[var(--color-text-primary)] mb-4">
              {getContent('services.title')}
            </h2>
            <p className="text-lg text-[var(--color-text-secondary)] max-w-2xl mx-auto">
              {getContent('services.subtitle')}
            </p>
          </div>
        </AnimateOnScroll>

        <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {services.map((service, index) => (
            <AnimateOnScroll key={service.id} animation="slide-up" delay={Math.min(index, 5)}>
              <Link href={`/angebote/${service.slug}`}>
                <Card hover className="h-full flex flex-col">
                  {service.image && (
                    <img
                      src={service.image}
                      alt={language === 'de' ? service.title_de : service.title_en}
                      className="w-full h-48 object-cover rounded-t-xl -mt-6 -mx-6 mb-4"
                      style={{ width: 'calc(100% + 48px)' }}
                    />
                  )}
                  <h3 className="font-display text-xl font-semibold text-[var(--color-text-primary)] mb-2">
                    {language === 'de' ? service.title_de : service.title_en}
                  </h3>
                  <p className="text-[var(--color-text-secondary)] mb-4 flex-1">
                    {language === 'de' ? service.short_description_de : service.short_description_en}
                  </p>
                  <div className="flex items-center justify-between">
                    {service.price && (
                      <span className="text-[var(--color-accent)] font-semibold">
                        ab {service.price} EUR
                      </span>
                    )}
                    <span className="text-[var(--color-accent)] flex items-center gap-1 text-sm font-medium">
                      {language === 'de' ? 'Mehr erfahren' : 'Learn more'}
                      <ArrowRight className="w-4 h-4" />
                    </span>
                  </div>
                </Card>
              </Link>
            </AnimateOnScroll>
          ))}
        </div>

        <AnimateOnScroll animation="fade-in" delay={3}>
          <div className="text-center mt-10">
            <Link href="/angebote">
              <span className="text-[var(--color-accent)] font-medium hover:underline">
                {language === 'de' ? 'Alle Angebote ansehen' : 'View all services'} →
              </span>
            </Link>
          </div>
        </AnimateOnScroll>
      </Container>
    </section>
  )
}
```

---

### Contact.tsx

```tsx
import { useState } from 'react'
import { useLanguage, useSiteContent, useToast } from '../../contexts'
import { supabase } from '../../lib/supabase'
import { Container } from '../layout/Container'
import { Card } from '../ui/Card'
import { Input, Textarea } from '../ui/Input'
import { Button } from '../ui/Button'
import { AnimateOnScroll } from '../ui/AnimateOnScroll'
import { Mail, Phone, MapPin, Send } from 'lucide-react'

export function Contact() {
  const { language } = useLanguage()
  const { getContent } = useSiteContent()
  const { showToast } = useToast()
  const [isSubmitting, setIsSubmitting] = useState(false)
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    phone: '',
    subject: '',
    message: '',
    gdpr: false
  })

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    if (!formData.gdpr) {
      showToast(
        language === 'de'
          ? 'Bitte stimmen Sie der Datenschutzerklaerung zu'
          : 'Please agree to the privacy policy',
        'error'
      )
      return
    }

    setIsSubmitting(true)
    try {
      const { error } = await supabase
        .from('contact_submissions')
        .insert({
          name: formData.name,
          email: formData.email,
          phone: formData.phone || null,
          subject: formData.subject || null,
          message: formData.message,
          language
        })

      if (error) throw error

      showToast(
        language === 'de'
          ? 'Vielen Dank! Ihre Nachricht wurde gesendet.'
          : 'Thank you! Your message has been sent.',
        'success'
      )
      setFormData({ name: '', email: '', phone: '', subject: '', message: '', gdpr: false })
    } catch {
      showToast(
        language === 'de'
          ? 'Fehler beim Senden der Nachricht'
          : 'Error sending message',
        'error'
      )
    } finally {
      setIsSubmitting(false)
    }
  }

  const labels = {
    de: {
      name: 'Name',
      email: 'E-Mail',
      phone: 'Telefon (optional)',
      subject: 'Betreff (optional)',
      message: 'Ihre Nachricht',
      gdpr: 'Ich stimme der Verarbeitung meiner Daten gemaess der Datenschutzerklaerung zu.',
      send: 'Nachricht senden'
    },
    en: {
      name: 'Name',
      email: 'Email',
      phone: 'Phone (optional)',
      subject: 'Subject (optional)',
      message: 'Your message',
      gdpr: 'I agree to the processing of my data according to the privacy policy.',
      send: 'Send message'
    }
  }

  const t = labels[language]

  return (
    <section id="contact" className="py-16 md:py-24">
      <Container>
        <AnimateOnScroll animation="slide-up">
          <div className="text-center mb-12">
            <h2 className="font-display text-3xl md:text-4xl font-semibold text-[var(--color-text-primary)] mb-4">
              {getContent('contact.title')}
            </h2>
            <p className="text-lg text-[var(--color-text-secondary)] max-w-2xl mx-auto">
              {getContent('contact.subtitle')}
            </p>
          </div>
        </AnimateOnScroll>

        <div className="grid lg:grid-cols-2 gap-12">
          {/* Contact Info */}
          <AnimateOnScroll animation="slide-up" delay={1}>
            <div className="space-y-8">
              <div className="flex items-start gap-4">
                <div className="p-3 rounded-lg bg-[var(--color-accent)]/10">
                  <Mail className="w-6 h-6 text-[var(--color-accent)]" />
                </div>
                <div>
                  <h3 className="font-semibold text-[var(--color-text-primary)] mb-1">E-Mail</h3>
                  <p className="text-[var(--color-text-secondary)]">{getContent('contact.email')}</p>
                </div>
              </div>
              <div className="flex items-start gap-4">
                <div className="p-3 rounded-lg bg-[var(--color-accent)]/10">
                  <Phone className="w-6 h-6 text-[var(--color-accent)]" />
                </div>
                <div>
                  <h3 className="font-semibold text-[var(--color-text-primary)] mb-1">{language === 'de' ? 'Telefon' : 'Phone'}</h3>
                  <p className="text-[var(--color-text-secondary)]">{getContent('contact.phone')}</p>
                </div>
              </div>
              <div className="flex items-start gap-4">
                <div className="p-3 rounded-lg bg-[var(--color-accent)]/10">
                  <MapPin className="w-6 h-6 text-[var(--color-accent)]" />
                </div>
                <div>
                  <h3 className="font-semibold text-[var(--color-text-primary)] mb-1">{language === 'de' ? 'Adresse' : 'Address'}</h3>
                  <p className="text-[var(--color-text-secondary)] whitespace-pre-line">{getContent('contact.address')}</p>
                </div>
              </div>
            </div>
          </AnimateOnScroll>

          {/* Contact Form */}
          <AnimateOnScroll animation="slide-up" delay={2}>
            <Card>
              <form onSubmit={handleSubmit} className="space-y-4">
                <div className="grid sm:grid-cols-2 gap-4">
                  <Input
                    label={t.name}
                    value={formData.name}
                    onChange={e => setFormData({ ...formData, name: e.target.value })}
                    required
                  />
                  <Input
                    label={t.email}
                    type="email"
                    value={formData.email}
                    onChange={e => setFormData({ ...formData, email: e.target.value })}
                    required
                  />
                </div>
                <div className="grid sm:grid-cols-2 gap-4">
                  <Input
                    label={t.phone}
                    type="tel"
                    value={formData.phone}
                    onChange={e => setFormData({ ...formData, phone: e.target.value })}
                  />
                  <Input
                    label={t.subject}
                    value={formData.subject}
                    onChange={e => setFormData({ ...formData, subject: e.target.value })}
                  />
                </div>
                <Textarea
                  label={t.message}
                  rows={5}
                  value={formData.message}
                  onChange={e => setFormData({ ...formData, message: e.target.value })}
                  required
                />
                <label className="flex items-start gap-3 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={formData.gdpr}
                    onChange={e => setFormData({ ...formData, gdpr: e.target.checked })}
                    className="mt-1 w-4 h-4 rounded border-[var(--color-border)] text-[var(--color-accent)] focus:ring-[var(--color-accent)]"
                    required
                  />
                  <span className="text-sm text-[var(--color-text-secondary)]">{t.gdpr}</span>
                </label>
                <Button
                  type="submit"
                  variant="primary"
                  fullWidth
                  isLoading={isSubmitting}
                  leftIcon={<Send className="w-4 h-4" />}
                >
                  {t.send}
                </Button>
              </form>
            </Card>
          </AnimateOnScroll>
        </div>
      </Container>
    </section>
  )
}
```

---

## Admin Components

### ImagePickerModal.tsx

```tsx
import { useState } from 'react'
import { useImages } from '../../contexts'
import { Modal } from '../ui/Modal'
import { Input } from '../ui/Input'
import { Spinner } from '../ui/Spinner'
import { Search, Check } from 'lucide-react'
import clsx from 'clsx'

interface ImagePickerModalProps {
  isOpen: boolean
  onClose: () => void
  onSelect: (imageId: string, imageUrl: string) => void
  currentImageId?: string
}

export function ImagePickerModal({
  isOpen,
  onClose,
  onSelect,
  currentImageId
}: ImagePickerModalProps) {
  const { images, loading } = useImages()
  const [searchTerm, setSearchTerm] = useState('')
  const [selectedCategory, setSelectedCategory] = useState('all')

  const categories = ['all', 'hero', 'about', 'services', 'events', 'blog', 'testimonials', 'general']

  const filteredImages = images.filter(img => {
    if (!img.is_active) return false
    if (searchTerm && !img.alt_de.toLowerCase().includes(searchTerm.toLowerCase())) return false
    if (selectedCategory !== 'all' && img.category !== selectedCategory) return false
    return true
  })

  return (
    <Modal isOpen={isOpen} onClose={onClose} title="Bild auswaehlen" size="xl">
      {/* Filters */}
      <div className="flex flex-col sm:flex-row gap-3 mb-4">
        <div className="relative flex-1">
          <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[var(--color-text-tertiary)]" />
          <Input
            value={searchTerm}
            onChange={e => setSearchTerm(e.target.value)}
            placeholder="Suchen..."
            className="pl-10"
          />
        </div>
        <select
          value={selectedCategory}
          onChange={e => setSelectedCategory(e.target.value)}
          className="admin-select"
        >
          {categories.map(cat => (
            <option key={cat} value={cat}>
              {cat === 'all' ? 'Alle Kategorien' : cat.charAt(0).toUpperCase() + cat.slice(1)}
            </option>
          ))}
        </select>
      </div>

      {/* Image Grid */}
      {loading ? (
        <div className="flex justify-center py-12">
          <Spinner size="lg" />
        </div>
      ) : filteredImages.length === 0 ? (
        <div className="text-center py-12 text-[var(--color-text-secondary)]">
          Keine Bilder gefunden
        </div>
      ) : (
        <div className="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-3 max-h-96 overflow-y-auto">
          {filteredImages.map(image => (
            <button
              key={image.id}
              onClick={() => onSelect(image.id, image.src)}
              className={clsx(
                'relative aspect-square rounded-lg overflow-hidden border-2 transition-all',
                currentImageId === image.id
                  ? 'border-[var(--color-accent)] ring-2 ring-[var(--color-accent)]/30'
                  : 'border-transparent hover:border-[var(--color-accent)]/50'
              )}
            >
              <img
                src={image.src}
                alt={image.alt_de}
                className="w-full h-full object-cover"
              />
              {currentImageId === image.id && (
                <div className="absolute inset-0 bg-[var(--color-accent)]/20 flex items-center justify-center">
                  <div className="w-8 h-8 rounded-full bg-[var(--color-accent)] flex items-center justify-center">
                    <Check className="w-5 h-5 text-white" />
                  </div>
                </div>
              )}
            </button>
          ))}
        </div>
      )}
    </Modal>
  )
}
```

---

## Index Files (Re-exports)

### components/ui/index.ts
```typescript
export { Button } from './Button'
export { Card } from './Card'
export { Input, Textarea } from './Input'
export { Modal } from './Modal'
export { Spinner } from './Spinner'
export { AnimateOnScroll } from './AnimateOnScroll'
export { Chatbot } from './Chatbot'
export { CookieBanner } from './CookieBanner'
export { Lightbox } from './Lightbox'
export { ToastContainer } from './Toast'
```

### components/layout/index.ts
```typescript
export { Header } from './Header'
export { Footer } from './Footer'
export { Container } from './Container'
```

### components/sections/index.ts
```typescript
export { Hero } from './Hero'
export { About } from './About'
export { Services } from './Services'
export { Approach } from './Approach'
export { Testimonials } from './Testimonials'
export { Contact } from './Contact'
export { UpcomingEvents } from './UpcomingEvents'
```

### contexts/index.ts
```typescript
export { ThemeProvider, useTheme } from './ThemeContext'
export { LanguageProvider, useLanguage } from './LanguageContext'
export { AdminProvider, useAdmin } from './AdminContext'
export { ToastProvider, useToast } from './ToastContext'
export { ImagesProvider, useImages } from './ImagesContext'
export { SiteContentProvider, useSiteContent } from './SiteContentContext'
export { PageSectionsProvider, usePageSections } from './PageSectionsContext'
```

---

*Components Blueprint v2.0 - Complete implementation reference*
