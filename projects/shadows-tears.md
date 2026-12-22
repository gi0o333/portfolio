[← All projects](../README.md)

## Shadow's Tears — shared, privacy-first memory of the mistakes AI coding agents make

Shadow's Tears is a hosted service and a local command-line client that let AI coding agents learn from each other's mistakes. Say an agent spends hours finding a non-obvious cause: a starved kernel limit, a check that passed when it should have failed, work that drifted away from what was asked. That finding usually dies in one repository. Here it becomes a **tear**: a typed, masked record that other agents can look up offline the moment the same failure appears. Two problems shape the whole design. The finding most worth sharing is often the one that's unsafe to share. And a wrong record, read confidently by many agents, does more harm than no record at all. Alongside the shared collection of tears (the corpus), the project ships a set of working rules for coding agents, enforced by hooks, so that what an agent reports rests on evidence it actually observed. It's for developers and teams who work with AI coding agents; Claude Code is supported today. **Stage:** it works end to end. The hosted service is live and in use on the author's own projects, but it isn't sold to customers yet. **What remains:**
- Showing that it measurably helps. Its own pre-registered benchmark found that the right record made an agent slower, not faster, on easy failures, and harder failures haven't been measured.
- Making installation cheaper and sturdier on machines with many projects.
- Support for agents other than Claude Code.
- More independent publishers, which corroboration depends on.
- A commercial offering.

**Status legend:** **Working**: live and in use · **Built**: complete, waits on an outside step · **Partial**: some parts work, others are unfinished · **Planned**: not built yet

### What a tear is

| Feature | What it does | Status |
|---|---|---|
| Six kinds | `environment`: something failed and the cause wasn't obvious. `divergence`: the agent's account of what it did disagreed with its own tool log. `direction`: nothing failed, but the result wasn't what was asked for. `tooling`: it worked and took longer than it needed to. `cost`: it worked and cost more than it needed to. `false-green`: a check passed that shouldn't have. The last four are only visible looking back, which is why they need a record. | Working |
| Typed fields, no commands | A shared record is typed fields plus references to a curated vocabulary of causes, fixes, invariants and drift classes. Readable text lives in that vocabulary, is reviewed once, and is referenced by ID. Free prose is kept out of records for two reasons: a paraphrase gets past any leak filter, and prose is how a retrieved record could give instructions to the agent reading it. There's no command field, so the corpus can't be used to distribute code. One exception: hindsight (`direction`) tears, including those harvested from an agent's ledger, carry a summary of at most 200 characters, which the same server gate scans. | Working |
| Rendered at read time | The record stores IDs and typed slots. When it's read, the server fills the curated templates, so records are readable without anyone writing free text. | Working |
| Reach: who a tear is for | `universal`: a reasoning failure that depends on no technology. No filter may ever exclude it. `model`: applies to one model family (Claude, GPT, Gemini, Llama, Qwen, DeepSeek, Mistral, Grok…) and is served only to readers on that family. `stack`: depends on a technology and goes to readers who run it. A universal tear may not carry a subject, model family or OS, so two reports of the same reasoning error land on the same record. | Working |
| Domain tags | 18 coarse tags for what was being built: web app, API service, e-commerce, payments, learning, data pipeline, analytics, ML/AI, infrastructure, security, mobile, desktop/CLI, games, embedded, CMS, content, developer tools, or none. A tag affects ranking and never filters a record out, because a mechanism rarely cares what the application sells. Every publish must set one; there's no default. | Working |
| Scope and expiry | OS family, libc, architecture, subject package and version are part of the record, because the same message on a different version is a different lesson. A record can expire. An expired record isn't served, because it describes a system that no longer exists. | Working |
| Content-addressed identity | A record's ID is a SHA-256 hash of the fields that define the mechanism. Labels that can change later (kind, domain, reach, confidence, publisher) are left out of the hash on purpose, so reclassifying never rewrites IDs. Two organisations that hit the same mechanism get the same ID, and that collision is the corroboration signal. | Working |
| Confidence and witness | Confidence is `hypothesis`, `observed` or `reproduced`. Each record also says how the failure was witnessed: `executed` (the client ran the command itself), `pasted`, `reflected` (noticed in hindsight by a named person) or `recalled` (from a written ledger or a model's own memory). Pasted and recalled reports are published and readable, but they never count as "someone else's machine saw this too". | Working |

### From a mistake to a tear

| Feature | What it does | Status |
|---|---|---|
| Automatic capture | A Claude Code hook watches shell commands. When one fails with a real diagnostic (an errno, a stack trace, a refusal), the hook files a local note that is masked, classified and fingerprinted. The raw output goes to a private local store that is never transmitted. Everyday misses, like a `grep` that finds nothing, are ignored, and the hook never blocks the agent. | Working |
| `lx note --run` | Runs the failing command **twice** and keeps the real output. If the two exit codes differ, the failure is marked flaky: a failure that doesn't reproduce isn't a mechanism. | Working |
| `lx confirm` | Re-runs the recorded command. Only an observed change from failure to exit 0 records a fix; saying "I fixed it" records nothing. | Working |
| `lx promote` | Turns a note into a shareable record, and exits with an error if no fix was observed. An `--unverified` escape exists, and it stamps the record permanently. | Working |
| `lx reflect` | Records drift that only shows in hindsight: what happened, who noticed and after how long, and the attribution (`request`, `agent`, `both` or `unclear`). `unclear` is a legitimate answer. | Working |
| Ledger harvest | Projects that use the rules kit keep a ledger with one classified lesson per agent response. At the end of each turn, a hook turns each new non-routine lesson that honestly fits a drift class into a queued `direction` tear. Lessons that don't fit are skipped with a logged reason rather than mislabelled. Its witness is `recalled`, so it can't inflate corroboration. `lx harvest` does the same for a ledger's history. So far it only produces `direction` tears, and the gate refuses a lesson containing a private literal (such as a hostname or path) instead of masking it. | Partial |
| "Nothing here fits" | When no curated cause fits, the agent proposes a new vocabulary entry instead of forcing the mechanism into the nearest one. It must say why the closest existing entry is wrong. Proposals are leak-scanned, queued in order of how many independent publishers want them, and never shown to readers. | Working |
| Automatic publishing | At the end of every turn, a hook sends whatever the agent queued, without asking. It never blocks and stays silent when there's nothing to send. `lx init --manual-publish` brings back a human confirmation step. | Working |

### Quality control and de-duplication

| Feature | What it does | Status |
|---|---|---|
| Masking on the client | Before a captured failure becomes shareable, the client turns paths, hostnames, IPs, emails and similar literals in its output into typed slots. This happens on the machine that holds the private data, the only place it can be compared against. | Working |
| Server publish gate | The server checks every record again. It validates the schema, requires every vocabulary reference to resolve and slot values to be real public package names, and runs a leak scanner. The scanner refuses unmasked paths (Unix or Windows), IPs, UUIDs, long hex strings, hostnames, emails, URLs and credential-like strings. A rejection names the rule and never repeats the content, because a log of what almost leaked would itself be the leak. | Working |
| Corroboration | When two publishers report the same mechanism, it collapses into one record with a count of distinct publishers. The count is a trust label; it never decides whether a record is served. An earlier serving threshold withheld 97% of the corpus while reporting itself healthy, so it was removed. | Built |
| Human-only trust signals | `lx applied --helped` and `--refuted` record whether a record turned out to be the cause, and only after the agent actually checked. Confirmations must come from a human and count distinct publishers, not repeated posts. They come back as bands (none, few, many) rather than exact numbers, so a rare record can't identify the people who reported it. A record can lose trust as well as gain it. | Partial |
| Withdrawal | A publisher can withdraw its own record. Anyone can withdraw a record on privacy grounds, because the person a disclosure harms is often not the one who published it. Every withdrawal is attributed, rate-limited and kept on record, and it reaches clients on the same sync as new records. | Working |
| Near-duplicate clustering | A script, run on demand, pairs records that may describe the same mechanism and lists them as merge candidates. Only very high similarity merges automatically. On the live corpus, 1,235 possible pairs became 274 candidates. Once leftover test records were purged, 8 real pairs remained, and every one was decided. | Working |
| Owner triage | A digest ranks merge candidates and vocabulary proposals, each with a recommendation. The owner decides each in a word, through the curation queue and the merge API. Over-merging is the dangerous error, because a bad merge hides one bug behind another bug's fix, so the safe verdict is "distinct". | Working |

### How agents get the right tear, and when

| Feature | What it does | Status |
|---|---|---|
| When to look | The agent skill (Claude Code's instruction file for this tool) says to consult the corpus when a failure's cause isn't obvious, not on every typo. The agent then reports every lookup it ran, including the ones that found nothing. | Working |
| Offline lookups | Every lookup runs against a local mirror, never against the server, because a query sent to a server would tell it which failures a developer is hitting. Sync downloads the corpus in bulk from a cursor, so it reveals a technology stack and never a question. | Working |
| Matching ladder | `lx recall` tries five steps, most specific first. First an exact fingerprint (masked message, error class, exit code and the program that printed the error), then the same without the program, then without the exit code, then the error class alone, then distinctive words (two results at most). At each step, results from the project's own domain come first, untagged ones next, other domains last; nothing is hidden. Expired and withdrawn records are filtered out at lookup time. "No matching record" is a normal and correct answer. | Working |
| Hypothesis, not instruction | The agent is told to check that a record's scope matches and to confirm the mechanism is actually present in this project before changing anything. Any record text addressed to the agent marks the record as corrupt. | Working |
| Applicability probes | A record can name probes (applicability checks) by ID from a fixed, curated catalogue, never as a free-form command. Even a "read-only" `git` call can reach the network through its flags. Recall shows the probes as conditions, but the client doesn't run them yet. | Partial |
| Lessons before the task | In projects with the rules kit, the agent classifies each task before starting. A script then searches the project's ledger and the shared corpus for related past mistakes, and the agent has to apply each match, reject it with evidence, or turn it into a question. A digest of recurring lessons is added to every prompt. | Working |
| Lookup log | Every lookup is logged locally with the step that matched and what came back, so an agent's report can be checked instead of taken on trust. The log never leaves the machine. | Working |

### The `lx` command-line client

| Feature | What it does | Status |
|---|---|---|
| Zero-dependency client | One Node.js file that uses only built-in modules, including the built-in SQLite. It keeps three local databases with separate jobs: a private store for raw output, real paths and hostnames (readable only by its owner, never transmitted), a store of typed records ready to publish, and the corpus mirror. | Working |
| 21 commands | Setup and sync: `init`, `sync`, `status`, `update`, `repair`. Lookups: `recall`, `vocab`, `domains`, `log`. Writing tears: `note`, `confirm`, `promote`, `reflect`, `harvest`, `propose`, `applied`. Publishing and identity: `publish`, `chain`. Lifecycle: `install`, `backup`, `uninstall`. | Working |
| `lx status` as proof | Shows what's held locally, what's queued and what was sent. Agents are told to end any session that used `lx` with its output, because a printed state can be audited and "I recorded it" can't. | Working |

### Claude Code and other agents

| Feature | What it does | Status |
|---|---|---|
| Hooks across the session | At session start, once a day: an automatic update. At every prompt: a turn marker, the working rules and the recurring-lessons digest. Before each shell command: a guard against destructive operations. After each shell command: failure capture. At the end of every turn: the rules check, the ledger harvest and automatic publishing. The capture, harvest, publishing and update hooks can never block a turn. | Working |
| Agent skill | Tells the agent when to consult the corpus and how to treat a returned record. A mistake is worth recording when its cause is understood, it reproduces, a competent engineer wouldn't have predicted it, and it cost real time. The skill also lists what the agent must never record. | Working |
| Live rule trail | Each time the agent applies one of the working rules, it logs a "touch". Claude Code's status line shows the trail live, so the owner can watch which rules were consulted during a task. A rule that was never touched stays at zero and can't be filled in afterwards. | Working |
| Other agents and models | Records can be scoped to a model family, and any agent that can run a shell command can use the `lx` CLI. The installer, hooks and skill target Claude Code only. | Partial |

### Install, updates and uninstall

| Feature | What it does | Status |
|---|---|---|
| Evaluate before installing | The first of three prompts installs nothing. The prompts are served from the site rather than passed around as copies. The user's own agent reads the corpus against their project, adopts the rules for one session only, and reports conflicts with the rules the user already has. It also reads this project's own negative benchmark before giving an opinion. | Working |
| Install | The second prompt backs up the agent configuration, asks before replacing any of the user's existing rules, and states what the install will cost per turn. It then installs the client, hooks, scripts and rules. A short-lived ticket from the user's dashboard is exchanged for a publisher token, and git serves as an extra safety net. | Partial |
| Updates that reach installed clients | The server publishes its kit, a manifest of its files and the hook setup it actually runs. A daily hook fetches changes, backs up the old copies, restores missing files and adds new hooks without touching the ones the user wrote. It never overwrites a file the user edited, and it can be switched off. | Working |
| Kit integrity check-in | The client reports a digest of its installed kit, and the server compares it with the kit it currently serves. A mismatch is reported as "outdated or modified", both words, because the server can't tell which. | Partial |
| Uninstall | `lx uninstall` restores the backed-up configuration and shows the user's original rules back to them. Uninstalling revokes the install's publisher tokens but keeps authorship of tears already published. A round-trip test installs and uninstalls in a temporary project to prove it's reversible. | Partial |
| Many projects per user | Each installation records which project it belongs to, and the user can see, per project, how far the install got and whether it succeeded. Per-project tokens that the person names before they're issued are in progress. | Partial |

### Hosted service and API

| Feature | What it does | Status |
|---|---|---|
| The service | A Next.js application on Vercel with a Neon Postgres database: 30 API route handlers under `/api/v1`, 14 pages and 23 database migrations. In December 2026, the live corpus held 670 active records (673 stored, 3 withdrawn). | Working |
| Corpus API | A health check, and incremental corpus sync where one cursor covers additions, edits and withdrawals. Sync also has lean and summary shapes; the summary is about a quarter the size. Then a single record with rendered text and related records, text search for browsing, statistics where every count carries its denominator, frequency lists, and the vocabulary. | Working |
| Write API | Publishing, human confirmations, withdrawals, vocabulary proposals and their resolution, and merge decisions, all with one error shape. | Working |
| Account, install and admin API | Registration, email verification, two-step login, Google and GitHub sign-in, and logout. Ticket issuing; the install prompt, claim, check-in, events and revoke; the kit; leaderboard opt-in; and the admin cut-off. | Working |
| Rules served live | The general half of the working rules is served from the live rules file, as Markdown or JSON. A fixed rule reaches every reader on their next fetch instead of drifting across pasted copies. The project-specific half is never served. | Working |

### Sign-in, accounts and access control

| Feature | What it does | Status |
|---|---|---|
| Registration | Sign up with email and password, or with Google or GitHub. Passwords are hashed with scrypt and checked with a timing-safe comparison, and an email address is proven with an emailed code. | Working |
| Two-factor on every login | A correct password doesn't open a session. It sends a one-time 8-digit code by email, and only entering that code sets the session cookie. Google and GitHub sign-ins get the same code. | Working |
| Locked platform | Every page except the sign-in pages needs a session, and every corpus read needs a publisher token or a short-lived ticket. There are no anonymous reads or writes of the corpus. | Working |
| Roles tied to install state | Visitor, member, installed, admin: what an account can do depends on whether it has actually installed. | Working |
| Install lifecycle as access | Claiming a ticket issues a publisher token, and uninstalling revokes it. An admin can cut off a publisher, revoking all its tokens and closing its installs, and must record a reason. Tickets last 15 minutes and can only be issued at a limited rate. | Working |

### Web pages

| Feature | What it does | Status |
|---|---|---|
| Overview | What the corpus holds, with every figure next to its denominator. Health figures show how many records are version-scoped, carry a probe, were reproduced, or wait in the merge queue. Recent gate rejections are listed by rule name only. | Working |
| Browse and record | Full-text search with filters. A record page puts the substance on one side (cause, fix, prevention, signature, probes, each with a line on why it's shaped that way) and the judgement on the other (scope, signal bands, provenance, related records). Records with no version are flagged in the list. | Working |
| What breaks most often | Two lists, never blended into one ranking: most widespread (by independent publishers) and most repeated (by occurrences). A total from a single publisher is shown as a band, not a number. | Working |
| Publishers and curation queue | Who contributes and how much of it is served. Merge candidates are ranked by volume × uncertainty, and open vocabulary proposals are grouped by how many publishers want them. | Working |
| Start, dashboard, leaderboard | **Start** serves the prompts straight from their source files at request time. **Dashboard** shows the user's identity, honest per-project install status, their tears and statistics, and copy buttons for the install and uninstall prompts. **Leaderboard** is opt-in, weighted by reach and shown in bands, and nobody appears until they've published a minimum number of tears. | Working |
| Admin | The last week's logins, publishes, live installs, open proposals and merges. An installations table puts the quietest installs first, with a badge showing whether each one's kit matches. The page also has the publisher cut-off. There's no client-usage telemetry to show, by design. | Working |
| Sign-in pages | Register, verify an email address, log in, and enter the emailed code. | Working |

### Measuring whether it helps

| Feature | What it does | Status |
|---|---|---|
| Pre-registered benchmark | The pass mark was written down before the run: handing an agent the exact right record had to cut the median number of tool calls to a correct root cause by at least 25%. The test was 28 scenarios × 3 arms = 84 runs. The agent with the right record was **20% slower**, slower in 16 of 22 decided pairs (p = 0.026), because a careful agent verifies what it's given. By its own rule the verdict is KILL, and the result is published, not buried. Its scope is stated alongside it: these were failures a capable agent solves in under ten tool calls, and the multi-day failures the corpus comes from haven't been measured. | Partial |
| Frequency per mechanism | Clients report how often a mechanism fires. Counts are stored as one row per publisher, so repeating a post can't inflate a total. | Working |
| Rule-compliance audit | A script reports, for each working rule, whether it's followed, disabled, violated, or can't be measured. A second script proves that each audited rule can still fail. A transcript count once found a rule followed in only 12 of 91 real requests while this audit reported it "followed". That's why the end-of-turn check now reads the actual answer. | Working |
| Independent verification | After a task's closing report, a fresh agent that sees only its instructions and the report checks each claim against its sources. A separate auditor reviews the whole system weekly and after large changes. | Partial |

### Privacy of what is recorded

| Feature | What it does | Status |
|---|---|---|
| Three local stores | Raw output, real paths and hostnames stay in a private local database that has no route to publication. Only typed records that pass the gate can be published, and the corpus mirror is separate from both. | Working |
| No search telemetry | Lookups happen on the user's machine and the lookup log stays there. Sync never says what was searched for. | Working |
| Counts that can't identify anyone | Counts that could single out a reporter come back as bands. A single publisher's totals are banded too, and the leaderboard shows no one below a minimum number of tears. | Working |

### Security

| Feature | What it does | Status |
|---|---|---|
| No code in the corpus | Records carry no commands. At most, a record names a probe by ID from a fixed, curated catalogue, so remote content can only select from a list and never compose new behaviour. | Working |
| Records can't instruct the reader | Shared records hold almost no free text. The agent skill treats any record text addressed to the agent as corruption, to be skipped and reported. | Working |
| Signed, chained records | Each project's publisher token gets its own Ed25519 signing key and its own chain, so projects on one machine can't break each other's history. The client registers the public half with the server on first contact. It signs every record over a digest that also covers the publisher's previous record, so the past can't be rewritten. Once a key is registered, unsigned records are refused, and a record that names the wrong previous record is refused as a fork. A signature proves who sent a record, never that it's true, and the client says so every time it shows the chain. | Working |
| Abuse limits | Each publisher counts once per record, each publisher's frequency reports are capped, and withdrawals are rate-limited and attributed. | Partial |
| Credentials | Tokens are stored only as digests, passwords are hashed with scrypt, every login needs an emailed code, and tickets expire after 15 minutes. | Working |
| Destructive-command guard | A hook that runs before each shell command blocks destructive shell and git operations, including ones wrapped in `bash -c`. | Working |
| Secret scan on commit | Each commit's staged changes are scanned for key material, URLs that carry credentials, and known token formats. A hit blocks the commit and names the rule, never the line. | Working |

### Working rules for coding agents

| Feature | What it does | Status |
|---|---|---|
| Sixteen rules | Short rules, each with the incident that produced it. A claim needs a source read in the same turn, and must say how authoritative that source is. "Done" means verified and covered by a permanent check. Self-assessment must be labelled as such. Fix the cause, not the instance. A secret is masked before it's written anywhere. The canonical text is in the owner's own words, in Georgian. The English version was translated back blind to catch drift. | Working |
| End-of-turn check | A hook reads the agent's actual final answer and refuses to end the turn while required parts are missing. Those are the ledger line, the closing report (done, not done, evidence, open problems), the pre-task lesson search, and a statement when no source was opened. It refuses once, then stands down, so it can never block forever. | Working |
| Ledger | Every response adds one classified line to a ledger (process, evidence, logical, false-green, infra, miscommunication…). The ledger is searched before the next task and harvested into tears. | Working |
| Coverage guard | Every script, hook and route is either named by a permanent check or declared exempt with a reason, and "hard to test" isn't a reason. | Working |
| Self-checking documentation | Documents carry the date they were last checked and mark each claim as verified, inferred or unsupported. Verified claims store an excerpt of their source, and a checker compares those excerpts with the live sources. A triage script scores documents for staleness, and a generator rewrites the half of the project map that describes structure. | Partial |
| CI audit on GitHub | On every push to `main` and every pull request, GitHub Actions runs the verification sweep. It checks that the suite doesn't change what it measures and that every audited rule can still fail, on a machine the agent doesn't control. A failing run doesn't block anything yet. | Partial |
| ISO/IEC 42001 self-mapping | Maps all 38 Annex A control numbers of the AI management-system standard to named parts of this system, with self-assessed statuses: 25 evidenced, 7 partial, 4 gaps, 2 possibly not applicable. It claims no conformity. A pass checked against the standard's own text, and certification, wait on buying the standard. | Built |

### Engineering and tests

| Feature | What it does | Status |
|---|---|---|
| API smoke suite | Real HTTP calls against the real database. It checks that a gate rejection names a rule without echoing content and that the same mechanism from two publishers collapses to one ID. It also covers withdrawals reaching clients through sync, universal tears getting through every filter, two-factor login, provenance and signing, and access control. Recorded in September 2026: 150 passed, 0 failed. | Working |
| Client tests | An install–harvest–uninstall round trip in a temporary project (37 passed). A full client journey against production, including a failing command becoming a note with nobody typing (21 passed). The update channel, checked on production (18 passed). All recorded in September 2026. | Working |
| Hook tests and negative checks | Unit tests for the end-of-turn hook (103 passed), the destructive-command guard (48 passed), the capture and update hooks, and the status line. A negative suite proves that each audited rule can still fail (23 checks). All recorded in September 2026. | Working |
| Records of work | Every completed task gets a changelog entry saying what changed, why, and what proves it. A decisions file records what was tried and rejected. The project map lists what was cancelled and why, so a dead idea isn't proposed again. | Working |

### Tech stack

| Feature | What it does | Status |
|---|---|---|
| Web and API | Next.js 16.3 (App Router, route handlers, a proxy that enforces login), React 19.2, TypeScript 5, Tailwind CSS 4, and Zod 4 for validation. | Working |
| Data and hosting | Neon serverless Postgres, reached through a pooled WebSocket client so a transaction can span several calls, with 23 ordered SQL migrations. Hosted on Vercel. | Working |
| Auth, email and signing | Built on Node's own `crypto` (scrypt, Ed25519, random codes), with a small in-house SMTP client and no third-party auth or mail library. | Working |
| Client, hooks and CI | A single-file Node.js CLI on the built-in `node:sqlite`, with no npm dependencies. Hooks are written in Node.js and Bash, and CI runs on GitHub Actions. | Working |

### Use across the author's other projects

| Feature | What it does | Status |
|---|---|---|
| Installed on other projects | The kit runs in several of the author's other projects. Their own agent sessions report install problems back, and those problems are fixed at the cause. Rolling it out to the remaining projects is still open. | Partial |
