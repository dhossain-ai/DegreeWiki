# DegreeWiki Technical Architecture

## Architecture Goal

Build DegreeWiki simple enough for MVP, but structured enough to grow.

Core rule:

DegreeWiki should be hosting-portable, database-first, and Cloudflare-compatible.

## Primary Stack

Frontend:
- Astro.js

Interactive UI:
- React islands inside Astro

Styling:
- Tailwind CSS

Database:
- Supabase PostgreSQL

Authentication:
- Supabase Auth

Authorization:
- Supabase RLS
- custom roles/permissions tables

Deployment:
- Cloudflare Pages/Workers

Fallback Deployment:
- Vercel

Media:
- Cloudinary for public images
- Supabase Storage for private/import files

AI:
- Gemini first
- Internal AI Gateway abstraction
- More LLM providers later

Vector/RAG:
- Supabase pgvector later
- No ChromaDB in MVP

## Rendering Strategy

Public SEO pages should be pre-rendered/static where possible:

- country pages
- university pages
- program pages
- scholarship pages
- guide/article pages
- subject pages
- degree pages
- SEO landing pages

Dynamic/server-rendered pages:

- program search
- scholarship search
- AI Finder
- AI result pages
- AI conversations
- dashboard
- admin
- import/staging tools
- auth callbacks
- analytics endpoints
- report wrong info endpoints

## Astro Rules

Use Astro for pages.

Use React only for interactive islands:

- search filters
- save buttons
- comparison UI
- AI Finder form
- AI chat interface
- dashboard widgets
- admin forms
- import review tables
- media library

Do not build the whole public site as a React SPA.

## Cloudflare Runtime Rules

Build for Cloudflare compatibility from the beginning.

Prefer standard Web APIs:

- fetch
- Request
- Response
- URL
- FormData
- Blob
- crypto.subtle

Avoid Node-only runtime APIs:

- fs
- path
- child_process
- sharp
- puppeteer
- long-running Node scripts inside request handlers

Enable `nodejs_compat` only if needed, but do not rely on it as the main design.

## Cloudflare Deployment Rules

Use Astro Cloudflare adapter for server-rendered/dynamic routes.

Pre-render public SEO pages where possible.

Use `export const prerender = true` for static routes that do not need runtime SSR.

Do not use Vercel-only services:

- Vercel Blob
- Vercel KV
- Vercel Postgres
- Vercel Edge Config
- Vercel-specific image optimization

## Public Web Analytics

DegreeWiki uses Google tag `GTM-KSPG2ZBW` with GA4 destination `G-FQFQTNJWHE`. The published tag already references this destination. The public layout allows analytics on the homepage, published catalog and guide pages, and public information pages on `https://degreewiki.com`. Pages with a query or fragment are skipped. Admin, authentication, account, contributor application, program comparison, and Fit Finder pages are excluded.

The first-party consent controls remember the choice in browser storage. The page loads the tag only after opt-in. The tag sends one initial `page_view` with a canonical URL and a fixed referrer of `https://degreewiki.com/` in place of the visitor's actual referrer. Withdrawal disables GA4 immediately, clears its first-party cookies, and reloads the document. The Supabase analytics tables are unaffected.

Before enabling analytics in a Cloudflare production build:

1. In Google tag settings for `GTM-KSPG2ZBW`, confirm `G-FQFQTNJWHE` is the only destination. Disable user-provided data collection, automatic event detection for form interactions and other optional events, and any automatic collection of user IDs or account attributes. Keep ad signals and personalization disabled and remove any advertising tags or destinations.
2. In the GA4 web stream, disable Enhanced Measurement, including page views based on browser history, site search, outbound clicks, form interactions, and other automatic interactions. Keep the tag's initial `page_view` as the sole page-view source. Inspect the published tag settings before proceeding.
3. Set `PUBLIC_GOOGLE_ANALYTICS_ENABLED=true` **at build time**, rebuild, and deploy. The flag defaults to off because the existing published tag enables automatic event and user-provided data collection. Keep previews on the default setting. The client also checks the canonical origin.
4. With a fresh browser session, check that opting in on a public page produces exactly one `page_view` in GA4 DebugView. Inspect the request for the canonical URL and verify that it contains no actual referrer, user data, or interaction details. Verify no Google analytics traffic on decline, after withdrawal, and on excluded routes.

See Google's [consent mode overview](https://developers.google.com/tag-platform/security/concepts/consent-mode), [Google tag settings](https://support.google.com/tagmanager/answer/12131703), and [page-view documentation](https://developers.google.com/analytics/devguides/collection/ga4/views).

## Database Architecture

Supabase PostgreSQL is the source of truth.

Use clear plural table names:

- countries
- cities
- universities
- campuses
- degree_levels
- subjects
- programs
- program_intakes
- scholarships
- articles
- seo_landing_pages
- student_profiles
- ai_finder_results
- ai_conversations
- data_sources
- import_batches
- media_assets
- saved_items
- analytics_events

## API Layer

Use Astro server endpoints for sensitive actions.

Examples:

- /api/ai/finder
- /api/ai/chat
- /api/admin/import
- /api/admin/publish
- /api/admin/cloudinary-signature
- /api/reports
- /api/analytics/event
- /api/save-item
- /api/cron/daily-maintenance

Do not let the browser directly do sensitive writes such as:

- calling LLM APIs
- using Supabase service role key
- publishing content
- approving imports
- changing roles
- signed Cloudinary uploads
- cron jobs
- email sending

## Supabase Client Usage

Direct Supabase browser client is allowed only for safe RLS-protected actions:

- read published public content
- read own saved items
- read own profile
- update own student profile
- read own AI results

Server endpoints required for:

- AI calls
- admin publishing
- import approval
- bulk import
- Cloudinary signed upload
- role management
- analytics sanitization
- scheduled jobs
- notification generation
- email sending later

## AI Architecture

Use internal AI Gateway.

Suggested structure:

src/lib/ai/
- gateway.ts
- providers/gemini.ts
- providers/openrouter.ts later
- routing/intent-router.ts
- prompts/
- safety/
- usage/

Do not hardcode business logic around one LLM provider.

## AI Finder Architecture

Correct flow:

1. Student Profile
2. Database filtering
3. Rule-based scoring
4. Shortlist real programs
5. LLM explains results using safe context

AI must not invent:

- programs
- universities
- tuition
- deadlines
- scholarships
- admission requirements

## Search Architecture

MVP search should use PostgreSQL filters and indexes.

Later:

- PostgreSQL full-text search
- trigram search
- materialized views
- pgvector
- external search engine only if needed

## Media Architecture

Cloudinary:
- public images
- transformations
- responsive delivery
- logos
- covers
- article featured images
- OG images

Supabase Storage:
- import CSV/JSON
- raw source files
- temporary admin files
- private files

PostgreSQL:
- media metadata
- entity-media relationships
- alt text
- attribution
- Cloudinary IDs

## Cron / Scheduled Jobs

Use Cloudflare Cron Triggers.

Jobs may include:

- cleanup anonymous AI results
- generate deadline alerts
- aggregate analytics
- mark outdated verification records
- refresh sitemap data
- process lightweight import jobs

Heavy jobs must be chunked and store progress in the database.

## Repository Structure

Recommended:

src/
  components/
  layouts/
  lib/
  pages/
  styles/

supabase/
  migrations/
  seed.sql

scripts/
  import/
  maintenance/

docs/
  phases/
  prompts/
  archive/

public/

## Environment Variables

Public:

- PUBLIC_SUPABASE_URL
- PUBLIC_SUPABASE_ANON_KEY
- PUBLIC_SITE_URL
- PUBLIC_SITE_NAME

Private:

- SUPABASE_SERVICE_ROLE_KEY
- SUPABASE_DB_URL
- CLOUDINARY_API_KEY
- CLOUDINARY_API_SECRET
- GEMINI_API_KEY
- CRON_SECRET
- ADMIN_SETUP_SECRET

Never expose service role keys, AI keys, Cloudinary secrets, or cron secrets to the browser.