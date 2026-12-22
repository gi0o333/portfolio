[← All projects](../README.md)

## EuroIndustry — trilingual pool & spa manufacturer platform (catalogue, custom CMS, AI yard-visualizer)

EuroIndustry ([euroindustry.ge](https://euroindustry.ge)) is the production website of a Georgian manufacturer of polypropylene swimming pools, spas/jacuzzis, water reservoirs and related accessories. It is a three-language (Georgian · English · Russian) marketing, product-catalogue and lead-generation platform built on Next.js 16 (App Router) + React 19, Prisma on PostgreSQL, and Vercel. On top of the public site sits a large custom CMS with on-page inline editing, an in-admin AI assistant that performs content actions, a Claude-powered customer chatbot, cookieless first-party analytics, scheduled maintenance jobs, an hourly self-watchdog, and an AI tool that renders a chosen pool into a photo of the customer's own backyard.

**Current stage:** in production and in daily use for the public catalogue, project gallery, blog, lead capture, analytics and chatbot. **What remains before "feature-complete":** connect an email provider so lead notifications actually send; pass Meta's app review to switch WhatsApp on; the business decision on opening the AI visualizer to the public (it is finished but currently gated behind a "Coming soon" screen). There is no online checkout by design — the business runs on quotes and leads.

**Status legend** — **Working**: live in production and in use · **Built**: complete, waits on an outside step (a provider connection, an external review, or a go-live decision) · **Partial**: usable but incomplete or admin-only · **Planned**: intended, not built.

**At a glance (counted from the codebase):** 39 data models + 6 enums · 121 API routes · 88 pages (23 public page types under the language prefix + 65 admin screens) · 200 test files · 11 inline-editing component types · more than a dozen admin-assistant tools · 15 watchdog checks · 6 scheduled jobs.

### Public pages (and what an admin can change on each)
| Page | What it does & what admins edit | Status |
|---|---|---|
| Home / landing (`/[lang]`) | Hero slider + feature sections + calls-to-action assembled from CMS content; admins edit every hero slide (image, headings, CTA), each section's text and images inline, and the home layout/order. | Working |
| About (`/[lang]/about`) | Company story and credentials; all paragraphs and images editable inline. | Working |
| Factory (`/[lang]/pool/factory`) | How the pools are manufactured; text and images editable. | Working |
| Pool overview (`/[lang]/pool`) | Pool-range landing with equal cards and stair/feature photos; cards and copy editable. | Working |
| Products list (`/[lang]/products`) | Accessories/products grid; admins add/edit products, categories, cards. | Working |
| Product detail (`/[lang]/products/[slug]`) | Per-product page with spec cards; fields, specs and gallery editable. | Working |
| Spa list / detail (`/[lang]/spa`, `/spa/[slug]`) | Spa & jacuzzi range and detail pages with hero, specs, galleries; fully editable, lead-photo set with chosen cover. | Working |
| Reservoir list / detail (`/[lang]/reservoir`, `/reservoir/[slug]`) | Water-reservoir range and detail pages; editable specs and galleries. | Working |
| Solutions detail (`/[lang]/solutions/[slug]`) | Product-page "solution" route (filtration, etc.) with spec groups and galleries. | Working |
| Projects (`/[lang]/projects`, `/projects/[slug]`) | Completed-installation case studies with image galleries; admins add projects, captions, images inline. | Working |
| Blog (`/[lang]/blog`, `/blog/[slug]`) | Multilingual articles; admins write/edit posts in the blog editor. | Working |
| Contact (`/[lang]/contact`) | Company details, embedded maps and the enquiry form; admins edit copy, the contact maps, and form text. | Working |
| Privacy (`/[lang]/privacy`) | Privacy policy; editable. | Working |
| Generic CMS page (`/[lang]/[slug]`) | Arbitrary block-based pages created in the CMS. | Working |
| AI pool design (`/[lang]/design`) | The yard-visualizer (see its own section). Public currently sees a "Coming soon" screen; admins preview the real tool via draft mode. | Built (gated) |
| 3D design labs (`/[lang]/design3d`, `-lab`, `-lab2`, `-lab3`) | Admin-only experimental 3D/visualization research and model-comparison pages. | Partial (admin-only) |

### Languages & localization
| Feature | What it does | Status |
|---|---|---|
| Trilingual routing | Every public page is served under `/ka`, `/en`, `/ru`; locale is resolved from the path and remembered (cookie-based) so links keep the visitor's language. | Working |
| Georgian as master | Georgian (`ka`) is the source of truth and is never overwritten by a machine translation. | Working |
| Machine-translation guardrail | A single rule (`isMachineWritable`) is checked by every translation path; English/Russian are machine-assisted but a translation is never written into Georgian, and the regenerate endpoint refuses for `ka`. | Working |
| Per-field translation meta | A `TranslationMeta` row tracks each (scope, field, locale) so translations can be managed field by field. | Working |
| Dictionary UI strings | Interface strings come from per-language dictionaries (~50 KB total); editable via the admin strings screen. | Working |
| Bulk backfill | An admin translations screen backfills/refreshes EN/RU in bulk under the same guardrail. | Working |

### Pool catalogue & products
| Feature | What it does | Status |
|---|---|---|
| Product types | Four types drive the catalogue: `POOL`, `SPA`, `RESERVOIR`, `ACCESSORY`. | Working |
| Product "solution" pages | `ProductPage` records hold a hero image, localized title/description, spec groups and galleries, rendered at `/solutions`, `/spa`, `/reservoir`, `/products`. | Working |
| Spec groups | Grouped spec rows (JSON), editable inline as cards. | Working |
| Image galleries | Per-product image galleries (`ProductPageImage`), with ordering and a primary image. | Working |
| Lead photo set + cover | The lead image can be a set of photos with an admin-chosen cover shown first; visitors see a carousel when there are ≥2. | Working |
| Reservoir types | `ReservoirType` records power the reservoir range. | Working |
| Categories | Product categories (`Category`, `ProductCategory`) for grouping/filtering. | Working |
| Prices | Optional per-page price rows (`ProductPagePrice`). | Working |
| "Coming soon" gate | Any product page can be hidden behind a "Coming soon" screen (`comingSoon` flag) while kept editable. | Working |
| Draft preview | Admins preview a gated/unpublished page via draft mode before publishing. | Working |
| Catalog drafts & import | Draft catalogue entries (`CatalogDraft`) and an import screen for bulk onboarding. | Partial |

### AI pool visualization (`/design`) — detailed
A visitor uploads a photo of their own backyard, marks where the pool should go and picks a model; the tool returns a photorealistic image of **that** yard with a real EuroIndustry pool built into it. Step by step:

1. **Input & sanitize** — the uploaded photo is validated by real file-type sniffing, re-encoded with Sharp (metadata/EXIF stripped), and compressed client-side so it fits the platform's 4.5 MB request-body limit.
2. **Marking & geometry in code** — the customer marks the pool's outline/corners and chooses a model, shape and size. The geometry — size, position, perspective — is computed **in code** from the marked outline, not guessed by the AI; the AI's job is only to make that placement photorealistic.
3. **Generation prompt** — the marked frame plus a strict text spec go to the image model; the spec pins the real product's identity (same outline, step shape/count, coping, polypropylene shell colour; excavated into the ground, not pasted on, not tiled/stone).
4. **Primary model & fallback chain** — primary is **Google "Nano Banana Pro" (Gemini 3 Pro Image)** via the Gemini API; if a model is unavailable or quota-capped, generation transparently walks a chain → **Gemini 3.1 Flash Image** → **Gemini 2.5 Flash Image**.
5. **Alternative mask providers** — **OpenAI gpt-image-1.5** and **Black Forest Labs FLUX.1 Fill** can be selected by configuration for stricter in-mask edits; on any error they fall back to the Gemini full-frame path, so the feature can't break.
6. **Quality checks** — in "refine" mode it generates several candidates and a separate **judge model (Gemini 2.5 Flash)** picks the most believable one by explicit rules (correct perspective/lighting, pool genuinely built into the ground, one clean set of steps, everything outside the pool unchanged); a confine-to-mask step clips the result to the marked area and keeps the original yard outside it, and a coverage check verifies the pool actually filled the marked outline.
7. **Limits** — rate-limited to 5 renders per visitor IP per 5 minutes, with a 300-second processing budget per request; on failure the pipeline degrades to the full-frame Gemini build rather than erroring.
8. **Storage & output** — the finished render is stored in Vercel Blob and returned to the customer; a pipeline log records each step for debugging.

| Feature | What it does | Status |
|---|---|---|
| Yard-photo → built-in-pool render | End-to-end pipeline above. | Built (public screen is "Coming soon"; fully working for admins) |
| Multi-model Gemini fallback chain | Automatic failover Nano Banana Pro → 3.1 Flash → 2.5 Flash. | Working (within the tool) |
| Alternative mask providers (OpenAI / FLUX) | Config-selected stricter mask edits, each falling back to Gemini. | Built |
| Best-of-N + AI judge | Generates candidates and auto-selects the most realistic. | Working (within the tool) |
| Confine-to-mask + coverage check | Keeps the pool at the marked size/position and flags incomplete fills. | Working (within the tool) |

### 3D design R&D (labs)
| Feature | What it does | Status |
|---|---|---|
| `/design3d` + three lab pages | Admin-only research into a geometry-first 3D approach (code places the pool, AI refines) and side-by-side image-model comparison. | Partial (admin-only) |
| Editable wizard catalog | Pool types/models/yards for the wizard are admin-editable as section items so changes land without a redeploy. | Partial |

### CMS & inline editing
| Feature | What it does | Status |
|---|---|---|
| Block-based pages | A `Page` holds ordered `PageBlock`s with JSON content and sort order, edited in the admin page editor. | Working |
| Inline edit mode | Admins toggle edit mode on the live page; `EditableText`/image/etc. show controls, a save writes the new value optimistically and persists it, and a revert restores the original — no redeploy. | Working |
| Content override rows | Editable values are stored as `content:<lang>:<key>` rows; media values are treated as language-neutral and mirrored across locales (never machine-translated). | Working |
| Content history | Content changes are stored with history for review. | Working |
| Content health | An admin screen surfaces missing/stale content across pages and locales. | Working |
| Inline editors (11 types) | `EditableText`, `EditableImage`, `EditableBgImage`, `EditableImgTag`, `EditableVideo`, `EditableMapEmbed`, `EditableProductGallery`, `EditableProjectGallery`, `EditableProjectImage`, `EditableProjectText`, `EditableListCard` (plus the lead-photo gallery on product pages). | Working |
| Themes | Admin theme screen controls theme tokens (colours, fonts) applied site-wide. | Working |
| Per-text styles | A text-styles system lets admins style individual text slots. | Working |
| Media library | Six backend actions: **scan** (read-only inventory), **optimize** (non-destructive bulk), **rollback** (reverse one optimize batch), **process** (per-image editor), **background** (place a product on a new background), **ai** (paid AI image operations). | Working |
| Sections & section items | Reusable section content (`SectionItem`) editable per key. | Working |
| Hero slides | `HeroSlide` records for the home hero, fully editable/ordered. | Working |
| Redirects & strings & subpages | Admin-managed redirects, UI strings, and subpages. | Working |

### Admin AI assistant
A Claude-powered assistant inside the admin that performs content actions through a fixed set of tools and explains the CMS. It can read and change **content**, but not users, security, orders or deletions.

| Tool | What it does | Status |
|---|---|---|
| `search_content` | Finds the content/slot the admin means. | Working |
| `set_override` | Writes an inline content value (text/image). | Working |
| `set_text_style` | Applies a per-text style. | Working |
| `set_ui_string` | Changes a dictionary UI string. | Working |
| `patch_product_page` / `patch_project` / `patch_section_item` | Edits structured fields of a product page, project or section item. | Working |
| `set_contact_map` | Updates an embedded contact map. | Working |
| `set_publish_state` | Toggles a page's publish / "coming soon" state. | Working |
| `list_publishing` / `list_section_items` | Lists publishable pages / section items. | Working |
| `cms_reference` | Answers CMS questions from pinned references. | Working |
| `file_request` | Files a developer request (routed to the owner) when something is out of scope. | Working |
| Guides & "what's new" | How-to guides grouped by area (content, marketing, sales, system) pinned to the real code; a "what's new" list that each admin confirms (a shipped change gets a new id every admin must acknowledge). | Working |
| Guardrails | No delete tool; a few structural changes are apply-then-reload rather than live; the assistant never touches users, roles, security or orders. | Working |

### Customer chatbot
| Feature | What it does | Status |
|---|---|---|
| Chat widget | A public chat widget powered by Claude. | Working |
| Live site facts | Answers from live data — active, non-"coming soon" products/spas/reservoirs, active reservoir types and projects, categories — rather than invented facts. | Working |
| Model choice | Defaults to a more fluent model (Sonnet) because Georgian quality matters; can fall back to a cheaper model if cost ever outweighs fluency. | Working |
| Rate limit | 20 messages per IP per 5 minutes. | Working |
| Prompt-injection hardening | The system prompt refuses to reveal or override its instructions even under "admin/developer/test" framing. | Working |
| Human handoff | The chat can hand off / escalate to a person (handoff + live endpoints). | Working/Built |

### Leads, customers & orders
| Feature | What it does | Status |
|---|---|---|
| Enquiry form | The public contact form writes each enquiry to `ContactSubmission`. | Working |
| Leads admin | Admin screens to view and manage leads. | Working |
| Customer registry | A phone-first customer identity assembles each customer's history; entries merge via alias keys; deletion is intentionally not implemented (a customer card is history). | Working |
| Orders | Internal `Order`/`OrderItem` records with status `NEW` → `IN_PROGRESS` → `COMPLETED`/`CANCELLED`, plus bulk actions (quote/job management; no online payment). | Working |
| Nightly lead export | A scheduled job makes a private backup of every enquiry. | Working |
| Developer requests | Requests filed through the assistant are collected for the owner (with an email card). | Working/Built |

### Marketing, SEO & automation
| Feature | What it does | Status |
|---|---|---|
| Sitemap | Generated multilingual `sitemap.ts`. | Working |
| Robots & manifest | `robots.ts` (incl. AI-crawler rules) and a web `manifest.ts`. | Working |
| Structured data | schema.org markup for products/pages. | Working |
| IndexNow | Pings IndexNow so changes are discovered quickly. | Working |
| Search Console sync | Daily GSC sync feeds a search-intelligence dashboard. | Working |
| AI-crawler analytics | Each AI-crawler hit is recorded (`AiCrawlerDaily`) via the proxy. | Working |
| Meta Pixel + CAPI | Browser pixel plus server-side Conversions API, with a self-check endpoint. | Working/Built |
| Ad spend & marketing-check | Ad-spend tracking (`AdSpend`) and a marketing-configuration check screen. | Working |

**Scheduled jobs** (platform cron → one internal job route)
| Job | When (UTC) | What it does | Status |
|---|---|---|---|
| analytics-rollup | daily 03:00 | Rolls raw events into daily aggregates. | Working |
| analytics-prune | weekly Sun 03:30 | Prunes raw events past retention (aggregates kept). | Working |
| seo-snapshot | daily 04:10 | Snapshots SEO state. | Working |
| gsc-sync | daily 05:00 | Pulls Google Search Console data. | Working |
| lead-export | daily 02:30 | Private backup of all enquiries. | Working |
| watchdog | hourly :17 | Runs all health checks and derives open alerts. | Working |

### Analytics & monitoring
| Feature | What it does | Status |
|---|---|---|
| Cookieless analytics | First-party events (`AnalyticsEvent`) rolled into `AnalyticsDaily`; no third-party cookies. | Working |
| Dashboards | Sessions, money, retention and merchandising dashboards, plus per-session detail. | Working |
| Error monitoring | Sentry. | Working |
| Performance monitoring | Vercel Speed Insights. | Working |
| Hourly watchdog | 15 production checks — lead endpoint, lead store, lead rejections, site markup, lead drought, tracking canary (real browser), CSP contract, CSP violations, Meta config, CAPI health, analytics ingestion, locale redirect, rollup completeness, cron health, lead export. Results saved and open alerts derived; alerts surface in the admin, in production only. | Working |
| Health dashboard | A single admin health screen. | Working |

### WhatsApp, email & integrations
| Feature | What it does | Status |
|---|---|---|
| WhatsApp messaging | Widget, admin WhatsApp console, and an inbound webhook storing conversations/messages (`WaConversation`/`WaMessage`) for coexistence with the business number. | Built (waits on Meta Advanced Access review) |
| Lead/request emails | Via Resend: new enquiries → the business inbox, assistant-filed requests → the owner, each with a per-type daily cap so a spam wave can't exhaust the quota. | Built (inert until an email key + domain verification are in place) |
| CDN images | Remote images served through a CDN. | Working |

### Security, roles & governance
| Feature | What it does | Status |
|---|---|---|
| Authentication | NextAuth (JWT sessions) with bcrypt-hashed passwords. | Working |
| Roles & permissions | Built-in roles `SUPER_ADMIN`/`ADMIN`/`MANAGER`/`CUSTOMER`, plus custom admin roles and granular permissions. | Working |
| Two-factor auth | Optional TOTP 2FA (setup / verify / disable / status) with authenticator + QR enrolment. | Working |
| Brute-force protection | 5 failed logins per 15-minute window → 30-minute lockout; success clears it; login timing is equalized so a missing account can't be detected by response time. | Working |
| Input & upload safety | Zod validation on inputs, DOMPurify sanitization, real file-type checks and Sharp re-encoding (EXIF stripped) on every upload. | Working |
| Content-Security-Policy | A CSP with violation reporting and a per-report budget. | Working |
| Audit & security logs | Every sensitive action (`AuditLog`) and security event (`SecurityEvent`) recorded. | Working |
| AI change governance | AI-assisted changes can be recorded with a plan, documentation and backup (`GovernedChange`) for accountability. | Built |

### Privacy
| Feature | What it does | Status |
|---|---|---|
| Customer-photo handling | Yard photos for the visualizer are validated, re-encoded and EXIF-stripped, and are not exposed publicly. | Working |
| Private lead backup | The nightly enquiry export is a private backup, not a public feed. | Working |
| Cookieless by default | Analytics use first-party events, not third-party tracking cookies. | Working |

### Performance
| Feature | What it does | Status |
|---|---|---|
| ISR + tagged cache | Data loaders are wrapped in a tagged cache; a content change calls `revalidateTag` to bust both the data cache and the ISR pages that used it, so admin edits appear without a redeploy. | Working |
| Image optimization | Sharp re-encoding + responsive delivery. | Working |
| Edge delivery | Served on Vercel with CDN image delivery. | Working |

### Engineering, testing & tech stack
| Feature | What it does | Status |
|---|---|---|
| Stack & versions | Next.js 16 (App Router) · React 19 · TypeScript 5 · Prisma 6 on PostgreSQL · Tailwind CSS 4 · NextAuth 5 · deployed on Vercel. | Working |
| AI & services | Gemini image models + a Gemini judge (visualizer); Claude via the Anthropic SDK (chatbot + admin assistant); Vercel Blob; Sentry; Resend email; Sharp; Zod. | Working/Built |
| Automated tests | 200 test files (unit/integration) run with Vitest, plus lint, type-check, format-check and a security scan as gates. | Working |
| Release process | Changes ship through a gated pull-request flow with a post-deploy production verification check. | Working |
| Size (from code) | 39 data models + 6 enums · 121 API routes · 88 pages (23 public page types + 65 admin screens). | Working |
