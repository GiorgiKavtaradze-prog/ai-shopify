# 🏗️ Architecture

## Visitor Flow

```mermaid
flowchart LR
    Landing["Public landing page / (no auth)"] --> Prompt["Enter prompt or pick template"]
    Prompt --> Auth{"User authenticated?"}
    Auth -->|"No"| SignIn["Redirect to /sign-in"]
    Auth -->|"Yes"| Create["Create project in InsForge"]
    Create --> Generate["Stream AI generation to preview"]
    Generate --> Edit["Select & edit sections inline"]
    Edit --> Export["Export Shopify theme ZIP"]
```

## User Flow

```mermaid
flowchart LR
    SignIn["Sign In / Sign Up"] --> Dashboard["Dashboard /app"]
    Dashboard --> NewProject["Create new project"]
    NewProject --> Prompt["Enter prompt or use template"]
    Prompt --> Stream["AI streams sections to preview"]
    Stream --> Select["Select section/element"]
    Select --> Edit["Request inline edit"]
    Edit --> Patch["AI returns scoped patch"]
    Patch --> Revision["Save revision to InsForge"]
    Revision --> Export["Export → Shopify theme ZIP"]
    Export --> Download["Download & upload to Shopify"]
```

## Architecture Overview

```mermaid
flowchart TB
    Public["Public pages (anonymous)"] -->|"public API route"| AIPublic["/api/public/ai"]
    Public -->|"public API route"| ProjectsAPI["/api/projects (public)"]
    
    Dashboard["Next.js dashboard /app (auth)"] -->|"useQuery / useMutation"| InsForge["InsForge Backend"]
    InsForge -->|"Real-time sync"| Dashboard
    
    AIPublic -->|"server-side"| AIProvider["AI Provider<br/>(Gemini/OpenAI/Anthropic)"]
    AIProvider -->|"validated HTML + Tailwind"| AIPublic
    
    Editor["Builder /editor/[projectId]"] -->|"streaming endpoint"| AIStream["/api/ai/stream"]
    AIStream -->|"provider adapter"| AIProvider
    
    Editor -->|"revision API"| RevisionsAPI["/api/projects/revisions"]
    RevisionsAPI -->|"insert/update"| InsForge
    
    Editor -->|"export endpoint"| ExportAPI["/api/shopify/export"]
    ExportAPI -->|"generate ZIP"| ShopifyExport["lib/shopify/export"]
    ShopifyExport -->|"validate + package"| ExportAPI
    
    ExportAPI -->|"store ZIP"| InsForgeStorage["InsForge Storage"]
    
    Editor -->|"image generation"| ImageAPI["/api/images/generate"]
    ImageAPI -->|"signed URL"| ImageKit["ImageKit AI + CDN"]
    ImageKit -->|"optimized image"| ImageAPI
    
    Editor -->|"image transform"| TransformAPI["/api/images/transform"]
    TransformAPI -->|"transform URL"| ImageKit
    
    Billing["Billing /billing"] -->|"checkout/portal"| BillingAPI["/api/billing"]
    BillingAPI -->|"Stripe integration"| Stripe["Stripe Payments"]
    BillingAPI -->|"entitlements"| InsForge
    
    classDef publicNode fill:#eaffef,stroke:#35b86b
    classDef authNode fill:#f0e9ff,stroke:#8b6df5
    classDef serverNode fill:#fff0ec,stroke:#ff6b47
    
    class Public,Editor,Editor,AIPublic,AIStream,ImageAPI,TransformAPI,ExportAPI,BillingAPI,ProjectsAPI,RevisionsAPI serverNode
    class Dashboard,Billing authNode
```

## Data Flow

```mermaid
flowchart LR
    User["User Prompt"] -->|"validated"| AI["AI Provider"]
    AI -->|"structured plan"| Plan["Project Plan<br/>(Zod validated)"]
    Plan -->|"streamed sections"| Preview["Live Preview<br/>(sandboxed iframe)"]
    Preview -->|"selection + edit"| Edit["Inline Edit Request"]
    Edit -->|"scoped patch"| AI
    AI -->|"patch"| Preview
    Preview -->|"revision save"| DB["InsForge DB"]
    Preview -->|"export"| Shopify["Shopify Export<br/>(Liquid + JSON)"]
    Shopify -->|"ZIP file"| Storage["InsForge Storage"]
```

## Layer Separation

| Layer | Responsibility | Files |
|-------|----------------|-------|
| **UI** | Dashboard, chat, preview, editor | `app/(app)/`, `app/editor/`, `components/` |
| **AI** | Prompts, providers, validation, streaming | `lib/ai/`, `app/api/ai/` |
| **Builder** | Sections, selection, patches, revisions | `lib/pages.ts`, `lib/projects.ts` |
| **Images** | ImageKit generation, transformations | `lib/images/`, `app/api/images/` |
| **Database** | InsForge queries, repositories | `lib/insforge.ts`, `lib/projects.ts` |
| **Shopify** | Liquid conversion, validation, ZIP export | `lib/shopify/`, `app/api/shopify/` |
| **Billing** | Stripe, plans, entitlements | `lib/billing/`, `app/api/billing/` |

## Key Routes

| Route | Purpose | Auth |
|-------|---------|------|
| `/` | Landing page with project creation | No |
| `/sign-in`, `/sign-up` | Authentication | No |
| `/app` | Dashboard with project list | Yes |
| `/editor/[projectId]` | Builder interface | Yes |
| `/api/ai/stream` | AI streaming endpoint | Yes |
| `/api/projects` | Project CRUD | Yes |
| `/api/projects/[id]/revisions` | Revision management | Yes |
| `/api/shopify/export` | Theme export | Yes |
| `/api/images/generate` | Image generation | Yes |
| `/api/images/transform` | Image transformations | Yes |
| `/api/billing/*` | Stripe checkout/portal | Yes |

## Security Boundaries

- **Server-only**: AI keys, InsForge admin key, ImageKit private key, Stripe secret
- **Client-safe**: InsForge anon key, ImageKit public URL endpoint
- **Sandboxed**: Generated HTML rendered in iframe with origin validation
- **Validated**: All AI output sanitized and validated with Zod schemas
- **RLS**: Row-level security enforced on all user data in InsForge