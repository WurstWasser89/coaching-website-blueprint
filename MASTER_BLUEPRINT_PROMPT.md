# Master Blueprint Prompt

Use this prompt to instruct Claude to create a comprehensive blueprint documentation of ANY existing project.

---

## How to Use

1. Open your existing project in Claude Code
2. Copy the prompt below
3. Paste it as your first message
4. Claude will analyze the entire codebase and create blueprint documentation

---

## The Prompt

```
# Create Project Blueprint Documentation

You are tasked with creating a comprehensive, production-ready blueprint documentation for this existing project. The goal is to capture EVERYTHING about this codebase so that you (a new Claude instance) or another developer can recreate this project from scratch, understand all patterns, and build similar projects.

## Your Mission

Analyze this entire codebase thoroughly and create detailed blueprint documentation. This documentation will serve as a complete reference for:
1. Recreating this project from scratch
2. Understanding all architectural decisions
3. Replicating patterns in new projects
4. Onboarding new developers
5. Building similar applications

## Documentation Structure

Create the following files in `/docs/blueprint/`:

### 1. README.md
- Project overview
- Document index with descriptions
- Quick reference (tech stack, features)
- Default configurations
- Mandatory rules summary

### 2. BLUEPRINT.md (Master Architecture Document)
Capture EVERYTHING about the architecture:
- Complete tech stack with exact versions
- Project structure (full directory tree)
- Architecture diagrams (ASCII)
- Data flow patterns
- State management approach
- Routing system
- Authentication/authorization
- API patterns
- Third-party integrations
- Environment configuration
- Deployment setup

### 3. SCHEMA.md (Database Reference)
Document the complete database:
- All tables with full CREATE statements
- Column types, constraints, defaults
- Relationships and foreign keys
- Indexes
- RLS policies (if Supabase)
- TypeScript interfaces for each table
- Usage examples
- Seed data SQL

### 4. COMPONENTS.md (Component Library)
Document every component with FULL CODE:
- UI components (buttons, inputs, modals, etc.)
- Layout components (header, footer, containers)
- Feature components (forms, lists, cards)
- Page components
- Props interfaces
- Usage examples
- Styling patterns

### 5. STYLING.md (Design System)
Capture the complete styling system:
- CSS architecture (Tailwind, CSS modules, etc.)
- Color system with all values
- Typography scale
- Spacing system
- Animation/transition definitions
- Responsive breakpoints
- Dark/light mode implementation
- Component-specific styles

### 6. ADMIN.md (Admin System) - If applicable
Document admin/CMS functionality:
- Admin routes and navigation
- CRUD patterns
- Form handling
- Data management
- User management
- Settings/configuration

### 7. API.md (API Reference) - If applicable
Document all API endpoints:
- REST endpoints
- GraphQL schemas
- Edge functions
- Request/response formats
- Authentication
- Error handling
- Rate limiting

### 8. BEST_PRACTICES.md (Development Rules)
Extract and document all best practices:
- Mandatory development rules
- Code style requirements
- Testing requirements
- Documentation requirements
- Git workflow
- Security practices
- Performance guidelines
- Accessibility standards

### 9. SYSTEM_PROMPT.md (AI Building Instructions)
Create a prompt for AI to build new instances:
- Project context
- Build order
- Customization guidelines
- Quality checklist
- Environment setup

### 10. KICKSTART.md (Quick Start Guide)
Step-by-step setup instructions:
- Prerequisites
- Installation steps
- Configuration
- Running locally
- Deployment

## Analysis Process

Follow this exact process:

### Phase 1: Discovery
1. Read package.json / dependencies
2. Explore directory structure
3. Identify tech stack
4. Find configuration files
5. Locate entry points

### Phase 2: Deep Dive
1. Read ALL source files systematically
2. Understand data models
3. Trace component relationships
4. Document API patterns
5. Analyze styling system

### Phase 3: Documentation
1. Create each document with FULL DETAIL
2. Include complete code examples
3. Add usage patterns
4. Document edge cases
5. Capture implicit knowledge

## Critical Rules

### DO:
- Read EVERY file before documenting
- Include COMPLETE code implementations
- Capture ALL patterns and conventions
- Document implicit knowledge
- Use exact values (colors, sizes, etc.)
- Include TypeScript types
- Add usage examples
- Document error handling
- Capture environment variables

### DON'T:
- Summarize or abbreviate code
- Skip "obvious" patterns
- Assume knowledge
- Leave out edge cases
- Forget about tests
- Ignore configuration
- Skip documentation for "simple" things

## Output Quality Standards

Each document should be:
- **Complete**: Every detail captured
- **Accurate**: Exact code, exact values
- **Reproducible**: Someone can rebuild from docs
- **Searchable**: Well-organized with headers
- **Self-contained**: Minimal external references

## Default Technology Preferences

When documenting AI/ML integrations, note these defaults:
- **Chat/LLM**: `anthropic/claude-haiku-4.5` via OpenRouter
- **OpenAI Alternative**: `openai/gpt-4.1-mini` via OpenRouter
- **Image Generation**: `nano-banana-pro` via Replicate or fal.ai

## Begin

Start by exploring the codebase structure, then systematically read and document everything. Create all documentation files in `/docs/blueprint/`.

Go all in. Be extremely thorough. I don't care how long the documents are - capture EVERYTHING.

Begin now by exploring the project structure.
```

---

## Expected Output

After running this prompt, Claude will create:

```
docs/
└── blueprint/
    ├── README.md              # Overview and index
    ├── BLUEPRINT.md           # Master architecture
    ├── SCHEMA.md              # Database reference
    ├── COMPONENTS.md          # Component library
    ├── STYLING.md             # Design system
    ├── ADMIN.md               # Admin system (if applicable)
    ├── API.md                 # API reference (if applicable)
    ├── BEST_PRACTICES.md      # Development rules
    ├── SYSTEM_PROMPT.md       # AI building instructions
    └── KICKSTART.md           # Quick start guide
```

---

## Customization

You can customize the prompt by adding project-specific context:

```
# Additional Context for [Project Name]

This is a [type of application] that [main purpose].

Key features include:
- [Feature 1]
- [Feature 2]
- [Feature 3]

Tech stack highlights:
- [Framework]
- [Database]
- [Hosting]

Pay special attention to:
- [Specific area 1]
- [Specific area 2]
```

---

## Tips for Best Results

### 1. Let Claude Work Thoroughly
- Don't interrupt the analysis process
- Allow reading of all files
- Be patient with large codebases

### 2. Provide Context When Needed
- Answer questions about business logic
- Clarify non-obvious decisions
- Explain external dependencies

### 3. Review and Iterate
- Check generated documentation
- Ask for more detail where needed
- Request code examples if missing

### 4. Keep Documentation Updated
- Re-run after major changes
- Update specific sections as needed
- Version your blueprints

---

## Example Usage

### For a React + Supabase Project
```
[Paste the main prompt above]

Additional context: This is a SaaS application for project management with real-time collaboration features.
```

### For a Next.js E-commerce Site
```
[Paste the main prompt above]

Additional context: This is an e-commerce platform with Stripe integration, inventory management, and multi-vendor support.
```

### For a Mobile App (React Native)
```
[Paste the main prompt above]

Additional context: This is a React Native mobile app with offline support, push notifications, and biometric authentication.
```

---

## Maintenance

After initial blueprint creation:

1. **After Major Features**: Update relevant sections
2. **After Refactoring**: Regenerate affected documents
3. **After Dependency Updates**: Update version references
4. **Quarterly**: Full review and refresh

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024 | Initial master blueprint prompt |

---

*Master Blueprint Prompt v1.0 - Create comprehensive documentation for any project*
