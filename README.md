<div align="center">

# AI Shopify

![C# CommSchool image](public/thumbnail.png)

**Turn a single prompt into a production-ready, downloadable Shopify.**

A full-stack SaaS that generates responsive storefronts in real time, lets you edit
sections inline with AI, and exports a valid Shopify theme ZIP — ready to upload.

<br />

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![InsForge](https://img.shields.io/badge/Backend-InsForge-4F46E5)](https://insforge.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Features](#-features) ·
[Quick Start](#-quick-start) ·
[Architecture](#-architecture) ·
[Documentation](#-documentation)

</div>

---

## ✨ Overview

AI Shopify is a **constrained theme-generation engine**, not an unrestricted
code executor. Describe a store in plain language and the app:

1. Plans a structured **project brief** (brand, audience, design system, pages).
2. Streams **validated HTML + Tailwind sections** into a live preview.
3. Lets you **select and edit** any section or element with scoped AI patches.
4. Tracks every change as a **reversible revision**.
5. Converts the design into **valid Shopify Liquid** sections and templates.
6. Packages and validates a **theme ZIP** you can upload directly to Shopify.

All AI output is validated with Zod, sanitized, and rendered in a sandboxed iframe.
The AI layer is **provider-agnostic** (Gemini today, OpenAI/Anthropic-ready).

---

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

## 🚀 Features

| | Feature | What it does |
|---|---|---|
| 🧠 | **AI Generation** | Prompt → responsive HTML + Tailwind storefront, streamed in real time |
| 🖼️ | **Live Preview** | Browser-style preview with streaming, viewport controls, and page tabs |
| ✏️ | **Inline Editing** | Click a section/element, request a change, get a scoped patch — never a full regen |
| 🕓 | **Revision History** | Every accepted edit is a reversible revision with undo/restore |
| 🛍️ | **Shopify Export** | Valid Liquid sections with `{% schema %}`, JSON templates, and theme settings |
| 🎨 | **ImageKit** | AI image generation, transformations, and optimized delivery |
| 💳 | **Billing** | Stripe-powered Free / Monthly / Yearly plans with server-enforced project limits |
| 📸 | **Auto Thumbnails** | Project cards get a generated preview image on the dashboard |

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 16 (App Router), React 19, TypeScript (strict) |
| **Styling** | Tailwind CSS v4, shadcn/ui conventions, lucide-react icons |
| **AI** | Provider-agnostic adapters — `@google/genai` (Gemini) today |
| **Backend / DB** | InsForge — Postgres, Auth, Storage, Edge Functions, RLS |
| **Images** | ImageKit (public delivery endpoint; private key stays server-side) |
| **Payments** | Stripe (optional) |
| **Validation** | Zod schemas for every AI response and API input |

---

## 📦 Prerequisites

- **Node.js 20+** and **npm**
- An [InsForge](https://insforge.dev) project (database + auth + storage)
- A **Gemini API key** (or another configured AI provider)
- _Optional:_ ImageKit account · Stripe account

---

## ⚡ Quick Start

```bash
# 1. Clone and install
git clone https://github.com/GiorgiKavtaradze-prog/ai-shopify.git && cd ai-shopify
npm install

# 2. Configure environment
cp .env.example .env.local
#   → fill in NEXT_PUBLIC_INSFORGE_URL, NEXT_PUBLIC_INSFORGE_ANON_KEY, GEMINI_API_KEY

# 3. Run the dev server
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)**, sign in, and create your first project.

> 💡 For the complete walkthrough (InsForge provisioning, billing, export, thumbnails),
> see **[projectsetup.md](./projectsetup.md)**.

---

## 🔐 Environment Variables

Copy `.env.example` → `.env.local`, then fill in the values below.

### Required (core app)

```bash
# InsForge public client
NEXT_PUBLIC_INSFORGE_URL=
NEXT_PUBLIC_INSFORGE_ANON_KEY=

# AI provider (Gemini by default)
AI_PROVIDER=gemini
AI_MODEL=gemini-2.5-flash
GEMINI_API_KEY=
```

### Optional

```bash
# ImageKit (image optimization & delivery)
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=

# App URL (used for billing redirects)
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Storage bucket overrides
NEXT_PUBLIC_INSFORGE_EXPORTS_BUCKET=theme-exports
NEXT_PUBLIC_INSFORGE_THUMBNAILS_BUCKET=project-thumbnails
```

### Billing only (Stripe + InsForge admin)

```bash
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
INSFORGE_ADMIN_KEY=      # from .insforge/project.json — keep server-only
```

<details>
<summary><strong>🔑 Where to get each key</strong></summary>

| Key | Source |
|---|---|
| `NEXT_PUBLIC_INSFORGE_URL` / `ANON_KEY` | InsForge dashboard → project settings |
| `INSFORGE_ADMIN_KEY` | `.insforge/project.json` → `api_key` |
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com) |
| `NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT` | ImageKit dashboard → `https://ik.imagekit.io/<your_id>` |
| `STRIPE_SECRET_KEY` | Stripe Dashboard → Developers → API keys |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook endpoint at `/api/billing/webhook`, events: `checkout.session.completed`, `customer.subscription.*`, `invoice.*` |

</details>

---

## 📚 Documentation

Backend provisioning is split into focused guides — complete the ones you need:

| Guide | Provisions |
|---|---|
| **[projectsetup.md](./projectsetup.md)** | Full local setup walkthrough |
| **[docs/billing-setup.md](./docs/billing-setup.md)** | `subscriptions` table, RLS, Stripe webhook, project limits |
| **[docs/shopify-export-setup.md](./docs/shopify-export-setup.md)** | `theme-exports` bucket, `theme_exports` table |
| **[docs/projects-thumbnails-setup.md](./docs/projects-thumbnails-setup.md)** | `project-thumbnails` bucket, thumbnail columns |
| **[docs/architecture.md](./docs/architecture.md)** | System architecture, data flow, and security boundaries |

---

### AI generation pipeline

The app **never** emits one uncontrolled response. Each step is validated:

1. **Interpret** the prompt.
2. **Plan** a structured project brief (brand, audience, colors, typography, pages, sections).
3. **Generate a shared design system** (colors, type, components).
4. **Stream sections one at a time** into the preview.
5. **Validate** every section with a Zod schema.
6. **Save** the completed revision to InsForge with ownership verification.

### Inline editing

Sections and elements carry **stable IDs** — never array indexes:

```html
<section data-builder-section-id="hero-main" data-builder-section-type="hero">
  <h1 data-builder-element-id="hero-heading">New Collection</h1>
</section>
```

Edits are **scoped patches** (`replace text`, `update classes`, `replace section`,
`update image`, `update settings`) — not full-page regenerations — and every accepted
edit creates a revision you can undo.

### Shopify export structure

```text
theme.zip
├── assets/            # theme.css (vendored Tailwind, no CDN)
├── config/            # settings_schema.json · settings_data.json
├── layout/            # theme.liquid
├── locales/           # en.default.json
├── sections/          # *.liquid (each with {% schema %})
├── snippets/          # *.liquid
└── templates/         # index · product · collection · cart · page (.json)
```

Each section exposes editable **settings**, repeatable **blocks**, image pickers, and
product/collection/link-list selectors — so it works in the Shopify Theme Editor.
Validation runs **before** the ZIP is built: JSON/schema checks, required-file checks,
referenced-section checks, safe filenames, and no secrets/metadata.

---

## 📁 Project Structure

```
ai-shopify-template-builder/
├── app/
│   ├── (app)/            # Protected app routes (dashboard, projects, editor, billing)
│   ├── (auth)/           # Sign-in / sign-up
│   ├── api/
│   │   ├── ai/           # AI streaming endpoint
│   │   ├── billing/      # Stripe checkout · portal · webhook · subscription
│   │   ├── projects/     # Project CRUD
│   │   └── shopify/      # Export endpoints
│   └── editor/[projectId]/  # Builder interface
├── components/           # UI + editor + billing components
├── lib/
│   ├── ai/               # Provider abstraction, prompts, Zod schemas, sanitize
│   ├── billing/          # Stripe, plans, entitlements, subscriptions
│   ├── export/           # Code · document · PNG export
│   ├── images/           # ImageKit integration + URL rewriting
│   ├── shopify/          # Liquid conversion, validation, ZIP packaging
│   ├── projects.ts · pages.ts · exports.ts · thumbnail.ts · insforge.ts
├── public/shopify/       # Vendored Tailwind CSS for export
├── docs/                 # Setup guides
└── projectsetup.md       # Full local setup
```

---

## 🧪 Available Scripts

```bash
npm run dev      # Start the development server (http://localhost:3000)
npm run build    # Production build
npm run start    # Run the production server
npm run lint     # ESLint
```

> **Note:** `typecheck` and `test` are not defined as npm scripts in this version.

### Manual test flow

1. **Sign up / sign in.**
2. **Create a project** — e.g. _"Modern fashion store for young adults."_
3. Watch the AI **stream the homepage** into the preview.
4. **Click a section** to select it.
5. **Request an inline edit** — e.g. _"Change the heading to 'New Collection'."_
6. Verify it applies **without** regenerating the whole page.
7. **Export** the theme and download the ZIP.
8. **Upload to Shopify** to confirm validity.

---

## 🛡️ Security

Generated storefront code is **untrusted** and contained:

- 🔑 AI, InsForge, ImageKit, and Stripe keys are **server-only** — never shipped to the browser.
- 🧼 AI HTML is **sanitized** and rendered in a **sandboxed iframe** (validated origins/messages).
- 🚫 Generated code rejects `eval`, `new Function`, arbitrary scripts, and remote JS.
- 🗄️ Every user-owned query **verifies ownership**; RLS policies enforce data isolation.
- 📊 Generation, editing, image, and export actions are **rate-limited / quota-enforced** server-side.

---

## 🗺️ Roadmap

- [ ] Additional AI provider adapters (OpenAI, Anthropic)
- [ ] Drag-and-drop section reordering
- [ ] Multi-page linked navigation generation
- [ ] Theme validation report UI
- [ ] `typecheck` and automated test suite

---

## 🤝 Contributing

This repo follows the conventions in [`AGENTS.md`](./AGENTS.md): focused plans, smallest
complete solution, no unrelated refactors, and verified checks before claiming done.

```bash
npm run lint       # must pass
npm run build      # must pass when routes/server modules change
```

---

## 📄 License

[MIT](LICENSE) — built with Next.js, InsForge, ImageKit, and Stripe.

## Useful Commands

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## Setup Guides

For full backend provisioning and feature setup, see:

- [projectsetup.md](./projectsetup.md)
- [docs/billing-setup.md](./docs/billing-setup.md)
- [docs/shopify-export-setup.md](./docs/shopify-export-setup.md)
- [docs/projects-thumbnails-setup.md](./docs/projects-thumbnails-setup.md)
- [docs/architecture.md](./docs/architecture.md)