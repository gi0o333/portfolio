[← All projects](../README.md)

## 3D Lab — e-commerce, 3D printing and photo-to-3D platform

A full-stack platform for **3D Lab**, a 3D-printing service in Tbilisi, Georgia, and an authorised reseller of Bambu Lab, Shining 3D and MINGDA. It covers:

- a bilingual storefront and a custom-built shop (no Shopify);
- an AI pipeline that turns a photo into a printable 3D model with an instant print quote;
- a two-way integration with the company's inventory platform (ERP);
- a CMS, SEO automation, marketing analytics, an admin panel with an AI assistant, and built-in server and business monitoring.

**Stage: almost finished.** The platform is live at [shop.3d-lab.ge](https://shop.3d-lab.ge). It has shipped 58 tagged releases in 11 weeks (v1.0.0 on 3 Oct 2026 to v1.30.1 on 20 Dec 2026). The brand's main domain, 3d-lab.ge, still runs the legacy store and moves to the platform at launch. Before launch, three steps remain:

- the payment provider activates live card orders;
- the e-mail and sign-in providers are connected;
- the photo-to-3D service opens to the public.

**Status legend**

| Status | Meaning |
|---|---|
| **Working** | Live in production and in use |
| **Built** | Complete and deployed; waits only on an outside step (a provider's activation, a key, a switch, or the public launch) |
| **Partial** | Some of it works; the rest is in progress |
| **Planned** | Scoped, not built yet |

### Public sites

| Feature | What it does | Status |
|---|---|---|
| [shop.3d-lab.ge](https://shop.3d-lab.ge) | The new platform: storefront, shop, services and customer area, in Georgian (default) and [English](https://shop.3d-lab.ge/en) | Working |
| [3d-lab.ge](https://3d-lab.ge) | The brand's main domain. It runs the legacy Shopify store today and switches to the new platform at launch, with the old URLs redirected | Planned (domain switch) |
| [Shining 3D event page](https://3dlab-shining-event.vercel.app/event) | Bilingual registration page for a live 3D-scanning event with Shining 3D (May 2026). It has an animated canvas point cloud. Each RSVP gets a branded confirmation e-mail with a calendar invite, and its details are logged to a spreadsheet | Working (event held) |

### Storefront and shop

| Feature | What it does | Status |
|---|---|---|
| Product catalogue | About 350 published products (printers, 3D scanners, filaments, resins, parts), synced from the inventory platform. Filaments are grouped into colour families, with strict rules for brand and colour names | Working |
| Cached storefront | Every visitor gets the same cached page. The cart badge, account menu and other personal details are filled in afterwards by one small session request, so pages stay fast for everyone | Working |
| Store and filters | Category filters with a live "show N results" count. When a filter finds nothing, it offers "remove X — N results". Also: colour swatches with counts, a filament/resin switch, price per kg or litre, and a remembered grid/list view | Working |
| Georgian search | Product names are in English. A Georgian stem dictionary matches Georgian searches to them, and searches that find nothing are recorded for the team | Working |
| Product pages | A full page per product: gallery with per-image alt texts in both languages, specs, multilingual content blocks and related products | Working |
| "Fits my printer" | A shopper saves up to 8 machines. The store then filters parts and accessories by the inventory platform's compatibility codes, and product pages say "fits your X". One rule drives both the database query and the page, so they always agree | Working |
| Buy-box upsells | Add-ons picked by hand for each product, or else in-stock accessories of the same brand that fit the machine. Each has its own quantity, capped by stock, and goes into the cart with the product | Working |
| Printer material guide | On a printer's page, it works out which filament or resin families the printer can use, from its technology, the spec sheet's support tiers and its nozzle type. It offers one in-stock product per family | Working |
| Product comparison | Picks comparable products: same kind first (FDM or resin, scanner type, material family), then the closest price, one per model. Their specs are lined up side by side | Working |
| Stock rule | No backorders: quantities are capped at stock. Sold-out products stay visible with a clear label, and low stock is flagged | Working |
| Georgian colour names | Every filament colour gets a Georgian name. The name comes first from a stored mapping (reviewed by an admin, or a one-time AI translation), then from a word dictionary. An hourly job fills gaps, and an admin board reviews them | Working |
| Delivery promise | The delivery line on a product page uses the same saved rules as the cart, so it never promises what checkout won't honour | Working |
| Hero slider | Full-width banners, posters placed on a slide, zoom-and-pan motion or video. Whether a picture fills or fits is decided on the visitor's screen, and the header colour follows the first slide | Working |
| Cart | A persistent cart with upsells and live stock; sold-out items cannot be bought | Working |
| Content pages | Home, services, portfolio, blog, about and contact, all edited from the CMS, plus a WhatsApp chat button | Working |
| Legal pages | Privacy, terms, cookies and refund policy, in Georgian and English | Working |
| Bilingual site | Georgian by default and English under `/en`. Every interface string is translated. Georgian text is never set in capitals, enforced in both styles and code | Working |
| Accessibility | Focus traps in the cart and navigation drawers, plus end-to-end tests for accessibility, focus and horizontal scrolling | Working |
| Error and outage pages | Localised not-found and error pages. During an outage, a "temporarily unavailable" page appears in the visitor's language | Working |

### Checkout, delivery and orders

| Feature | What it does | Status |
|---|---|---|
| Checkout | Three steps: contact, delivery and payment | Partial (works up to payment; card payment goes live with the provider's activation) |
| Stock hold | Reserves the items on the inventory platform before the bank page opens, and releases them when a payment ends without money. The platform frees a hold after 24 hours if a release is lost, and the bank page expires well inside that window | Working |
| Courier delivery (Onway) | The price comes from parcel weight and destination tier across about 1,600 zones, picked with a searchable zone selector. Zone data is refreshed daily, and parcel weights per product kind can be edited in the admin | Working |
| Office pickup | Pickup at the office, as a switchable delivery option | Built |
| Business checkout | A purchase-order number and a tax-document request are saved on the order, and cancellation can be requested later | Working |
| Guest orders | A signed cookie shows a guest's order result only to that buyer, and offers to create an account from the order details. Retrying a payment first checks that the order belongs to the visitor | Working |
| Attribution | The first and last marketing touch (UTM tags, ad click ids) are stamped on every order | Working |
| Order sync | Paid orders flow to the inventory platform, and status changes flow back | Working |
| Order e-mails | A team notice and a buyer confirmation, sent through an outbox. Each is sent once per order and retried with back-off, with a resend button and a test send | Built (sends once the e-mail provider is connected) |
| Order management | Allowed status moves are defined from state to state. Also a manual hold release, the full status history and the order e-mail log | Working |
| Abandoned carts | A list of abandoned carts for the team | Working |
| Abandoned-cart recovery | Reminder e-mails for abandoned carts | Planned |
| Courier dispatch, phase 2 | Paid orders registered with the courier automatically, with tracking numbers sent to the customer and the inventory platform | Planned |

### Payments and refunds

| Feature | What it does | Status |
|---|---|---|
| UniPay card payments | Hosted payment page with the 3D Lab logo, signed callbacks and status reconciliation | Built (live orders wait on the provider enabling API ordering for the merchant) |
| One provider per order | Each order remembers its payment provider. Callbacks, reconciliation and refunds always follow that provider, so switching providers never strands an order | Working |
| Credentials at rest | The merchant secret is stored encrypted (AES-256-GCM). The owner and super admins can edit it, but only the owner can reveal it, after re-authenticating | Working |
| Payment health check | Checks the settings, authentication, reachability, the callback route and recent callbacks. Problems become an admin to-do and an alert | Working |
| Test order | A real test order, which needs the admin's password and two-factor code | Built |
| Reconciliation | Every 30 minutes it asks the provider about payments still pending and recent failures, so a lost callback never leaves an order wrong | Built |
| Webhook ledger | Every provider callback is stored once, with one de-duplication key per provider. Bank of Georgia callbacks are verified by RSA signature, receipt and amount | Working |
| One "order paid" path | Every provider marks an order paid through the same single function | Working |
| UniPay refunds | Full and partial refunds through UniPay's API. Refund and same-day reversal callbacks mark the order refunded or partially refunded and notify the inventory platform. A failed refund restores the previous status, and refund records are de-duplicated | Built |
| Refund from the admin | A refund panel on the order page: amount (full or partial), reason, confirmation step and audit trail. Only the owner and super admins can use it, and it never refunds more than remains | Partial (in development) |
| Bank of Georgia (BOG) | A direct BOG provider behind the same payment interface, kept as a fallback. Real-money BOG card payments ran in production from Aug to Dec 2026 through an in-house payment orchestrator | Built |
| TBC Bank | Out of scope for v1 | Planned |
| Payment journal | Every payment attempt and callback, visible in the admin | Working |

### Photo-to-3D AI pipeline

The customer moves through a five-step studio: **Upload → Object → Style → 3D model → Print quote**. Each step has its own preview.

| Feature | What it does | Status |
|---|---|---|
| Service switch | The whole service sits behind an admin switch. When it is off, visitors see a "coming soon" page, and if the switch can't be read the service stays closed | Built (public launch pending) |
| 1. Upload | The browser shrinks the photo to 2048 px. The server accepts JPG, PNG or WebP up to 15 MB and checks the real file type from the bytes | Built |
| 2. Moderation | Before anything is stored, a Gemini model checks the image, and only an explicit "safe" passes. Nudity, violence, weapons, minors in unsafe contexts, hate symbols and copyrighted characters are refused, and so is any unclear answer or error | Built |
| 3. Object detection (SAM 2) | Automatic segmentation finds the objects in the photo. Masks that are too small, too large or too sparse are dropped, and the 8 largest are shown as transparent cut-outs to pick from | Built |
| 4. Refinement (SAM 2) | The picked object is segmented precisely into a clean cut-out with a transparent background | Built |
| 5. Style checkpoint | A Gemini image model draws front, side and back views in the chosen style: material, base, style and detail presets. The customer approves cheap 2D previews before the expensive 3D step | Built |
| 6. 3D generation | Hunyuan3D multi-view image-to-3D runs on hosted GPUs (fal.ai, with RunPod as an option). If the customer approved no views, the model makes its own, and falls back to a single view if needed | Built |
| 7. Measurement | The browser measures the mesh's volume and size at the chosen scale, as a live estimate. A price is never based on it alone | Built |
| 8. Mesh repair | The mesh is checked and repaired to a watertight solid (trimesh, pymeshfix), simplified to a printable triangle count, and measured again | Built |
| 9. Slicing | The model is exported to STL and sliced with PrusaSlicer, using the printer's and material's own profile, on a serverless worker. Filament grams and print minutes are read from the real G-code | Built |
| Quality presets | Standard (~25 s), High (default, ~50 s) and Ultra (~2 min). On self-hosted inference they set the generation steps and resolution; Ultra asks the hosted model for its premium tier | Built |
| Cost per model | Each step's AI cost is booked. A model costs about $0.24 in AI compute from a single view, and about $0.65 with approved multi-views | Built |
| Spend guards | Rate limits per session (bursts of 5, 30 models a day), per IP network (bursts of 15, 60 a day) and site-wide. On top come dollar caps set by the admin: per session $5 a day and $20 in total, per IP $15 a day, the whole site $25 a day. Every step reserves its estimated cost first; if the quota can't be read, the step is refused and an alert fires | Built |
| Provider quota breaker | When Gemini reports its daily quota used up, calls stop at once. An hourly probe re-opens them, and admins can check again by hand. It protects every Gemini feature, not only this pipeline | Working |
| Hosted and self-hosted inference | Production uses hosted GPU APIs, chosen by an admin setting at every step. A self-hosted GPU workstation runs Hunyuan3D-2, TRELLIS and a preprocessing set (BiRefNet, InsightFace, SAM 2.1, Real-ESRGAN) for development and as a fallback | Built |
| Outputs and preview | A GLB download and an in-browser 3D viewer (three.js) showing the model on the printer's build plate and inside its build volume. Also G-code, STL, and the cut-outs and style views | Built |
| Telemetry | Every step is traced with its timing and cost. The admin's print-jobs page shows 30-day cost, cost per provider and each job's steps | Built |
| File access | Models, G-code and repaired STLs are served only to the job's own session, the signed-in customer or print-job admins. A guest's jobs follow the person into their account after sign-in | Built |
| Erasure | Erasing a customer also deletes their photos, style views and the files of jobs that were never ordered | Working |

### 3D printing: quote and order

| Feature | What it does | Status |
|---|---|---|
| Quote page | Shows dimensions and volume. The customer picks material, printer and colour; size (20–300 mm); quantity (1–50); infill (5–100 %); and supports. It shows the total with a breakdown, then adds to cart | Built |
| Pricing engine | 3D Lab's own formula: material, electricity, printer depreciation, labour, consumables and design time, plus a failure allowance and margin. Printers and materials can be edited in the admin, with built-in tables as fallback. Margins are never shown to customers | Built |
| Printer profiles | Slicing profiles for each printer and material in the fleet (Bambu Lab, MINGDA), from an allow-list | Built |
| Print orders | Quote, then cart, then checkout. The print job is linked to its order before the bank page opens | Built |
| Print jobs in the admin | List and detail with cost and steps. The customer's source photo opens through an audited, short-lived link. Jobs can be retried or cancelled | Built |
| 3D styles | Style presets in four dimensions (material, base, style, detail), edited in the admin and fed into the style views | Built |
| Model-file upload | Customers upload their own STL, 3MF or OBJ for a quote | Planned |

### Customer accounts and loyalty

| Feature | What it does | Status |
|---|---|---|
| Sign-in | Four ways to sign in: verified e-mail; Google, matched on Google's account id, never the e-mail; Facebook, never linked automatically by e-mail and with Meta's data-deletion callback; and phone one-time codes | Built (providers being connected) |
| E-mail verification | The emailed link must be confirmed with a click, so mail scanners can't use it up. The waiting page never claims an e-mail was sent when none was | Built |
| Account security | Change or set a password, unlink a sign-in method, sign out everywhere. Sign-in attempts are limited per network, per account and per both; one-time code guesses are limited per phone and per network | Built |
| Customer cabinet | Orders with "buy again" and cancellation requests, addresses, profile, and invoices with bank details as a printable, save-as-PDF page | Built |
| My devices | Printers, scanners and AMS units, created from paid orders or added by hand, with warranty days left and compatible parts | Built |
| Business accounts | The legal form decides whether a 9- or 11-digit company id is checked. An admin reviews the company details (a verification mark, not a gate), and changing the company's identity resets that review | Built |
| Marketing consent | Asked per channel, unticked by default, with the version of the consent text recorded | Built |
| Data export | The whole account as JSON and the loyalty history as CSV | Built |
| Deletion request | A customer can request deletion, and withdraw the request, from the cabinet. The team works it through an erasure queue | Built |
| Loyalty | One identity per phone number across online, in-store, phone and B2B sales. Tiers (bronze to platinum) follow lifetime spend. Points are computed by the inventory platform and shown on the site, and they are spent in store | Partial |

### Inventory platform (ERP) integration

| Feature | What it does | Status |
|---|---|---|
| Incoming webhooks | The platform reports changes as signed events:<br>• stock and price (price is opt-in)<br>• compatibility<br>• product created, updated or deactivated<br>• loyalty<br>• customer updated or merged<br>• invoice issued or paid<br><br>Each event carries a bearer token and an HMAC signature, must arrive within a 5-minute replay window, and is de-duplicated. Secrets rotate with two keys | Working |
| Product intake | Goods received in the warehouse become a filled-in draft product, with the manufacturer's page found automatically | Working |
| Stock sync | A stock read endpoint and a bulk stock push. The site pulls changes every 30 minutes and runs a full nightly reconcile of names, quantities and compatibility | Working |
| Outbox | Events from the site to the platform (paid orders, holds, customers) are signed and retried with back-off. Admins can flush the outbox or retry an event by hand | Working |
| Customer sync | Verified customers are pushed to the platform and their loyalty balances mirrored back, on a schedule and on demand | Built |
| ERP catalogue compare | Paste or upload an ERP export, compare it with the site's catalogue, and add the missing items | Working |
| Received from the platform | One list of everything the platform has sent, with the drafts it created | Working |
| Inventory feed and bell | One line per platform change, with an unread marker per admin and contact details masked | Working |

### Catalogue automation

| Feature | What it does | Status |
|---|---|---|
| Publish rule | Nothing goes live without price, stock, category, names and descriptions in both languages, an image, specs and key features | Working |
| Brand rule | A product without a real brand is never published, and the team is told why | Working |
| Ready-to-publish notice | A notification when a draft becomes ready, whatever made it ready. It never publishes by itself | Working |
| Admin to-do | A "waiting for admin" tile, column and notification names the exact next human step: set the brand, pick a source page, add content or translate | Working |
| Official-source finder | Finds the manufacturer's page by product code, by the maker's own product name, and across regional stores. An AI judge scores candidates by content, and the finder learns from admin picks | Working |
| Catalogue auto-fill | An hourly job fills empty descriptions, specs, features and photos for drafts from official pages. It never publishes | Working |
| Photo offers | Live products with fewer than two photos are offered official photos, matched by how they look rather than by address, for one-click adding. Otherwise the product is marked "own photos needed" | Working |
| Importers | Import from a link (OpenGraph or JSON-LD), with AI (from model name to official page, deep extraction, translation, photo ranking), in bulk from JSON, or by a no-AI rules engine | Working |
| Fill from a link | Paste a product link, then preview, apply and undo. On a live product it proposes field changes for an admin to accept | Working |
| Bulk promote | Promote many drafts at once, copying each gallery into the site's own storage | Working |
| Image mirroring | Manufacturer images are copied into the site's own storage, keyed by a hash of the source | Working |
| "Why isn't it on the site?" | An ordered list of reasons a product is not live, each with its fix and who must act | Working |
| Field provenance | Every field records who wrote it last: the platform, AI, an admin, an import or a script | Working |
| Link integrity | Renaming a product's handle re-points hero cards, upsells, the featured row and banner links. An alert reports anything still pointing nowhere | Working |
| Fill from the old store | Copies content from the legacy store, on exact SKU matches only and into empty sections only, after a dry-run report | Built |
| Georgian text check | Translated text is checked to really be Georgian | Working |
| Polite crawling | A site that refused a request is skipped for up to 24 hours | Working |

### CMS

| Feature | What it does | Status |
|---|---|---|
| In-place editing | Edit texts, images and blocks directly on the live pages, with a rich-text editor. Edit mode uses the framework's draft mode, so editing never clears the cache for visitors | Working |
| Save safety | Between inline edits and section editors, the last save wins. If two admins edit the same thing, the second, outdated save is refused | Working |
| Hero banners | Draft, scheduled, live and ended states with start and end dates. A page refreshes at the next change, and an ended banner disappears even from a cached page | Working |
| Banner publish gate | The stored file is checked for size, quality, video length and weight. Publishing is refused with advice, while drafts are never judged | Working |
| In-browser media editor | Crop, trim and re-encode banner videos and pictures in the browser (WebCodecs), with a poster made from the first frame | Working |
| Homepage sections | Featured products, about cards with live counts (for example filament colours) and service cards, stored over built-in defaults | Working |
| Interface strings | Any interface text can be overridden per language from the admin | Working |
| Blog | Bilingual blog posts | Working |
| Media studio | Rotate, crop, pad, composite, add text and watermark. AI background removal, upscaling, background generation and alt texts. Prompt-driven bulk image edits with a review step and the cost shown | Working |
| Upload policy | Rules by purpose and permission: images and PDFs up to 16 MB, hero video up to 4 MB, never SVG. Large files go through short-lived signed upload links | Working |
| AI texts | Per area, AI text either goes live with an "AI" mark and can be reverted, or waits as a draft in a queue | Working |
| AI writer registry | A list of every AI writer in the platform and the gate its output passes | Working |
| Theme editor | Colours and fonts change live, without a deploy | Working |
| Logo slots | Separate logos for the header, the header over a dark hero, and the footer | Working |
| Service anchors | The services editor refuses to remove a service row that site links point to | Working |
| Content safety | Rich text is sanitised and interface-string keys are guarded | Working |
| Third-party registry | A list of the 26 outside services the site uses, each marked active, switchable or dormant. A test fails on any undeclared host or package | Working |
| Setup wizard | Eight steps with live checks: AI key, Search Console (tested before saving), scheduled-job health, product feeds, llms.txt, pending SEO drafts and the domain-switch checklist | Working |
| Footer and navigation | Footer links and sections | Partial (final texts pending) |
| Reusable CMS | The CMS is being turned into a shared "Universal CMS" for two sister company sites | Partial |

### SEO automation

| Feature | What it does | Status |
|---|---|---|
| Metadata | One builder writes every public page's title ("Name · 3D Lab"), description (cleaned and cut at 160 characters), canonical, hreflang, Open Graph and Twitter card. Products and blog posts use their own image. Admins can override a product's metadata | Working |
| Structured data | JSON-LD for: Organization; Store (LocalBusiness); WebSite with a site-search action; Product with Offer (SKU, brand, GEL price, availability); BreadcrumbList; and ItemList on category views | Working |
| Sitemap | Rebuilt hourly from static pages, categories, published products (with their last-modified dates) and published blog posts, with Georgian and English alternates | Working |
| robots.txt | Keeps cart, checkout and the API out of search, but lets the product feed in. Welcomes 11 AI crawlers by name, and closes the staging copy completely | Working |
| Canonical and hreflang | Every page is its own canonical in its own language: Georgian without a prefix, English under `/en`, Georgian as x-default. Filters, sorting and paging all point back to the store or category | Working |
| One canonical host | A switchable permanent redirect sends any other host name to the canonical one | Built (switched on at the domain move) |
| Legacy redirects | Built-in rules for the old store's pages and collections, each with an English twin. On top, an admin-managed redirect table (301 or 302) that keeps the visitor's language and counts hits | Working |
| Redirects manager | Admins add and edit redirects. Input is validated, and a rule that a built-in rule would shadow is refused | Working |
| llms.txt | A guide for AI assistants, generated hourly from the database: pages, categories with product counts and brands, and the top in-stock products, with a static fallback | Working |
| GEO readiness | A 0–100 score per product for generative search. It counts description, photos, specs, features, brand, price, stock and SEO metadata, and lists the weakest products with what each is missing | Working |
| AI traffic channel | Visits that come from AI assistants are counted as a traffic channel of their own | Working |
| Google Merchant feed | A product feed (also usable by Perplexity) with up to 6 images, availability and brand. If products can't be read it returns an error, never an empty feed, so the catalogue is never delisted | Built |
| Alt texts | Per image, in Georgian and English, written by AI per product or in bulk, or by a template | Working |
| Clean URLs | Product handles are plain ASCII, name the brand once and stay at most 80 characters | Working |
| noindex rules | The admin, unpublished products, the staging copy and outage pages are kept out of search, and any product can be excluded by hand | Working |
| Nightly AI meta drafts | Every night, AI drafts titles and descriptions for products that have none, 15 products at a time. The rules are enforced in code: title up to 70 characters, description 50–170, no markdown or emoji, must name the brand or model. Drafts wait for approval and never overwrite manual text | Working |
| Nightly SEO audit | Finds uncovered products, long titles, descriptions of the wrong length, duplicate titles and pending drafts | Working |
| Search Console | A nightly sync of clicks, impressions, CTR and position, with the top queries and pages | Built (needs the Search Console connection) |
| SEO console | One admin page with: 28-day search performance, metadata coverage, the audit, an AI draft queue with bulk approve, GEO readiness and the redirects manager | Working |
| Per-product SEO editor | A Google result preview with traffic-light checks for title and description | Working |
| Search insights → SEO | Turns a real search term into a keyword-targeted AI draft for a chosen product | Working |
| Index monitoring | URL inspection sweeps and IndexNow notifications | Planned |

### Marketing and analytics

| Feature | What it does | Status |
|---|---|---|
| First-party event tracking | The browser reports page views, product views, cart views, checkout starts, searches (with result counts), clicks, time on page, scroll depth and web vitals (from a quarter of page loads). The server records cart changes and completed checkouts. Events are batched and rate-limited, and staff visits are excluded | Working |
| Attribution | Captures UTM tags and ad click ids. The first touch is kept 90 days and the last touch 30 days, sorted into seven channels and copied onto each order | Working |
| Consent and tags | GA4, Google Ads, Meta Pixel and Clarity load only after "accept all". GA4 receives the purchase once per order, with nothing personal. Cookieless Plausible needs no consent | Built (tag IDs go in at the domain switch) |
| Daily rollups | Nightly summaries of sessions, funnel, orders, revenue and searches keep the dashboards fast after raw events are pruned | Working |
| Analytics dashboard | 28-day scorecards (revenue, orders, sessions, conversion, average order value, returning buyers), each with a sparkline and comparisons with the previous period and the previous year. Also:<br>• a 30-day funnel<br>• 12-month revenue, new vs returning customers<br>• channel revenue<br>• a 30-day revenue forecast<br>• top products and stock alerts<br>• a live event stream<br>• traffic sources<br>• loyalty segments<br><br>It refreshes itself and exports to CSV | Working |
| Retention | Repeat-purchase rate against a benchmark, median days between orders, a cohort heatmap, a 12-month lifetime-value curve and loyalty tiers | Working |
| Merchandising | Products with many views but few purchases, revenue at risk on sold-out products (views × conversion × price), zero-result searches and stock alerts, each linking to the product | Working |
| Sessions | The last 30 days of sessions with channel, location, device, landing page and conversion, filterable. Each one opens as a timeline of its events | Working |
| Search insights | On-site searches compared with the previous period, zero-result searches, Google "striking distance" queries (positions 4–20, scored by expected clicks) and traffic from AI assistants | Working (the Google part needs Search Console) |
| Ad spend | A monthly ledger of spend by platform and campaign | Partial (return on ad spend is not computed yet) |

### Admin panel

| Feature | What it does | Status |
|---|---|---|
| Non-public entry | The admin answers only on a private entry; everywhere else it returns "not found" | Working |
| Roles and levels | Owner, super admin, admin, manager and staff, with access granted per section. A role can be granted only up to the granter's own level, and the owner account is protected | Working |
| Staff sign-in | Timing never reveals whether an account exists. Two-factor codes are single-use and their secrets encrypted, with recovery codes. Sign-in attempts are limited in three ways. Google sign-in works for the company domain | Working |
| Password policy | Every password is checked against a list of 30,000 leaked passwords, with an optional online breach check | Working |
| Re-authentication | Owner-level saves ask again for the password and two-factor code | Working |
| Sessions | Session lists, revoking sessions and an idle timeout. Ending another admin's sessions locks that account's record first | Working |
| Governance settings | Settings only the owner may change, enforced in code and by the database | Working |
| Data grids | One grid engine for every list:<br>• a query language that folds Georgian to Latin<br>• facets and fast paging<br>• the whole state kept in the URL<br>• saved views that can be shared, pinned and watched<br>• bulk edits with preview and undo | Working |
| Exports | CSV exports that open correctly in Excel, use Tbilisi time and are guarded against formula injection. Every export is audited | Working |
| Command palette | A Cmd-K search across products, drafts, orders and customers, limited to what the admin may see | Working |
| Products | Work queues, a readiness column, and bulk publish, hide and move with undo | Working |
| Customers | A registry with typed filters and a full customer card, with merge, block, sign-out and notes | Working |
| Masked contacts | Contact details are masked in lists. One click reveals them, within an hourly limit per admin, and each reveal is audited | Working |
| SMS code log | A log of one-time code deliveries; the codes themselves are never shown | Working |
| Invoices and companies | Invoices come from the inventory platform. Admins can resend them and record the tax document; companies get notes and a verification mark | Working |
| Point of sale | In-store sales: find or create a customer by phone, autocomplete products, override a price (never to zero), and see whether the customer earns points | Built |
| Test buttons | A test alert to the alert channel and a test e-mail to the admin's own address | Working |
| Maintenance write freeze | A read-only mode for migrations. Every write is refused politely, partners are told to retry, and reading keeps working | Working |

### AI assistant and task board

The assistant lives in the admin. It is fully built and tested, and it is switched off until the owner sets a monthly spending cap.

| Feature | What it does | Status |
|---|---|---|
| Assistant panel | A drawer beside every admin page, showing the admin's own conversations and privacy notices. It sends one message at a time | Built (off until a cap is set) |
| Models | Claude Sonnet by default, and a deep mode on Claude Opus for the owner, with adaptive thinking. Every Claude call goes through one entry point | Built |
| Tool: where am I | Reads the page the admin is on: its area, the content item and any selected text | Built |
| Tool: search content | Searches the whitelisted text of 12 content tables the admin may read | Built |
| Tool: get item | Reads one content item's allowed fields | Built |
| Tool: list items | Lists content items with id, label, order and published state | Built |
| Tool: publishing | Shows what is draft and what is published for blog posts, banners and hero slides | Built |
| Tool: admin map | Lists the admin areas this admin can reach | Built |
| Tool: what waits | Counts AI texts and catalogue drafts waiting for a decision | Built |
| Read-only by design | It can't change anything; it tells the admin where in the panel to make a change. Tool results and quoted data are treated as data, never instructions. It never invents prices, stock or product facts | Built |
| What it can never read | Customers, orders, payments, admin accounts, settings, logs, prices, stock and SKUs. A test pins this deny-list | Built |
| Permissions | The owner grants assistant access. It is checked again before every model call and every tool call, with a brake of 20 turns a minute per admin | Built |
| Privacy | Secrets, e-mails and phone numbers are masked before a message is stored or sent. Audit rows hold only ids and counts, and conversations are kept 90 days | Built |
| Cost control | A monthly dollar cap (0 stops it, unset keeps it off) and an optional daily cap per admin. Each call reserves its cost and is then settled at the real cost, with a warning at 80 %. A conversation is limited to 30 messages and 150k tokens | Built |
| Write tools | Changes proposed by the assistant and applied only after a person confirms | Planned |
| Task board | An admin's request that no tool can fulfil becomes a task: bug, feature or content, with priority P1–P4. It moves backlog → ready → in progress → review → done, with limits on work in progress. Acceptance criteria are checked by test, manual check or metric, with rules for the evidence | Partial |
| Signed approval | The owner approves with password and two-factor code. Approval freezes the task and signs a deterministic TASK.md with Ed25519; key rotation re-signs open tasks. Each task keeps a hash-chained history | Built |
| Board screens | Filing a request works; the screens for approving, moving and closing come next | Partial |

### Server checks and monitoring

| Feature | What it does | Status |
|---|---|---|
| Minute collector | Every minute it samples:<br>• CPU (busy, user, system, I/O wait, steal) and load<br>• memory and CPU pressure, memory, swap and swap cache, swap traffic and out-of-memory kills<br>• disk space, inodes and I/O; network and connection counts<br>• the top five processes by CPU and by memory<br>• per-service usage, host facts and database statistics<br><br>It never reads process command lines or environments | Working |
| Health checks | Every minute, in parallel:<br>• liveness of the public site and API<br>• readiness of the live and standby app<br>• the TLS certificate: at least 14 days left, by a verified handshake every 15 minutes<br>• the nightly backup: succeeded within the last 26 hours<br>• failed scheduled units<br>• pending restarts or security updates<br>• the database write and the collector itself | Working |
| History | One row a minute. If the database is down, rows queue locally for up to 3 days and are sent later. Per-service detail is kept 30 days and rows 400 days | Working |
| Live sampler | One sample every second, keeping the last 15 minutes | Working |
| Server page | For the owner and super admins:<br>• "now" tiles and the last minute's checks<br>• charts from 1 hour to 1 year<br>• any past minute opened in detail (per service, top processes, checks)<br>• load by number of visitors (average and 95th percentile)<br>• hardware facts<br><br>The live panel updates every second while the tab is open and flags a stalled feed | Working |
| Server alert rules | • collector silent for 10 minutes<br>• free disk below 15 % (warning) or 8 % (critical)<br>• available memory below 10 %<br>• swap over 60 % and actively used<br>• CPU above 85 % for 15 minutes<br>• any health check failing three runs in a row<br>• an out-of-memory kill<br>• TLS certificate under 14 or 3 days<br><br>While a build runs, the CPU, memory and swap rules are paused | Working |
| Zero-downtime deploys | A new version must pass readiness and liveness checks, then a 90-second soak that switches back automatically on failure, while the old version drains | Working |

### Platform monitoring and alerting

| Feature | What it does | Status |
|---|---|---|
| Scheduled jobs | 18 jobs run from one schedule (every 30 minutes, hourly and nightly). Each run is traced and leaves a heartbeat (ok, error, deadline or skipped). A lease keeps a job to one run at a time, long jobs get a hard deadline, and failure text is sanitised | Working |
| Heartbeat board | Every job's state (up, late, down, failing or never run), with the late and down windows worked out from its interval | Working |
| Business alert rules | 24 rules in all, including:<br>• sudden stock drops and bursts of unknown SKUs<br>• silence from the platform in business hours while stock moved anyway<br>• payments confirmed by the bank but not settled; payments stuck; payment failure rate; checkout errors<br>• AI spend spikes; error spikes and regressions; payment-provider health<br>• content hygiene: empty homepage stats, live products without photos, links to missing items, printer–material mismatches | Working |
| Shop health check | Every 30 minutes it checks:<br>• delivery to and from the platform, sign-in probing, SKU drift, the stock-hold endpoint and paid-order delivery<br>• payment callbacks and signatures<br>• AI quota and failure rate<br>• errors<br><br>It also signs the head of the audit chain | Working |
| Alert routing | One alert per problem. A flapping problem re-opens quietly, and one that gets worse rings again. Reminders come every 6 hours until someone acknowledges it. Quiet hours run 23:00–08:00 except for critical alerts. An alert closes after two clean runs, and alerts are held back while the platform is unreachable | Working |
| Notification bell | Alerts reach every admin allowed to see them, refreshed every 45 seconds | Working |
| External channels | Telegram and a generic webhook (for example Slack or Discord) from warning level up, with a test button | Built |
| Acknowledge, snooze, resolve | Snooze for 1 hour to 1 week. Every action is audited | Working |
| Watched views | Any saved list can be watched. It is re-run as its admin every 30 minutes, and new rows ring one grouped notification | Working |
| Dead-man ping | After every alerts run the site pings an outside monitor, so a silent failure of the monitoring itself raises an alarm | Built |
| Database-down alarm | Works without the database. It messages the owner hourly during the day and twice at night | Built |
| Health endpoints | • a rate-limited database check that answers 503 with a reason<br>• a readiness check for the server<br>• a liveness check that never touches the database, so cached pages keep serving during a database outage | Working |
| Error tracking | Errors are grouped by fingerprint, with storm limits. Each group is new, ongoing, resolved, regressed or ignored, and regressions are tracked per release. Each group shows affected orders and money at risk; quiet groups resolve themselves after 7 days unless money is at risk | Working |
| Observatory | A waterfall of every trace across requests and background jobs. An events grid with a query language, facets, saved views, filtering by role and masking | Working |
| Entity timelines | The full history of any SKU, order or customer in one place | Working |
| AI ledger | Every AI call with model, tokens, cost, latency and outcome. Shows spend per purpose and model, cost per outcome and spend that produced nothing, with a quota "check again" button | Working |
| Audit chain | Every admin action is recorded in a tamper-evident hash chain. It can be verified on demand, with signed anchors kept outside the table and signed receipts for redactions | Working |
| Morning digest | At 08:00 Tbilisi time the platform builds a fact sheet: orders, platform changes, catalogue, auto-fill, AI, errors, jobs, alerts, searches, admin activity and the server. AI writes 6–10 plain Georgian sentences from it, and every number must come from a fact the sentence cites. A reply that fails is retried once; if it fails again, a template writes the digest | Working |
| Search demand | Searches and filter combinations that find nothing, ranked with a suggested action: restock, publish, promote, add a synonym, fix a brand link or source the product. Bots, prefetches and staff are excluded, and a purchasing sheet exports as CSV | Working |
| Delivery and security logs | Every e-mail and SMS attempt and every customer security event, with personal details masked | Working |

### Security and privacy

| Feature | What it does | Status |
|---|---|---|
| Content-Security-Policy | An enforced CSP with no inline handlers; forms may post only to the payment providers. Plus nosniff, frame protection, and referrer and permissions policies | Working |
| CSRF protection | Same-origin checks on admin writes and the cart | Working |
| Safe outbound requests | HTTPS only and public addresses only, with every redirect re-checked | Working |
| Trusted client IP | A forwarded header is never trusted on its own, and the app refuses to start without a trusted source | Working |
| Rate limiting | In-memory windows plus limits stored in the database | Working |
| Signed cookies | Signed cookies for the cart, guest orders and admin entry, and never a shared placeholder session id | Working |
| Redaction before storage | Secrets, tokens, card numbers, phone numbers and e-mails are masked before they reach logs, traces or AI prompts. A reveal needs a stated reason and is audited | Working |
| Non-production isolation | Staging and previews can't write to the inventory platform, send alerts or e-mail, or run the digest | Working |
| No codes in logs | One-time codes and sign-in links never appear in production logs | Working |
| Erasure | A deadline queue (10 working days) that keeps the accounting record. Guest orders are matched exactly and included only by the admin's choice, print files are deleted, and abandoned sign-ups are purged after 30 days | Working |

### Performance and caching

| Feature | What it does | Status |
|---|---|---|
| Tag-based cache purging | Every write purges the cache tags of what it changed, and cached pages carry those tags | Working |
| Static and incremental pages | Product pages are built on first request and then kept, blog posts are cached hourly, and the storefront is the same for everyone | Working |
| Lean bundles | Per-route CSS and shared chunks; homepage JavaScript cut from 1.04 MB to 596 KB | Working |
| Images and media | AVIF first, with trimmed sizes and srcsets. A media proxy streams video with byte ranges | Working |
| Fast navigation | A 30-second client page cache, prefetch only when the visitor shows intent, drawers and trackers loaded after the page, a progress bar and a pending state on filters | Working |

### Engineering and quality

| Feature | What it does | Status |
|---|---|---|
| Unit tests | About 10,000 Vitest tests | Working |
| Integration tests | About 790 tests on real PostgreSQL, run on versions 17 and 18 before every release | Working |
| End-to-end tests | 20 Playwright specs in Chromium and WebKit, including accessibility, performance, SEO and focus traps | Working (run on demand) |
| Census tests | 17 tests that scan the whole codebase so a rule holds everywhere: the write freeze, the single Claude gateway, owner protection, the outside-services registry and more | Working |
| Reviews | Independent code reviews and mutation testing of the critical checks | Working |
| Security scans | Secret scanning, a dependency audit and Semgrep | Working |
| Release process | Git Flow with release branches, tags and release notes. Every release ships a deterministic CycloneDX software bill of materials | Working |
| Database | 77 migrations, applied before the deploy that needs them | Working |

### Tech stack

- **Web:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, next-intl, TipTap, three.js (react-three-fiber), WebCodecs (mediabunny)
- **Data:** PostgreSQL with Drizzle ORM; S3-compatible object storage
- **3D and slicing:**
  - Python / FastAPI mesh service (trimesh, pymeshfix);
  - PrusaSlicer on a serverless worker, with a Node.js / Fastify fallback;
  - Python AI inference for self-hosting (Hunyuan3D-2, TRELLIS, SAM 2).
- **AI:**
  - Hunyuan3D and SAM 2 through fal.ai (RunPod optional);
  - Google Gemini (moderation, style views, texts, SEO drafts, catalogue judging);
  - Anthropic Claude (admin assistant).
- **Quality:** Vitest, Playwright, integration suites on real PostgreSQL, census tests, Semgrep, gitleaks, CycloneDX SBOM
- **Tooling:** pnpm monorepo, Git Flow
