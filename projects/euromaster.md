[← All projects](../README.md)

## Euromaster — industrial equipment e-commerce and company platform

Euromaster Georgia ([euromaster.ge](https://www.euromaster.ge)) has supplied industrial equipment in Tbilisi since 2010. It sells polyethylene pipe-welding machines, pipes and fittings, drain-cleaning and CCTV pipe-inspection equipment, and tools. It also provides field services: pipe welding, sewer cleaning, CCTV inspection and concrete drilling. It manufactures HDPE segment fittings and reservoirs, and runs a vocational academy for water-utility specialists.

The platform replaces the company's old WordPress/WooCommerce site with a custom Next.js application. It combines a product catalogue and shop, a marketing site for the services, manufacturing and academy, an admin panel with inline content editing, and an AI assistant. Its users are contractors, utilities and other businesses buying equipment, people looking for the company's services, and students.

**Stage:** live in production and updated in weekly releases. The catalogue, the company pages and content editing are in daily use.

**Not finished:**

- Online card payments wait on bank onboarding and production credentials.
- Transactional email, the AI chatbot and error monitoring each wait on a production key or account.
- The customer account area and contact form need fixes.
- The legal pages need final texts.

**Status legend**

| Status | Meaning |
|---|---|
| **Working** | Live in production and in use |
| **Built** | Complete, but waits on an outside step |
| **Partial** | Some parts work, others don't |
| **Planned** | Not built yet |

### Public site and company pages

| Feature | What it does | Status |
|---|---|---|
| Home page | Server-rendered landing page: hero slider, featured products, product categories, services, company figures (15+ years, 2,000+ customers, 10+ international brands) and the partner logos | Working |
| Services | One page per service. Pipe welding covers butt fusion, electrofusion and socket welding, the machine fleet, and the HÜRNER machines with Georgian-language menus, calibration service and warranty. Sewer systems covers mechanical and hydrodynamic cleaning, vacuum pumping and preventive maintenance. CCTV inspection uses RICO CROSS\|TOUCH robots with WinCan inspection software, and the pages include the WinCan film. Concrete drilling has its own page | Working |
| Manufacturing | HDPE segment fittings, reservoirs made from SIMONA AG material, and a gallery of real photos from the group's pool and reservoir plant. Video slots stay hidden until a film is uploaded | Working |
| Academy | The 2-year wastewater operations programme run with the state college "Spectri", the German Cooperation (GIZ) and Germany's IKT institute. Also short welding courses by pipe-diameter grade and EN 13067 certification training | Working |
| About, projects, media | Company history, the public–private partnership with the Ministry of Education, completed projects, company and service films, and an admin-editable photo and video gallery | Working |
| Partners | One list of 17 partner logos, shown on the homepage and in the footer. Some link to the partner's site; RICO's links to the RICO page that lists Euromaster as a partner | Working |
| Subsidiaries | Pages for the group companies 3D Lab and Euromaster Industry (pools) | Working |
| Legal pages | Privacy, terms, delivery and returns pages exist, but the final legal texts are still placeholders | Partial |
| Languages | Georgian interface with bilingual page titles. Other languages use a machine-translation widget | Working |

### Catalogue, search and shopping

| Feature | What it does | Status |
|---|---|---|
| Product catalogue | About 560 products imported from the old shop, with images, specifications and variants. Eleven product types each have their own attribute fields, such as welding range or power. Prices include VAT | Working |
| Categories and mega menu | Category tree and a curated mega menu built to match the old site's navigation. Admins edit both | Working |
| Search and filters | Catalogue listing with category, brand and price filters, sorting and pagination. Results come from a cached server API | Working |
| Brands | Brand pages and a brand directory | Working |
| Cart, wishlist, compare | Stored in the browser. The cart computes totals with VAT and applies coupons | Working |
| Coupons | Percentage and fixed discounts with validity rules, managed in the admin panel | Built (used only through checkout) |
| Checkout | Collects the customer's details and delivery address, creates the order, and sends the buyer to the chosen bank's payment page | Built (waits on live payments) |
| Online card payments | Integration with Bank of Georgia and TBC Bank's card payment APIs: server-verified callbacks, replay protection, reconciliation of lost callbacks, refunds that restock items, and order state rules (a refunded or cancelled order is never revived). The Bank of Georgia flow passed sandbox testing, including a real 1 GEL card payment. An optional multi-company payment orchestrator is also built, behind a switch that is off | Built (not live: waits on bank onboarding and production credentials) |
| Customer accounts | Registration and login work. The account area (order history, addresses) needs fixing | Partial |

### Content management and inline editing

| Feature | What it does | Status |
|---|---|---|
| Inline editing | A signed-in admin turns on edit mode on any public page and edits texts, images and videos in place. Changes reach every visitor after the page cache refreshes | Working |
| Editable lists | Repeating blocks are editable lists with field types for text, images, links, icons and videos: service cards, equipment, partners, stats, galleries, course lists and the like. They can be edited inline or on a central admin page. Every value is validated on the server | Working |
| Fully editable pages | The newest pages, including the About page, have every text, image, video and list editable, while visitors see exactly the same page as before | Working |
| Uploads | Images and videos go to cloud storage. Uploaded videos are checked by their real file type, not the type the browser declares | Working |
| Navigation editor | Admins edit the mega menu from the admin panel | Working |
| HTML safety | All CMS HTML is sanitised, and media and link addresses are checked against allow-lists before they render | Working |

### Admin panel

| Feature | What it does | Status |
|---|---|---|
| Products, categories, brands | Create and edit products, with forms that adapt to each product type, images, variants and attributes | Working |
| Orders and payments | Order list, statuses and payment records, with refunds handled through the bank integration | Built (no live payments yet) |
| Inventory | Stock is tracked per variant, and every change is a stock movement with a reason. Paid orders reduce stock automatically, and refunds restock. Manual corrections use row locks so concurrent edits are safe. A low-stock dashboard widget is included | Working (the weekly low-stock email waits on email setup) |
| Users and roles | Roles: super admin, admin, manager, customer. A higher role manages lower ones | Working |
| Admin security | TOTP two-factor sign-in, where each code works only once. Sign-in lockout by account, IP and network, with a super-admin view. Server-side admin sessions let each admin see where they are signed in and revoke devices. Changing a password signs the other sessions out | Working |
| Analytics | Revenue summaries rebuilt by a daily job | Working |
| Settings | Shop settings: VAT, currency and maintenance mode | Working |

### AI

| Feature | What it does | Status |
|---|---|---|
| Website chatbot | A Claude-powered assistant that answers product and company questions from a curated set of company facts | Built (waits on a production API key) |
| llms.txt | A machine-readable summary of the company for AI assistants and search engines: services, academy, partners and pages | Working |

### SEO and automation

| Feature | What it does | Status |
|---|---|---|
| Metadata | Bilingual titles, descriptions, canonical URLs and Open Graph tags on every page | Working |
| Structured data | Organisation and product JSON-LD | Working |
| Sitemap and robots | Generated automatically from the live catalogue and pages | Working |
| Analytics | Google Analytics 4 | Working |
| Scheduled jobs | Daily revenue roll-up, payment reconciliation for stale orders, and a weekly low-stock report | Working (the report email waits on email setup) |

### Monitoring and operations

| Feature | What it does | Status |
|---|---|---|
| Health endpoint | A lightweight uptime check | Working |
| Post-deploy checks | After every release, a scripted check opens every key page and new asset, counts the expected content, verifies the security headers, and watches for server errors for several minutes | Working |
| Error monitoring | Sentry is wired into the code but not yet switched on | Partial |
| Transactional email | Order, contact and report email templates exist. A production mail account is not configured yet | Built (waits on the mail account) |
| Contact form | The form exists, but enquiries are not delivered yet | Partial |

### Security

| Feature | What it does | Status |
|---|---|---|
| Request protection | A per-IP rate limit across the site, plus per-route limits. CSRF protection on every state-changing request. Bank callbacks are verified by signature instead | Working |
| Security headers | HSTS, a Content Security Policy, nosniff, referrer policy and frame protection, checked after every deploy | Working |
| Access control | Role-based permissions on every admin API, server-side session checks, and protected account and checkout pages | Working |
| Secure engineering | Secret scanning and static security analysis on every change. A full security audit was held, and its critical and high findings were fixed | Working |

### Performance

| Feature | What it does | Status |
|---|---|---|
| Rendering | Server components with incremental regeneration. If the database cannot be read during a render, the page is marked and regenerated soon | Working |
| Caching | Server data caches use per-deployment keys and are refreshed on every admin save | Working |
| Images and media | Optimised responsive images, lazy loading, and video posters | Working |
| Performance audit | 54 findings, about 48 applied, including the homepage server-rendering split | Working |

### Testing and engineering

| Feature | What it does | Status |
|---|---|---|
| Unit and component tests | About 3,800 Vitest tests in 155 files. Critical checks are mutation-tested to confirm they catch real regressions | Working |
| Public-page snapshot tests | Playwright renders 14 public routes from a seeded database and compares their text with approved snapshots, so any unintended visible change fails the build | Working |
| Quality gates | ESLint, Prettier, TypeScript, Semgrep, gitleaks and dependency audits on every pull request head. GitHub Actions runs the same checks | Working |
| Release process | Feature branch, then pull request, then a verified merge into develop, then the release to main with the owner's approval. Read-only production data checks come before releases, and every release has a rollback target | Working |

### Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4 |
| Data | PostgreSQL (Neon) with Prisma 6 |
| Auth | NextAuth v5, bcrypt, TOTP two-factor |
| Hosting and storage | Vercel, with Vercel Blob for uploads |
| Client state | Zustand |
| AI | Anthropic Claude API |
| Payments | Bank of Georgia and TBC Bank card APIs; optional payment orchestrator |
| Testing | Vitest, Testing Library, Playwright |
| Email and monitoring | Nodemailer, Sentry (not yet active) |
