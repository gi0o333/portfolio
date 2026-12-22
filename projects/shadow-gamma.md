[← All projects](../README.md)

## Shadow Gamma — Multi-tenant payment orchestration for Georgian online shops

Shadow Gamma lets an online shop take payments from several Georgian banks and payment providers through one integration. Bank of Georgia, TBC Bank and UniPay each have their own API, signature scheme, status codes and refund rules. Shadow Gamma puts one REST API, one signed-webhook format, one dashboard and one set of money-safety rules in front of all of them, for card payments and consumer instalments. It is only a technical orchestrator. Each merchant connects its own bank merchant account, money goes straight from the bank to the merchant, and the platform never holds funds or sees card data. Many organisations, each with several shops, share one installation with strict data isolation. It was built for the author's own shops first, with self-service sign-up so other merchants can join later.

**Stage:** live in production and connected to the author's own shop, where a real card payment and its full refund went end to end through Bank of Georgia (Aug 2026). In December 2026 the platform moved to self-hosting on the author's own server, and it has carried no live payments since. It is not yet sold to other merchants. Before that can happen, it needs four things:

- legal confirmation of the orchestrator model;
- the banks' agreement to third-party processing with merchant credentials;
- an independent security audit;
- live verification of TBC, UniPay and instalments.

**Status legend:** Working (live and in use) · Built (complete, waits on an outside step) · Partial · Planned

### How a payment flows

| Feature | What it does | Status |
|---|---|---|
| Payment request | The shop calls `POST /v1/payments` with:<br>• its API key;<br>• the amount in integer tetri;<br>• its order reference;<br>• a payment method;<br>• an `Idempotency-Key`.<br>The platform checks the key's environment and the organisation's verification, then loads that organisation's own credential for the chosen bank. It decrypts the credential in memory, creates the order at the bank, and returns the bank's hosted payment page. | Working |
| Customer pays at the bank | Payments are redirect-only: the customer types card details on the bank's own page, so card data never reaches the platform or the shop. Payment-page links are accepted only from the bank's own domains. | Working |
| Bank confirmation | Each callback goes through four steps:<br>1. It is authenticated with that bank's scheme.<br>2. It is checked against the bank's own status record wherever the bank offers one, which is always the case for unsigned callbacks.<br>3. It is stored first under a unique key, so a repeat changes nothing.<br>4. Its amount is compared with the stored order.<br>The status then changes only from an allowed earlier state. | Working |
| Shop notification | A signed webhook (`payment.paid`, `payment.failed`, …) goes out through an outbox. The first attempt is made immediately after the response. | Working |
| Customer return | The customer lands on the shop's own success or failure page; URL templates are set per shop and support language prefixes. The shop confirms the result through the webhook, through `GET /v1/payments/{id}`, or by order reference. It never trusts the redirect. The GET re-checks with the bank, at most once every 30 s. | Working |
| Status model | `CREATED → PENDING → PAID / FAILED / EXPIRED / NEEDS_REVIEW → REFUNDED / PARTIALLY_REFUNDED`.<br>• A confirmed payment is never overwritten by a late failure.<br>• A bank confirmation that arrives after a payment was marked failed or expired wins, and is flagged with the state it recovered from.<br>• A database trigger keeps a version number on each payment. Events carry it, so shops can drop out-of-order updates. | Working |
| No funds held | There are no balances, splits or payouts: settlement stays between the bank and the merchant. | Working |

### Bank and provider adapters

Every adapter implements one interface: create a payment, check its status, refund, verify credentials, and say whether the provider can be polled.

| Feature | What it does | Status |
|---|---|---|
| Bank of Georgia | • Authenticates with OAuth2 client credentials and caches the token.<br>• Creates card, instalment-loan and buy-now-pay-later orders.<br>• Verifies callbacks by RSA signature (PSS or PKCS#1 v1.5). Two key slots allow rotation, and verification fails closed.<br>• Confirms each outcome from the bank's receipt.<br>• Sends refunds as JSON with an idempotency key.<br>• Picks sandbox or production hosts from the credential's environment.<br>It was verified with real money before the server move (see the next table). The live merchant connection has been off since that move in Dec 2026. | Built |
| TBC Bank — card (tpay) | • Gets an OAuth access token.<br>• Creates a payment and returns the bank's approval link.<br>• Checks payment status.<br>• Pulls every outcome from the bank, because TBC's callbacks are unsigned and carry only an ID.<br>• Follows no redirects.<br>It was written to TBC's public docs and tested against recorded responses. It has never run against TBC's systems: sandbox access hasn't been issued yet. | Built |
| TBC Bank — Online Instalments | A separate adapter for TBC's consumer-loan flow:<br>• TBC's 14 raw statuses are normalised into 9 states;<br>• the merchant confirms or cancels;<br>• applications are polled every 2 minutes, and each result is saved before the bank is acknowledged.<br>It is tested against recorded responses and its full status-transition table only. | Built |
| UniPay | • Authenticates with a bearer token.<br>• Creates orders.<br>• Checks callbacks by salted hash plus an order-ID cross-check, failing closed.<br>• Maps statuses and failure reasons from UniPay's published lists.<br>UniPay has no status endpoint. A payment whose callback never arrives therefore goes to human review; the platform does not guess.<br>• **Research:** UniPay's official API collection, its official WooCommerce plugin and live probes of the public API.<br>• **Testing:** the signed-callback flow was tested end to end on a local copy. It has never run with merchant credentials.<br>UniPay has no sandbox, so the first real test will be a small production payment, refunded immediately. | Built |
| Simulator | A mock bank with its own ledger and a hosted page with pay and decline buttons, so lost callbacks and reconciliation behave as they would with a real bank. It runs locally and in test environments only; production refuses it. | Working |
| Credential test | A button that checks a saved credential against the bank's auth endpoint, bypassing token caches. It tells wrong credentials apart from an unreachable bank. Available for Bank of Georgia and UniPay; not yet for TBC. | Working |

### Payment methods and how far each was verified

| Feature | What it does | Status |
|---|---|---|
| Card — Bank of Georgia | Tested with real money on the bank's production system in Aug 2026, before the server move, and both systems' records agreed:<br>• a 1 GEL payment and its full refund;<br>• a real decline (insufficient funds);<br>• a retry after a 3-D Secure timeout. | Built |
| Instalment loan — Bank of Georgia | The bank's consumer-loan checkout, with the campaign code and loan term passed through. The API refuses a loan request that lacks them, instead of letting the bank fall back to a card page. Tested against recorded responses only; waits for the bank to enable instalments for the merchant. | Built |
| Buy now, pay later — Bank of Georgia | Uses the same path as the loan, with the bank's BNPL product. Tested against recorded responses only. | Built |
| Card — TBC Bank | Tested against recorded responses only. | Built |
| Online Instalments — TBC Bank | Tested against recorded responses only. | Built |
| Card — UniPay | Tested against recorded responses and locally signed callbacks only. | Built |
| Simulator card and loan | Run every flow end to end without a bank. They are used by the scenario harness and the joint shop tests, in local and test environments only. | Working |

**Real money:** only Bank of Georgia card payments have handled real money, in small test transactions on the author's own shop. Every other method has been tested only against recorded bank responses, mocks and simulated callbacks. No bank sandbox has been used yet.

### Refunds

| Feature | What it does | Status |
|---|---|---|
| Full and partial refunds | Through `POST /v1/payments/{id}/refund` (an empty body means a full refund) or the dashboard (role check plus re-authentication).<br>• The refundable remainder is reserved atomically, so concurrent requests can't refund more than was paid.<br>• The refund ID goes to the bank as its idempotency key.<br>A full refund has been done with real money. Partial refunds are tested against recorded responses. | Working |
| Unclear bank answers | If the bank times out or returns a 5xx, the API answers `202 pending_confirmation`. The amount stays reserved until a reconciler reads the bank's receipt and settles the refund as completed or failed. | Working |
| Refund lifecycle | • `refund.completed`: the bank accepted the refund.<br>• `refund.settled`: the receipt shows it was executed.<br>• `refund.external`: a refund made outside the platform, for example in the bank's portal.<br>• `refund.failed`: the refund did not happen.<br>A submission stuck for 10 minutes is re-checked. | Working |
| Bank of Georgia loans and BNPL | The bank requires these to be refunded in its portal. The platform picks them up from the receipt as external refunds. | Built |
| TBC card refunds | Implemented to TBC's public docs, but switched off (the API answers "not available") until they are checked in TBC's sandbox. | Built |
| UniPay refunds | The refund call is implemented. The rest will be finished before the first UniPay merchant. | Partial |

### Multi-tenancy and data isolation

| Feature | What it does | Status |
|---|---|---|
| Organisations, shops and members | An organisation owns its shops, bank credentials, API keys and webhook endpoints. Users belong to organisations with a role and can switch between them. The platform admin sees every organisation, plus a group view. | Working |
| Two-layer isolation | 1. Every tenant query runs in a transaction tagged with its organisation.<br>2. PostgreSQL row-level security covers all ten tenant tables, under a runtime database role that cannot bypass it.<br>A forgotten filter returns nothing instead of another tenant's rows, and the database rejects cross-tenant writes. This is confirmed on the production database and in the test suite: one organisation's API key gets a 404 for another organisation's payment. | Working |
| Sandbox and production | API keys (`sg_test_` / `sg_live_`), credentials, webhook endpoints and events all carry an environment. Sandbox events never reach a production endpoint. | Working |
| Self-service sign-up with verification | A business registers itself; the owner account and the organisation are created in one transaction.<br>• New organisations get full sandbox access.<br>• Live keys and production credentials unlock only after a platform admin verifies the organisation, KYC-style.<br>• Revoking verification stops live payments at once. | Working |

### Merchant credentials

| Feature | What it does | Status |
|---|---|---|
| Linking a bank account | Per-bank forms are built from a provider catalogue that lists each field and where to find it in the bank's portal; merchants never type raw JSON.<br>• Secrets go in password fields.<br>• Saving the same bank and environment again replaces the old credential.<br>• A credential can be disabled without being deleted, and can carry a label.<br>• Each credential has its own list of enabled methods, which decides what `/v1/methods` offers. | Working |
| Envelope encryption | AES-256-GCM:<br>• A master key wraps one data key per organisation.<br>• Every field is encrypted separately and bound, as associated data, to the organisation, provider, environment and field name, so a ciphertext can't be moved to another slot.<br>• The master key is versioned, with a re-wrap procedure.<br>• Deleting an organisation's data key makes all its secrets unreadable (crypto-shredding). | Working |
| Never shown again | Saved values are never displayed. Viewing or editing one requires re-authentication and is recorded as a security event. | Working |
| Test payment from the dashboard | A real minimum payment through exactly the same code path as the API: 0.50–10 GEL for cards, up to 1,000 GEL for Bank of Georgia instalments. It is rate-limited per organisation and warns that production charges real money. | Working |

### API and SDK

| Feature | What it does | Status |
|---|---|---|
| Payments API | • Create a payment.<br>• Get one, with the throttled bank re-check.<br>• Find a payment by order reference.<br>• Refund.<br>• List the methods open to the key's shop and environment, each with its provider and whether it needs loan details. | Working |
| Instalments API | Create, read, confirm or cancel TBC instalment applications. | Built |
| API keys | Test or live keys, bound to an environment, with read and write scopes. They are stored only as SHA-256 hashes and shown once.<br>• Live keys need the organisation owner.<br>• Revoking one needs the owner, re-authentication and a confirmation.<br>• "Roll key" keeps the old key valid for 24 hours. | Working |
| Errors | One error envelope: code, message, `retryable`, `reason`, and `Retry-After` on 429 and 5xx answers. Value lists are documented as open, with rules for clients, so a new status can't break a shop. | Working |
| Versioned contract | v1.0 → v1.1 → v1.2 → v1.2.1. Changes are additive only, and each one was confirmed with the integrating shop. | Working |
| TypeScript SDK | A zero-dependency client covering payments, refunds, instalments, lookup by order reference, webhook verification and replay detection, with typed events. Drift tests compare the SDK's types with the server's real payloads. | Working |
| Documentation | An OpenAPI spec and an integration guide in Georgian, covering the event catalogue, retry rules, error codes and a security checklist for shops. | Working |
| Ready-made integration code | Each shop's dashboard page shows copy-ready code filled in with that shop's settings:<br>• environment variables;<br>• the checkout call;<br>• the webhook route;<br>• a success page that doesn't trust the redirect.<br>Custom-built shops are supported now. Shopify, WooCommerce and other platforms are listed for later. | Working |

### Signed webhooks

| Feature | What it does | Status |
|---|---|---|
| Event catalogue | • Payment: `payment.paid`, `payment.failed`, `payment.expired`, `payment.needs_review`.<br>• Refund: `refund.completed`, `refund.failed`, `refund.settled`, `refund.external`.<br>• Instalment: `installment.action_required`, `installment.disbursed`, `installment.declined`, `installment.expired`, `installment.cancelled`.<br>• Test: `ping`.<br>Payment and refund events have been delivered to a live shop. Instalment events wait for a live instalment provider. | Working |
| Signature | HMAC-SHA256 over a timestamp and the body, with a 5-minute tolerance and a constant-time check. Two secrets stay valid during rotation. Rotating, promoting and cancelling a secret is done in the dashboard, behind re-authentication. | Working |
| Reliable delivery | A transactional outbox:<br>• Workers claim rows with `FOR UPDATE SKIP LOCKED` and a 90-second lease.<br>• Retries come after 1 min, 5 min, 30 min and 2 h, then every 12 h four times.<br>• After that, the delivery is marked dead and an alert is raised.<br>• Each attempt has a 10-second timeout, and redirects are never followed. | Working |
| SSRF protection | Endpoints must use HTTPS. Private and link-local addresses are blocked when the URL is saved, and again at delivery. | Working |
| Log, replay and test | Every attempt is logged. Deliveries can be replayed one at a time or all at once. A "test webhook" button sends a signed `ping` through the same transport as real deliveries. | Working |

### Idempotency and consistency

| Feature | What it does | Status |
|---|---|---|
| Idempotency keys | Used on payment, refund and instalment requests, and scoped to the organisation, shop, environment, endpoint and key.<br>• The first answer is stored and replayed, marked with `Idempotency-Replayed`.<br>• The same key with a different body gets a 422.<br>• A concurrent duplicate gets a 409.<br>• Abandoned keys are freed after 5 minutes. | Working |
| Callback de-duplication | Every bank callback or poll result is first inserted under a unique key, then processed. A repeat changes nothing. | Working |
| Guarded state changes | A status changes only through a conditional update from an expected state. Amounts are integers in tetri throughout. | Working |

### Reconciliation

| Feature | What it does | Status |
|---|---|---|
| Early reconcile | Pending payments are re-checked with the bank 2, 5, 15 and 30 minutes after creation, then with backoff, in time-boxed runs. A lost callback is recovered within minutes, not at expiry. | Working |
| Reconcile-first expiry | A sweeper asks the bank before expiring a payment. It never expires a payment the bank still shows as in progress. | Working |
| Human review | Some cases can't be decided safely:<br>• an amount mismatch;<br>• a hold or reversal at the bank;<br>• a missing credential;<br>• a provider with no status API, once its window has passed.<br>The payment then goes to `NEEDS_REVIEW`, the shop gets `payment.needs_review`, and the dashboard raises an alert. An operator marks the payment paid or failed, or re-checks it. | Working |
| Refund reconciliation | Unclear refunds are settled from the bank's receipt, and refunds made outside the platform are detected there. | Working |

### Dashboard (merchant and platform admin)

| Feature | What it does | Status |
|---|---|---|
| Overview and analytics | Stat cards and charts for each organisation. The platform admin also gets a comparison across organisations. | Working |
| Payments | Filters, a detail page, lookup by order reference, and a refund action that adapts to the payment's state. | Working |
| Shops | Platform choice, domain, success and failure URL templates, language and payment-page lifetime, all editable in place, plus the integration page. | Working |
| Bank accounts, API keys, webhooks | Managing credentials, keys and endpoints as described above, including connection tests, test payments, delivery logs and secret rotation. | Working |
| Instalments | A queue of applications waiting for the merchant to confirm or cancel. | Built |
| Team | Add members with roles. The last owner can't be removed. | Working |
| Alerts | Payments needing review, dead deliveries and held refunds, with a badge in the navigation and actions to resolve each one. | Working |
| Audit log | The chained audit trail, with an integrity badge. | Working |
| Organisations (platform admin) | A wizard creates an organisation, its first shop and its owner in one transaction. Verification can be switched on and off here. | Working |
| Language | The interface is in Georgian. | Working |

### Roles, sign-in and 2FA

| Feature | What it does | Status |
|---|---|---|
| Roles | Platform super-admin > organisation owner > admin > viewer, checked centrally on every server action. Live keys and key revocation are reserved for owners. | Working |
| Sign-in | • Passwords are hashed with argon2id, using OWASP's parameters.<br>• Five failed attempts lock the account for 30 minutes; the lockout is stored in the database.<br>• Response timing is the same for unknown accounts.<br>• Sign-in and sign-up are rate-limited.<br>• Passwords can be changed from the dashboard. | Working |
| Two-factor authentication | TOTP, with QR enrolment and 10 one-time recovery codes stored as peppered HMACs. Sign-in takes two steps: password, then code. 2FA is required for platform super-admins and available to every user. | Built |
| Sessions and re-authentication | JWT sessions are checked against a server-side session version, so a password change or a revocation ends them within 30 seconds. Sensitive actions need a fresh re-authentication: revealing or saving credentials, refunds, revoking live keys, rotating webhook secrets. | Working |

### Audit trail

| Feature | What it does | Status |
|---|---|---|
| Tamper-evident audit log | Every sensitive action is appended to a hash chain; each entry stores the previous entry's hash and its own. Appends are serialised, and a chain check detects any edit or deletion. | Working |
| Security events | A separate chained log of high-severity events, such as a payment confirmed after expiry, an amount mismatch, or a credential being revealed. | Working |
| Redaction | Logs and stored bank callbacks are redacted:<br>• fields named like secrets;<br>• card numbers (Luhn-checked);<br>• IBANs;<br>• card details that banks send back (masked number, expiry, authorisation code), which the platform doesn't need. | Working |

### Monitoring and operations

Overall this area is **Partial**: health checks and in-app alerts work, but outside alerting and uptime checks are not connected yet.

| Feature | What it does | Status |
|---|---|---|
| Health check | Reports whether the database is reachable, and the state of key configuration flags. | Working |
| In-app alerts | The dashboard's alerts page, described above. | Working |
| Outbound alerts | Sends the same alerts to Slack, Discord or a generic webhook. No channel is connected yet. | Built |
| Scheduled jobs | • The webhook outbox runs every minute.<br>• Instalment polling runs every 2 minutes.<br>• The sweeper and reconcilers run every 5 minutes.<br>Job leases prevent double runs. | Working |
| Runbooks | Written procedures for:<br>• rotating the master key, webhook secrets and the bank's callback keys;<br>• offboarding an organisation;<br>• incident scenarios;<br>• moving a shop's domain;<br>• enabling TBC refunds;<br>• release migrations. | Working |
| External uptime monitoring | An outside check that raises an alert when the platform stops answering. | Planned |

### Integrations with the author's own shops

| Feature | What it does | Status |
|---|---|---|
| 3D Lab | On the shop's side, the integration consists of:<br>• its own Shadow Gamma payment module;<br>• a signed-webhook route with de-duplication and amount checks;<br>• a 15-minute reconcile job that uses the platform's API;<br>• a self-check script.<br>It ran live from Aug to Dec 2026, and a real payment and its full refund went through it. It came out of a three-phase joint review with the shop, which ended in a shared test matrix of 15 scenarios run between the two systems, all passing (Oct 2026). The shop's payments don't go through Shadow Gamma at the moment. | Built |
| Euromaster | The integration is prepared on the shop's side, behind a switch that is off. | Built |
| EuroIndustry | Will connect with its own bank contract. | Planned |
| Demo shop | A standalone shop built on the SDK, used to show and test the full flow. | Working |

### Security

| Feature | What it does | Status |
|---|---|---|
| No card data | Payments are redirect-only, designed to keep merchants within PCI DSS SAQ-A scope. This is a self-assessed design target; there has been no external assessment. | Working |
| Callback authenticity | RSA signatures for Bank of Georgia, salted hashes for UniPay, and confirmation from the bank for TBC's unsigned callbacks; all three fail closed. Proven in production for Bank of Georgia. | Working |
| Web hardening | • A nonce-based Content Security Policy with `strict-dynamic` on the dashboard.<br>• HSTS, frame denial, `nosniff` and Permissions-Policy.<br>• CSRF protection that checks the Origin header.<br>• Global and per-route rate limits.<br>• Zod validation at every boundary.<br>• Configuration validated at start-up. | Working |
| Production guards | The simulator can't run in production, seed and demo scripts refuse production databases, and tests refuse any database that isn't local. | Working |
| Security reviews | Internal adversarial code reviews, each finding verified independently. They included a check of the bank integrations against the banks' own docs and a joint review with the shop. Findings were fixed and re-tested. Controls are mapped to OWASP ASVS Level 2 (self-assessed). | Working |
| Independent audit | An external security audit and penetration test before outside merchants join. | Planned |

### Tests and engineering

| Feature | What it does | Status |
|---|---|---|
| Automated tests | 64 Vitest test files. 38 of them run against a real PostgreSQL and cover row-level isolation, audit-chain tampering, concurrency, the sweeper and reconciler rules, and sign-up atomicity. Bank adapters run against recorded responses through a mocked HTTP layer, which also proves that no unexpected request goes out. | Working |
| Scenario harness | Scripted end-to-end runs against the simulator, with an HTML report. They cover:<br>• races between the callback and the redirect;<br>• a closed browser;<br>• a lost callback recovered by reconciliation;<br>• security cases;<br>• retries and replays;<br>• idempotency;<br>• refunds;<br>• instalments;<br>• tenant isolation. | Working |
| Joint system tests | The shared test matrix with 3D Lab, run system to system on isolated local copies and never against production. | Working |
| Practices | TypeScript strict mode, ESLint, additive-only database migrations, separate database roles for migrations and runtime, a living build plan, a progress journal, and a change journal for the server. | Working |

### Tech stack

| Feature | What it does | Status |
|---|---|---|
| Application | Next.js 16 (App Router, Server Actions, middleware), React 19, TypeScript, Tailwind CSS 4, Recharts | Working |
| Data | PostgreSQL 17 with row-level security; Prisma 6 for the schema and migrations | Working |
| Auth and crypto | Auth.js (NextAuth v5) with credentials and JWT sessions, argon2id and TOTP; Node's built-in crypto for AES-256-GCM, HMAC-SHA256 and RSA | Working |
| Validation and testing | Zod; Vitest with undici's mock agent | Working |
| Hosting | Self-hosted on the author's own server since Dec 2026: a rootless container under systemd, a reverse proxy with automatic HTTPS, and systemd timers for the jobs. From Aug to Dec 2026 it ran on Vercel with Neon Postgres. | Working |
