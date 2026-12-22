[← All projects](../README.md)

## Benevolent Symbiosis — local code-intelligence dashboard, security scanner and AI-agent workbench

Benevolent Symbiosis is a Python command-line tool and local web dashboard that scans any software project and explains it: its health, security, architecture, git history, dependencies, technical debt and plans, each claim backed by evidence from the code. It is for developers and small teams who need to understand and steer a codebase, especially one that AI coding agents help to write. The same project data is available to Claude Code and other coding agents through an MCP server, and the dashboard can host real Claude Code sessions. Findings come from 24 scanner plugins, built on syntax trees wherever it matters, and a scanner that fails is always reported as "not measured", never as "clean". The project grew toward a bigger idea: a multi-agent system that turns an idea into finished software. That part exists as a 90-agent pipeline (discovery, architecture, planning, coder↔reviewer loops, review and audit). It runs on a Claude Code subscription, resumes after failures and writes the generated project to disk, but it has not yet delivered a finished application end to end. Its furthest live run built 15 of 18 planned increments with their tests passing, but the app's interface did not yet pass a real-browser check.

**Stage:** version 0.6.0 (alpha). It works and is in use on the author's own projects, but it is not yet sold to customers. **What remains:**
- close the idea-to-working-app loop;
- verify the Windows installer and signed update channel on real machines, and publish releases;
- base the standards assessments on measured evidence instead of presence checks;
- turn the team/enterprise scaffold into a product.

**Status legend:** **Working** = live and in use · **Built** = complete, waits on an outside step · **Partial** = some of it exists · **Planned** = not built yet

### Installation and first run

| Feature | What it does | Status |
|---|---|---|
| Python package and CLI | Installs as a Python 3.11+ package (hatchling build, `pip install`) with four entry points: `symbiosis`, `symbiosis-mcp`, `symbiosis-hook` and `symbiosis-lsp`. It runs today from a source checkout. | Working |
| Zero-config first run | `symbiosis serve` in any project folder starts the dashboard (default port 9000). Project type, languages, frameworks and package managers are detected automatically, so no configuration file is needed. | Working |
| Optional configuration | `symbiosis init` writes a `symbiosis.yaml` (project name, health-check URLs, per-scanner options, port). Settings merge with `SYMBIOSIS_*` environment variables. | Working |
| Project data folder | Each project keeps its dashboard data (roadmap, action plan, notebook, scan snapshot, trends, agent runs) as JSON under `.symbiosis/`. The data is versioned with a built-in migration system, so older folders upgrade automatically. | Working |
| Several projects | Projects live in one registry, and each browser tab can work on a different one without their data mixing. | Working |
| One-click start | `symbiosis start` opens the dashboard in the browser; it is what the desktop shortcut runs. | Built |
| Docker | Multi-stage `python:3.12-slim` image that runs as a non-root user, with a health check and a Docker Compose file. The documented `docker run` publishes it on 127.0.0.1 only. | Built |
| Documentation site | An MkDocs Material site with installation, quick-start and configuration guides, guides to the AI features, CLI, pages and plugins, deployment notes and an API reference. | Built |
| Windows installer | Builds a Windows 10/11 installer (PyInstaller bundle plus Inno Setup). It installs missing prerequisites itself, ships install guides in English and Georgian, and fails the build if unexpected files end up in the bundle. It has not yet been run on a real Windows machine. | Built |

### How a scan works, end to end

| Step | What happens | Status |
|---|---|---|
| 1. Trigger | A scan starts from the CLI (`scan`, `security`), the Scan Center, a page's re-scan button, a file change (`watch`), a coding agent's MCP call (`start_scan`) or the git pre-commit hook. | Working |
| 2. Map the project once | A single pass builds the project map: source files (confirmed by parsing them), languages, units, directory roles, manifests and lockfiles, imports, and what the app needs from its environment. Vendored and third-party code is excluded, and every claim in the map records its evidence. | Working |
| 3. Plan | Each scanner is marked eligible, not applicable, unavailable (for example, a missing external tool) or skipped by policy. The plan and a results-schema version are saved with the results, so "found nothing" can always be told apart from "never ran". | Working |
| 4. Run in parallel | Scan budgets scale with project size. Scanners run in waves, each in its own process, inside a worker that streams progress to the dashboard over WebSocket. A scanner that needs another's output declares the dependency. A scan can be cancelled, and a journal records every scan so a restart cannot lose it. | Working |
| 5. Failure is not a measurement | A crashed, partial or skipped scanner is reported as such everywhere (dashboard, CLI gate, MCP, SARIF) and is never counted as "zero findings". | Working |
| 6. Post-process the findings | Duplicates collapse (one accusation, one finding). Pattern hits with no real data flow are demoted by AST and taint checks, and agreement between independent methods is marked. Each finding gets CWE, OWASP Top 10 and CVSS data, a code snippet and a stable fingerprint, and false positives learned from feedback are filtered out. | Working |
| 7. Store and react | The snapshot is cached for as long as the scan took to run, and a trend point is recorded. Action-plan items that a completed re-scan no longer finds are closed automatically, and the multi-repo store and SBOM are updated. | Working |
| 8. Show | Each dashboard page declares which scanners it depends on, so a page's re-scan runs only those. A half-finished scan is never shown as a confident grade. | Working |
| Read-only scans | A scan can be told to write nothing into the scanned project; its artifacts then go to the operator's own folder. | Built |

### Scanners — general and architecture

| Scanner | What it detects | Status |
|---|---|---|
| `file_tree` | Walks the project and counts files and lines by language and type; feeds the structure score. | Working |
| `git` | Commit history, code growth, contributors and hotspots (the files that change most). | Working |
| `dependencies` | Parses the dependency manifests of every detected ecosystem and detects the installed runtimes. | Working |
| `frameworks` | Identifies frameworks, libraries and developer tools from manifests, imports and config files. Deterministic, no AI. | Working |
| `health` | Probes the services you configured or listed in the App Profile: HTTP(S) endpoints with a request, databases and caches with a TCP connect. | Working |
| `architecture` | API routes, service layers, models, middleware, AI/ML components, frontend, infrastructure and test setup. Also the import graph, coupling and cohesion, anti-patterns and an architecture quality score. | Working |
| `architecture_intelligence` | Classifies the architecture (monolith, microservices, serverless, hybrid), evaluates it against 12-Factor, DDD and resilience patterns, and recommends migrations. | Working |
| `database` | Tables, columns and relations from ORM models (SQLAlchemy, Django, Prisma, TypeORM, Sequelize), raw SQL and migrations. Notes connection strings without exposing credentials. | Working |

### Scanners — code quality and process

| Scanner | What it detects | Status |
|---|---|---|
| `ast_quality` | Syntax-tree checks on Python code: bare or broad `except`, dynamic `eval`/`exec`, global-state mutation, complexity and similar structural issues. | Working |
| `code_optimization` | Structural performance problems such as N+1 queries, inefficient algorithms, wasted memory and async misuse. Found in the syntax tree, not by text matching. | Working |
| `tech_debt` | Complexity, duplication, dead code, long files and functions, deep nesting and stale dependencies. Each category is converted into estimated hours and cost. | Working |
| `branch_analysis` | Narrows the security and quality findings to the lines changed on the current branch versus main/master, for pull-request review. | Working |
| `sdlc_maturity` | Scores process maturity against 10 frameworks: PMBOK 7, ISO/IEC 29110, IEEE 29148, ISO/IEC 42010, ISO/IEC 12207, ISO/IEC 25010, ISO/IEC 29119, Scrum/Kanban, Git Flow and a full-SDLC checklist. The checks look for evidence that a practice exists, not proof that it is followed. | Partial |

### Scanners — security

| Scanner | What it detects | Status |
|---|---|---|
| `ast_security` | Python security analysis on the syntax tree. It sees only real code (not strings, comments or docstrings) and tracks scope and variables. | Working |
| `ast_js` | JavaScript/TypeScript security and quality on a parsed AST, such as XSS through `innerHTML`/`document.write` and code injection through `eval`/`new Function`. | Working |
| `tree_sitter` | One rule engine over tree-sitter syntax trees for Python, JavaScript, TypeScript, Go, Java, Ruby, Rust, C and C++. | Working |
| `taint_analysis` | Python data-flow tracking from untrusted input (HTTP requests, user input) through assignments, f-strings and calls to dangerous sinks: SQL, shell, files, `eval`. | Working |
| `taint_engine` | Multi-language taint propagation on tree-sitter. Its findings carry "structurally confirmed" evidence and are de-duplicated against the other engines. | Working |
| `secrets` | Hard-coded credentials and API keys, found by pattern. Values are redacted in every output. | Working |
| `sca` | Software Composition Analysis against the OSV vulnerability database. Each version is taken from the lockfile, else an exact pin, else the installed package; a version range is never guessed. It reads about 20 lockfile formats (npm, Yarn, pnpm, Bun, Deno, Pipenv, Poetry, uv, PDM, Cargo, Go, Bundler, Composer, Gradle, NuGet, SwiftPM, Pub, Mix and more). CVSS is computed from each advisory's vector, with the fixed version per package. A dependency that could not be checked is reported, not counted as safe. | Working |
| `dep_vuln` | Offline check against a built-in list of known-vulnerable version ranges, plus licence-compliance and maintenance-risk checks. | Working |
| `supply_chain` | Dependency count and transitive depth, typosquatting look-alikes of popular packages, and pinned versus floating versions, combined into a 0–100 supply-chain risk score. Offline. | Working |
| `semgrep` | Runs Semgrep with its rules plus the bundled ones and converts the results. It is skipped cleanly, and reported as unavailable, when Semgrep is not installed. | Working |
| `security_standards` | Assesses the project against OWASP ASVS 4.0, NIST CSF 2.0, ISO 27001:2022, CIS Controls v8, SOC 2 Type II and NIST SP 800-53, using evidence-of-presence checks. | Partial |
| Scanner plugins | External scanners register through the `symbiosis.scanners` Python entry point, accepted only from trusted installed packages. `symbiosis plugin list` shows built-in and external scanners. A policy guard skips any scanner whose declared engine is line-by-line regex matching; no current scanner declares one. | Built |
| Shared rule registry | Imports security rules from files or URLs, exports and shares them, and helps create and test new rules. It is a library so far; no command or page uses it yet. | Partial |

### Findings: evidence, verification and triage

| Feature | What it does | Status |
|---|---|---|
| Evidence levels | Every finding and check is labelled L1 (exists), L2 (has content), L3 (structurally confirmed by parsing or taint flow) or L4 (verified by an external tool or a runtime check). | Working |
| Cross-method agreement | A finding counts as corroborated only when an independent detection method makes the same claim (same CWE) about the same line. | Working |
| Standards mapping | CWE IDs, an OWASP Top 10 coverage matrix, CVSS base scores computed from vectors, and a class for each finding: vulnerability, security hotspot or code quality. | Working |
| Location-aware relevance | Where a finding sits (production code, tests, a deliberately vulnerable training lab) changes how it is presented, never whether it is reported. | Working |
| Stable fingerprints | Line-independent IDs, keyed per project, so a finding keeps its identity and triage history when code moves. | Working |
| True/false-positive feedback | One click per finding. Patterns that keep being marked false positive are learned and filtered from later scans. | Working |
| AI verification | A model judges a finding from a minimal code slice. Verdicts persist in one store shared by the scan and the on-demand button. | Built |
| Deep and runtime verification (L4) | `deep-verify` re-checks findings with Bandit, pip-audit and Semgrep where installed. Runtime checks (environment, services, performance, running the tests) run only after the user confirms. | Built |
| Findings become work | Send one or many findings to the action plan, each with a ready prompt for a coding agent; comment on and annotate findings. | Working |

### Health score, ratings and assessments

| Feature | What it does | Status |
|---|---|---|
| Health score (0–100) | Five categories, each showing its inputs and formula: **Security 30** (30 − 10×critical − 5×high − 2×medium − 1×low; from secrets, AST-security, dependency and supply-chain results), **Code quality 25** (a log-scaled, severity-weighted penalty of at most 20), **Structure 20**, **Git health 15**, **Dependencies 10**. | Working |
| Honest scoring | A category whose scanners failed is removed from the denominator and the score is flagged "degraded". A letter grade (A ≥ 90, B ≥ 80, C ≥ 70, D ≥ 60, else F) is given only when at least half of the 100 points were measured and the scan has finished; otherwise the grade is "?". | Working |
| Product readiness | A 7-pillar assessment (features, quality, security, documentation, infrastructure, legal, packaging); every check carries an evidence level and its proof. | Built |
| Repo rating and badges | A calibrated letter grade with stars, plus shields-style SVG badges served at `/api/badge/<type>.svg`. | Built |
| Predictions | Pure-Python linear regression over trend snapshots forecasts health and technical debt. | Built |
| Standards and SDLC maturity | See `security_standards` and `sdlc_maturity` above. | Partial |

### Dashboard — understanding the project

The dashboard is a FastAPI and Jinja2 app with vanilla JavaScript. It has a dark/light theme and a full English and Georgian interface, switchable at any time.

| Page | What it shows | Status |
|---|---|---|
| Project Overview | A plain-language overview of the project. | Working |
| Project Pulse | Live health score with its evidence, codebase metrics and recent activity. | Working |
| Scan Center | Every scan the project has had: what ran, what it found, what failed, live progress, cancel, and where the next scan starts. | Working |
| Project Map | What the project is made of and the evidence for each claim. Exports a CycloneDX SBOM. | Working |
| What is this? | A model reads the project map and writes up what the application is and how it is built. Every statement must cite a real file; claims that cite nothing real are dropped. | Built |
| Git Timeline | Commit history, code growth, a file-change heatmap and a commit calendar. | Working |
| Build & Runtime | Detected dependencies, system versions and container status. | Working |
| Architecture | Project structure, detected stack, dependency graph and architecture patterns. | Working |
| Productivity | Author velocity, activity heatmaps, merge patterns and bus-factor analysis. | Working |

### Dashboard — codebase

| Page | What it shows | Status |
|---|---|---|
| Tech Debt | Debt as estimated hours and cost per category, complexity hotspots with code snippets, the trend over time, and one-click "add to action plan". | Working |
| Code Optimization | The performance findings (N+1 queries, inefficient loops, memory, async) with their code. | Working |
| API Dashboard | Every route detected in the scanned project, with its methods and response status, and a way to test an endpoint. | Working |
| DB Schema | Tables, columns and relations auto-detected from ORM models and migrations. | Working |
| Live Monitor | Real-time service health, scan events and system activity. Live probes of the project's services run only on a user action. | Working |
| Security Audit | Secrets, vulnerabilities and code-quality findings across the codebase, with severity and OWASP views, evidence levels, agreement, true/false-positive feedback, AI verification and bulk "send to action plan". | Working |

### Dashboard — planning and workspace

| Page | What it shows | Status |
|---|---|---|
| Roadmap | Lifecycle phases with sub-phases, checklists and progress, history, and optional AI-drafted phases. | Working |
| Action Plan | Sprint board: what to do now and next, priorities, risks, recovery plans and reminders. Items can be AI-drafted or imported in batches, and are closed automatically when a re-scan no longer finds the problem. | Working |
| Today | Daily focus, quick tasks, time blocks, the uncommitted changes in the working tree, and an optional AI-picked focus. | Built |
| Carry-Over | Unfinished tasks from previous sessions that need attention today. | Built |
| Notebook | Notes, observations and project documentation in one place. | Working |
| Ideas Warehouse | Ideas tracked from concept to implementation, with optional AI analysis of each idea. | Built |

### Dashboard — AI, agents and console

| Page | What it shows | Status |
|---|---|---|
| AI Models | Choose which model answers each AI job. Define reusable targets (a subscription you are logged in to, or a metered API key) and point each task at one. | Working |
| AI Analysis | AI code analysis in 7 types (structure, purpose, progress, security, quality, recommendations, danger), 9 modes (auto, architect, mentor, auditor, archaeologist, doctor, guide, cartographer, security) and 3 audience levels (developer, junior, non-technical), with saved conversations. | Built |
| AI Agents | Chat with specialised personas (CTO, Auditor, Architect, Security Engineer) that keep a persistent memory, or ask a "council" of several models for one synthesised answer. | Built |
| Claude Code Console | Real Claude Code sessions in the browser (see below). | Working |
| Build App | Describe an app idea and the agent pipeline builds it in the background. Answer the discovery questions in the page and follow each run. | Partial |
| Agent Observability | Live view of agent runs: which agent ran, when, why and with what result, plus failures, models used, per-agent analysis and the full roster. | Built |
| Venom Mode | The earlier idea-to-implementation engine: a planner model plans, a cheaper worker model writes, and scanners check the output in the loop. Kept working, but replaced by the agent pipeline. | Built |

### Dashboard — reports and multi-repo intelligence

| Page | What it shows | Status |
|---|---|---|
| Trends | How each metric changes over time, from a compact snapshot recorded after every scan; compare any two snapshots. | Working |
| Reports | Generate and download a full project report as HTML or Markdown. | Built |
| Due Diligence | Investor-style technical assessment: risk matrix, health, debt, security and architecture, with an optional AI summary; exports standalone HTML. | Built |
| Compare Repos | Side-by-side health scores, metrics and rankings for several repositories. | Partial |
| Software Genome | Cross-repo metrics, distributions and benchmarks, built from the repos scanned on this machine. | Partial |
| Knowledge Graph | Relationships between projects, languages, frameworks, libraries and patterns. | Partial |
| Market view | A market-style view across scanned repos: indices, sectors, movers, a risk map and an activity feed. | Partial |

### Dashboard — settings and administration

| Page | What it shows | Status |
|---|---|---|
| App Profile | Describe the target application (purpose, users, services) for more accurate AI analysis; the listed services also feed the health checks. | Built |
| Integrations | Connect Jira, Linear or GitHub Issues (see Integrations). | Built |
| Licences | Whether this copy is licensed, on which computer, until when. The issuer can list, issue, revoke and reinstate licences here, and move one to another machine. | Built |
| Updates | Whether a newer version exists, what changed, and one button to install it. | Built |
| Settings | System diagnostics, scanner management, AI provider status, cache control and access tokens. | Working |
| API docs | Interactive OpenAPI documentation at `/docs` and `/redoc`. | Working |

### AI features and models

| Feature | What it does | Status |
|---|---|---|
| Claude Code subscription as a model | Uses the local, logged-in `claude` CLI as a model provider, so analysis, the console and agents can run on a subscription instead of metered API keys. | Working |
| Cloud model APIs | Anthropic Claude, OpenAI, Google Gemini and Groq, behind one provider interface. | Built |
| Provider chain with failover | The order of providers to try is decided in one place; if one fails, the next answers automatically. | Built |
| Per-task model routing | 14 AI jobs can each be pointed at a different target: finding verification, narrative, page insights, council, due-diligence summary, roadmap, action plan, today's focus, ideas, the console, and agent tiers S/A/B/C. | Working |
| Page insights | Each major page (pulse, git, build, security, architecture, overview, debt, due diligence) can ask a model for a written insight grounded in that page's data. | Built |
| Finding verification | Classifies findings as true or false positives from a minimal code slice (see Findings). | Built |
| Narrative | Writes "what is this application" from the project map, citing files, and drops uncited claims. | Built |
| Council mode | Several models answer one hard question and the answers are combined into one. | Built |
| Planning helpers | Drafts roadmap phases, action-plan items, today's focus and idea analyses from the project's real data. | Built |
| Local models | Ollama models can answer analysis jobs or be configured as a fallback for agent tiers, keeping everything on the local network. | Built |
| Agent model tiers | Agents are routed by tier (S top, A, B, C cheapest) through one router with retries and backoff. When a provider reports a rate limit, the router waits and tries again rather than dropping to a weaker model. | Built |

### Claude Code Console

| Feature | What it does | Status |
|---|---|---|
| Real Claude Code in the dashboard | Runs the genuine local `claude` CLI in the browser, like VS Code or Cursor host it, scoped to the selected project: a live terminal over WebSocket, or a structured multi-turn chat that resumes sessions. | Working |
| Pre-seeded context | Each session starts with the project's Symbiosis MCP server attached and a context brief of the project, so the agent begins already knowing the codebase. | Working |
| Workbench tools | Browse project files in a read-only viewer confined to the project, paste screenshots straight into the prompt, set per-project rules, and rewrite a rough prompt into a clearer instruction. | Working |
| Session management | List, resume and close sessions; export any dialog as a readable Markdown transcript. | Working |

### Multi-agent software pipeline (idea → software)

| Feature | What it does | Status |
|---|---|---|
| Idea to software, end to end | Takes a plain-language idea through discovery, architecture, planning, coding, review and audit, and writes the generated project to disk (`--apply`). It has not yet produced a finished app that passes a real-browser check; the furthest live run built 15 of 18 planned increments. | Partial |
| 90 agents in 7 phases | 88 shipped agents plus 2 advisory operations agents. They cover the core build (discovery, architect, PM, coder, reviewer), specialist coders (backend, frontend, database, API, DevOps, tests, docs, refactoring), a QA layer of reviewers, an architecture board (API, data, security, cost, scalability, threat model, UX), an audit board of 15 auditors, 25 specialists (migration, localisation, SEO, legal and privacy, chaos, rollback safety and more) and meta-agents (meta-supervisor, prompt optimiser, adversarial verifier). Debate and voting helpers let several agents settle one question. | Built |
| Interactive discovery | If an idea lacks essentials (users, business model, success metrics), discovery stops with specific questions. The answers are fed back in and the run resumes; nothing is invented. | Built |
| Orchestration and resume | Built on LangGraph state graphs with a SQLite checkpointer, so a failed run resumes from the failing node. A stage "spine" around the graphs adds a global timeout, a circuit breaker and stage-level resume, with optional stages switched on or off by flags. | Built |
| Coder ↔ reviewer loop | Each task goes through coder and reviewer rounds, capped at 3. After that the task is marked for human review and the build moves on. Runs are bounded by a task cap, a graph recursion limit and wall-clock timeouts. | Built |
| Structured outputs | Agent replies are validated against pydantic schemas. Truncated or prose-wrapped JSON and common type slips are repaired deterministically, without another model call. | Built |
| Test-first increments (opt-in) | Plans the build as small increments. Tests are written first by a separate oracle author, the code is checked against them, and an execution gate runs them. A browser check tests whether the app actually opens and works. | Partial |
| Design contract from Figma | When a Figma file is given, its screens, elements, texts and design tokens become a hard contract for both the test author and the frontend coder. | Built |
| Architecture decision quality | Architecture decisions are challenged by a verifier from a different model tier. It uses factored chain-of-verification and an ATAM-style risk label, and checks each decision against a written decision constitution. Unresolved risks are logged, never silently accepted. | Built |
| Architecture panel | The idea is classified against a taxonomy of architecture disciplines, and only the disciplines that apply take part. A chief-architect panel runs them in dependency order, with exactly one owning discipline per decision. Cross-discipline conflicts are detected and routed to the right layer. The result is written as ARCHITECTURE.md, DECISIONS.md and gates.md and scored on a deterministic weakest-link scorecard. Built code is later checked against the panel's gates. | Built |
| Specification quality | A deterministic gap engine lists the required specification fields still unfilled, and researchable gaps go to an evidence-backed researcher that uses real web search. A linter applies IEEE 29148, INCOSE and requirement-smell rules. Self-consistency scoring (semantic clustering and entropy over several samples) flags unstable decisions. The final spec is rendered as PROJECT.md. | Built |
| Agent knowledge and memory | A library of 130 SKILL.md knowledge modules is retrieved by meaning. Agents have three-tier memory (project records, vector search, session state) with Postgres, Qdrant and Redis backends available, and shared prompt-injection fencing for untrusted free text. | Built |
| Human accountability gate | A deterministic stage works out which sign-offs the law or a standard places on a named, liable person, from the project's regulatory classification and the actions about to be taken. It halts the pipeline until that person supplies them; no agent can sign off for itself. | Built |
| Compliance and remediation | Compliance-as-code checks, a technical-debt ledger, finding triage and a remediation stage turn audit results into tracked work. | Built |
| Prompt-injection containment | Agents that read untrusted code run on a backend with no tools, no MCP servers, an empty working directory and the parent session's approval variables removed. This was verified with a live decoy-secret injection probe. | Built |
| Safe execution of generated code | Generated code and its tests run under a supervisor that keeps any server they start on loopback and kills the whole process tree on timeout. An optional Docker sandbox adds memory, CPU and process limits, with networking off on request. | Built |
| Execution mode switch | Each project is in `standard` mode (work directly) or `agents` mode (development goes through the pipeline). One switch is shared by Claude Code (`/symbiosis-mode`) and the dashboard toggle. | Working |
| Custom agents | Users can create config-driven agents from the dashboard; they can never overwrite a shipped agent. Agent prompts and settings can be edited there, with rollback. | Built |

### Agent evaluation, prompts and observability

| Feature | What it does | Status |
|---|---|---|
| Golden datasets and LLM judge | Shipped smoke datasets are scored per agent by an LLM-as-judge (`symbiosis agents eval`). The current set is small: 12 cases in 5 smoke datasets. | Partial |
| Regression detector | `agents regression-check` re-runs the datasets and flags any agent whose scores dropped against the stored baseline. | Built |
| Judge-versus-human agreement | Cohen's kappa between the LLM judge and human labels. The metric exists, but no human-labelled cases have been collected yet. | Partial |
| Prompt versioning | Append-only prompt store: `symbiosis prompts list/show/store/activate/rollback/diff`. The prompt optimiser only proposes variants; a human activates them. | Built |
| Run logs | Agent runs and their events are logged with tokens, estimated cost and duration; a meta-supervisor cycle reviews this real telemetry. | Built |
| Roster audit | `symbiosis agents audit` checks that the registry, configs and code agree, and that no agent is left unwired. | Built |
| Provider preflight | `symbiosis agents preflight` checks credentials and connectivity for every model tier before a run. | Built |

### MCP server for coding agents

Coding agents such as Claude Code connect over stdio (`symbiosis mcp`, or `symbiosis-mcp`). `symbiosis mcp --install` registers the server with Claude Code, Cursor, VS Code, Windsurf, Cline or Continue. The author's own Claude Code sessions use it to read project data and to add roadmap phases and action items.

| Tool group | What coding agents can do | Status |
|---|---|---|
| Scan control (3 tools) | `start_scan`, `scan_status`, `rescan_and_resolve`: start a background scan, follow it, or re-scan and close the action items that are fixed. | Working |
| Project understanding (8) | `get_project_info`, `get_xray`, `get_architecture`, `get_architecture_intelligence`, `get_database_schema`, `get_dependencies`, `get_git_stats`, `read_file_snippet`. | Working |
| Quality and security (6) | `get_security_findings`, `get_sca`, `get_code_quality`, `get_code_optimization`, `get_tech_debt`, `get_security_standards`. | Working |
| Maturity and progress (5) | `get_health_score`, `get_readiness`, `get_sdlc_assessment`, `get_sdlc_failing`, `get_overall_progress`. | Working |
| Planning, read and write (10) | `get_roadmap`, `get_roadmap_phase`, `add_roadmap_phase`, `get_action_plan`, `get_action_item`, `get_next_actions`, `create_action_item`, `update_item_status`, `get_today_focus`, `generate_prompt` (a context-rich prompt for a task). | Working |
| Agents (6) | `list_agents`, `describe_agent`, `run_agent`, `run_build_pipeline`, `run_full_pipeline`, `get_agent_run`. | Built |
| Gateway | Tools that change state, or that start billable agent runs, pass a gateway with per-tool and billable-run rate limits, a read-only switch and a JSONL audit log. | Working |

### CLI commands

| Command | What it does | Status |
|---|---|---|
| `symbiosis init` | Writes a starter `symbiosis.yaml`. | Working |
| `symbiosis scan` | Runs all applicable scanners and prints JSON, or SARIF 2.1.0 (`--format sarif -o`). `--scanner` runs a subset; `--envelope` emits a findings-only form with whitelisted fields. | Working |
| `symbiosis serve` | Starts the dashboard; `--allow-host` permits named hosts and `--reload` is for development. | Working |
| `symbiosis start` | Opens the dashboard in the browser (the desktop-shortcut entry). | Built |
| `symbiosis watch` | Dashboard plus file watching: re-scans on changes and pushes updates to open pages. | Built |
| `symbiosis fleet up / status / down` | One isolated dashboard process per project, each on its own port. | Built |
| `symbiosis security` | Security and quality scan with a severity filter; `--fail-on critical/high/medium/low` exits non-zero for CI gates. | Built |
| `symbiosis analyze` | AI analysis in the terminal (7 types, 9 modes, 3 audience levels). | Built |
| `symbiosis report` | Writes a full HTML or Markdown project report, optionally with an AI summary. | Built |
| `symbiosis due-diligence` | Writes the due-diligence assessment as JSON or HTML, optionally with an AI summary. | Built |
| `symbiosis info` | A neofetch-style project summary in the terminal. | Built |
| `symbiosis diff` | Compares the first and latest snapshots to show how the project changed. | Built |
| `symbiosis audit` | Audits the last scan: do the numbers add up, and do the findings point at real code? | Built |
| `symbiosis deep-verify` | L4 verification with external tools (Bandit, pip-audit, Semgrep) where installed. | Built |
| `symbiosis sdlc` | Shows SDLC standards status; `--failing` lists only the gaps. | Partial |
| `symbiosis scan-remote <url>` | Clones a public GitHub or GitLab repository (optionally one branch) and scans it. | Built |
| `symbiosis scan-batch` | Scans many repositories in parallel from a list and compares them. | Built |
| `symbiosis worker` | Background queue workers that scan repositories on a schedule for the multi-repo store. | Built |
| `symbiosis hook install / uninstall / status` | Manages a git pre-commit hook that scans staged files. | Built |
| `symbiosis vscode` | Generates a `.vscode` configuration for the project. | Built |
| `symbiosis projects list` | Lists registered projects. | Working |
| `symbiosis plugin list` | Lists built-in and external scanner plugins. | Built |
| `symbiosis completion bash/zsh/fish` | Prints a shell-completion script. | Built |
| `symbiosis mcp` | Starts the MCP server; `--install` registers it with an AI coding tool. | Working |
| `symbiosis mode [standard/agents]` | Shows or sets the project's execution mode. | Working |
| `symbiosis agents run / run-pipeline` | Runs the build graph, or the full multi-stage pipeline, on an idea. Options cover resume, auto-resume, interactive discovery, `--apply`, and skipping stage groups (design, review, tests, audit, hardening, operations…). | Partial |
| `symbiosis agents list / show` | Lists past runs and prints a run's summary. | Built |
| `symbiosis agents run-custom / meta-cycle / optimize-prompts` | Runs one (custom) agent, runs a meta-supervision cycle over real telemetry, or proposes improved prompts for an agent. | Built |
| `symbiosis agents preflight / audit / datasets / eval / regression-check` | Provider checks, roster audit, golden datasets, evaluation and regression detection. | Built |
| `symbiosis prompts …` | Prompt versions: list, show, store, activate, rollback, diff. | Built |
| `symbiosis venom` | The legacy idea-to-implementation engine, with planner and worker providers, a budget and resume. | Built |
| `symbiosis licence …` | `status`, `machine` (this computer's code, to request a licence), `install`, `remove`; for the issuer, `keygen`, `issue` and `inspect`. | Built |
| `symbiosis auth …` | Creates, lists and deletes users for the off-by-default team scaffold. | Partial |
| `symbiosis version` / `--version` | Prints the version. | Working |
| `symbiosis-hook`, `symbiosis-lsp`, `symbiosis-mcp` | Stand-alone entry points for the pre-commit hook, the language server and the MCP server. | Built |
| `python -m symbiosis.release` | Shows or bumps the version, which is stored in exactly one place. | Working |
| `python -m symbiosis.updates.publish` | Publishes, re-signs or inspects the signed release index used by the updater. | Built |

### API and live updates

| Feature | What it does | Status |
|---|---|---|
| REST API | About 400 routes in 85 groups cover everything the dashboard shows. They include scans, findings, AI, agents, console, planning, projects, git, architecture, security, SCA, SBOM, attack surface, OSS risk, predictions, snapshots, visualisations (treemap, dependency graph, commit calendar), search, exports and badges. | Working |
| Route inventory | Every route is classified once: its permission (read, write, execute, admin) and where it may run. A test fails if a new route is not classified. | Working |
| Live updates | A WebSocket pushes scan progress, file-change re-scans and agent events to open pages; streaming endpoints return AI answers as they are generated. | Working |
| Health endpoints | `/api/health`, `/live` and `/ready` for monitoring and containers. | Working |
| Response caching | ETag responses, and an API cache keyed by project so two tabs on two projects never see each other's data. | Working |

### Editor integration

| Feature | What it does | Status |
|---|---|---|
| Language server | `symbiosis-lsp` speaks the Language Server Protocol over stdio for VS Code, Neovim, Emacs and Sublime Text. It provides diagnostics on save from the scanners, quick-fix code actions and hover details. | Built |
| VS Code extension | Version 0.1.0, with "Refresh Findings", "Open Dashboard" and "Scan Current Branch"; the dashboard can install it. | Built |

### CI/CD and git hooks

| Feature | What it does | Status |
|---|---|---|
| Security gate | `symbiosis security --fail-on <severity>` returns a failing exit code when findings at or above that severity exist. | Built |
| SARIF 2.1.0 export | For GitHub code scanning and other tools. It is validated against the official schema, and scanners that did not measure are reported as tool notifications, never as clean. | Built |
| Pre-commit hook | Scans only staged files, with selectable scanners and a fail-on threshold. Works through `symbiosis hook install` or the pre-commit framework. | Built |
| Branch and diff scanning | Narrows results to changed code for fast pull-request feedback. | Working |
| CI templates | Ready pipeline templates for GitHub Actions, GitLab CI, Jenkins, Azure DevOps, Bitbucket Pipelines and CircleCI. They exist as a library, not yet as a command. | Partial |
| Policy gates | YAML quality-gate rules (metric, operator, threshold, fail or warn). The engine exists but is not yet wired into a command. | Partial |
| The project's own CI | GitHub Actions workflows for lint, tests, build, Docker and security gate, plus manual publish (PyPI, Docker image, docs site), release and Windows-installer workflows. | Built |

### Reports and exports

| Feature | What it does | Status |
|---|---|---|
| Project report | Full HTML or Markdown report, with an optional AI summary, from the CLI or the Reports page. | Built |
| Due-diligence report | Investor-style JSON or standalone HTML. | Built |
| Findings export | SARIF 2.1.0, CSV and Markdown. | Built |
| SBOM | The project map exported as CycloneDX, so other tools can check it. | Working |
| Console transcripts | Any Claude Code session exported as Markdown. | Built |
| Agent run artifacts | Each run's summary, dossier, logs and generated files under `.symbiosis/agents/<run_id>/`. | Built |

### Notifications and alerts

| Feature | What it does | Status |
|---|---|---|
| In-page notices | Toast messages for actions and results across the dashboard. | Working |
| Notification centre | Stored notifications with an unread count and mark-as-read. | Built |
| Reminders | Reminders on action-plan items. | Built |
| Threshold alerts | Alerts when scan metrics cross thresholds, with acknowledge and history. | Partial |
| Webhooks | `scan.completed` and `health.threshold` events to registered URLs, with a test call and a delivery log. Part of the team scaffold. | Partial |

### Integrations

| Integration | What it does | Status |
|---|---|---|
| Claude Code | MCP server, hosted console, `/symbiosis-mode` switch, and the subscription as a model provider for analysis and agents. | Working |
| Other MCP clients | One-command registration with Cursor, VS Code, Windsurf, Cline and Continue. | Built |
| Jira, Linear, GitHub Issues | Pushes high and critical findings and action items as tickets, and pulls ticket status back; closing a ticket marks the item done. | Built |
| Repository discovery | Finds repositories through the GitHub, GitLab and Bitbucket APIs. | Partial |
| OSV | Open-source vulnerability advisories for SCA. | Working |
| Semgrep, Bandit, pip-audit | Optional external analysers for broader rules and L4 confirmation. | Built |
| Figma | Design files become a design contract for the agent pipeline. | Built |
| Docker | Container status on the Build page, and the optional sandbox for agent-run code. | Built |
| Sentry, Langfuse | Error tracking and LLM tracing, active only if the operator configures them. | Built |

### Multi-repo intelligence

| Feature | What it does | Status |
|---|---|---|
| Software Genome store | Normalised metrics for every scanned repository, updated after each scan. | Partial |
| Benchmarks and industry view | Compares a repository with the others in the store, grouped by language, framework and size. | Partial |
| Knowledge graph | Links projects, languages, frameworks, libraries and patterns; finds similar projects. | Partial |
| Predictive analytics | Pure-Python regression, t-tests and significance checks on metric history. | Partial |
| OSS package risk | Package-level risk from maintenance indicators. | Built |
| Batch, remote and scheduled scans | `scan-batch`, `scan-remote` and queue workers fill the store with more repositories. | Built |

All of this works over the repositories scanned on this machine; no shared or global database exists yet.

### Licensing, versions and updates

| Feature | What it does | Status |
|---|---|---|
| Signed licences | A licence is a signed statement of who may run the software, on which machines and until when. It uses the ISO/IEC 19770-3 entitlement vocabulary, so a corporate buyer can audit it. The signing key never exists on a customer machine. | Built |
| Licence tools | `symbiosis licence` commands and the Licences page let a holder request, install and inspect a licence, and let the issuer create one. | Built |
| Versioning | One version number in one file, read by the package, the installer and the update channel, and bumped only by `python -m symbiosis.release`. | Working |
| In-app updates | A signed release index protected against rollback and freeze attacks. Downloads are checked against the signed hash, and an install rolls back by itself if it fails. The Updates page shows what changed and installs with one button. | Built |
| Changelog | A maintained CHANGELOG (0.5.0 and 0.6.0 released in September 2026), with a git-cliff configuration for generating it from commits. | Working |

### Privacy of the scanned code

| Feature | What it does | Status |
|---|---|---|
| Local first | Scanning and analysis run on your machine with no account. Results stay in the project's `.symbiosis/` folder, or in the operator's folder for a read-only scan. Nothing calls home by default: update checks run only when you press "check now", and licences are verified offline. | Working |
| You choose what leaves | By default, only dependency names and versions leave the machine (to OSV, for vulnerability lookups). Code reaches a model only through the AI features, and only through the provider you assign to each job; a local Ollama model keeps it on your own network. | Working |
| Approved addresses only | Any address a project's own files name (health checks, App Profile services, URLs in its `.env`, ticketing URLs) is contacted only if it is this machine's loopback, or after the operator approves that exact destination. DNS answers and redirects are re-checked. | Working |
| `.env` is data, not configuration | A scanned project's `.env` never enters Symbiosis's own environment. | Working |
| Operator secrets kept apart | The operator's own keys live in a secret store in the home folder, never inside a scanned tree. Detected secrets are redacted in every output. | Working |
| Findings-only export | `symbiosis scan --envelope` rebuilds every finding from a whitelist of safe fields, with no source code, snippets, messages or git identities. Results can leave the machine without the code they describe. | Built |
| No telemetry by default | Error tracking and LLM tracing start only if the operator configures them. | Working |

### Security of the tool itself

| Feature | What it does | Status |
|---|---|---|
| Loopback by default | The dashboard binds to localhost. Other hosts must be allowed explicitly, and the Docker instructions publish on 127.0.0.1 only. | Working |
| Request gate | One gate sits in front of every route and WebSocket. It refuses unknown host names (blocking DNS rebinding) and cross-site browser requests. Requests Symbiosis sends on a project's behalf are marked, so a scanned project can never drive the dashboard's own routes. Per-endpoint rate limits apply, and every route has a declared permission level. | Working |
| Code it did not write | Anything Symbiosis runs for a project (tests, generated apps, console sessions) is held to loopback by a supervisor that also reaps the whole process tree. | Working |
| Windows and Docker holds | The same hold on Windows uses a Job Object, and Docker access by such code goes through a held API path. | Built |
| Safe git and command lines | Git on a scanned tree is run so the repository's own hooks and config cannot execute. Values from outside the process are guarded before they reach a command line. | Working |
| File access confined | File views and pasted images are confined to the active project's root. | Working |
| Signed artefacts | Licences and the update index are cryptographically signed and verified before use. | Built |
| Security policy | `SECURITY.md` with a disclosure process. | Working |

### Performance and reliability

| Feature | What it does | Status |
|---|---|---|
| Real parallelism | Each scanner runs in its own process, so a wave of scanners truly runs at the same time. | Working |
| Real-world timing | A deep scan of a production monorepo of about 1,800 files, with all scanners, took about 3 minutes (October 2026). | Working |
| Size-based budgets | Time and size budgets come from the project's size, in one place, instead of fixed ceilings. | Working |
| Smart caching | One scan per project at a time. Others wait for its result, and the result is reused for as long as the scan took to compute; a TTL cache covers expensive helpers. | Working |
| Deadlock freedom | Scanners never re-enter the engine; dependencies are declared and their results passed in. | Working |
| Fast start | Heavy command groups such as the agent system load only when used, so ordinary commands start quickly. | Working |
| Durable state | The scan journal and agent checkpoints survive restarts; JSON data migrates between versions with backups. | Working |
| Optional backends | JSON files by default; SQLite and PostgreSQL storage and a Redis cache are available for larger setups. | Partial |

### Languages

| Feature | What it does | Status |
|---|---|---|
| Python, JavaScript, TypeScript | The deepest coverage: AST security and quality, taint flow, optimisation and debt analysis. | Working |
| Go, Java, Ruby, Rust, C, C++ | Tree-sitter security and quality rules, plus taint propagation where available. | Partial |
| PHP, C#, Kotlin, Swift | Grammars are bundled and some rules exist (for example PHP file inclusion and C# taint propagation); coverage is still growing. | Partial |
| Coverage honesty | Each scan reports which languages and files it could actually analyse. | Working |
| Interface languages | English and Georgian, 1,652 strings each. | Working |

### Team and enterprise scaffold (off by default)

| Feature | What it does | Status |
|---|---|---|
| Accounts and roles | Local users with admin, member and viewer roles; GitHub OAuth login and repository picker. | Partial |
| Single sign-on | OpenID Connect and SAML 2.0. | Partial |
| RBAC, organisations and teams | Granular permissions, organisations, teams, API keys and usage. | Partial |
| Audit log | Records enterprise actions, with an export. | Partial |
| Billing and metering | Stripe subscription tiers and per-tenant usage metering. | Partial |
| Sharing and assignment | Share tokens; assign, comment on and track the history of findings. | Partial |

These are switched on only by `symbiosis serve --dev-scaffold`. The shipped product is single-user and local.

### Tests and engineering

| Feature | What it does | Status |
|---|---|---|
| Test suite | 464 test files with about 6,100 test functions. A full run recorded on 2026-10-30 passed 7,527 test cases with 0 failures. | Working |
| Hermetic tests | Tests use no real network or credentials, never read a `.env` and never write into a real project. | Working |
| Four-step verification | Each change goes through four checks: (1) unit tests; (2) a run on a real project; (3) an adversarial multi-angle review; (4) the full suite. Lessons are recorded in a log of 100+ entries, and the design decisions in architecture decision records. | Working |
| Real-project gap audits | Real scans of the author's production projects are audited finding by finding (true or false positive), with an independent search for missed issues. The gaps found become scanner backlog items. | Working |
| Dashboard self-audit | `symbiosis audit` and a dashboard audit check that every page's numbers are true and every finding points at real code. Pages are also checked in a real headless browser. | Working |
| Code quality tooling | Ruff linting and formatting, mypy configuration, coverage reports, ADRs and a versioning policy. | Working |
| Meta-observatory | A small separate dashboard (port 9001) that tracked this project's own development in its early phase. It is not used since April 2026. | Built |
| Size | About 156,000 lines of Python in 513 modules, plus Jinja2 templates and vanilla JavaScript, built over 858 commits since March 2026. | Working |

### Tech stack

| Layer | Technology | Status |
|---|---|---|
| Core | Python 3.11+ (developed on 3.13), Click CLI, hatchling packaging. | Working |
| Web | FastAPI, Uvicorn, Jinja2, vanilla JavaScript, WebSocket, an xterm terminal for the console. | Working |
| Analysis | Python `ast`, tree-sitter with 14 grammars, esprima, OSV, optional Semgrep, Bandit and pip-audit. | Working |
| AI | Anthropic, OpenAI, Gemini, Groq and Ollama providers, the Claude Code CLI, LiteLLM, sentence-transformers and FAISS for skill retrieval. | Working |
| Agents | LangGraph with a SQLite checkpointer, pydantic v2 schemas, structlog, tenacity, FastMCP. | Built |
| Data | JSON files by default and SQLite for agent logs and checkpoints, with PostgreSQL, Redis and Qdrant clients for larger setups. | Working |
| Security | `cryptography` for signed licences and updates; loopback supervisor; Windows Job Objects. | Working |
| Packaging | Docker, PyInstaller and Inno Setup, git-cliff, MkDocs Material, GitHub Actions. | Built |
| Editor | Language Server Protocol, TypeScript VS Code extension. | Built |

### Planned

| Feature | What it does | Status |
|---|---|---|
| Finished idea-to-app runs | A pipeline run that ends in an app which opens and works in a real browser. | Planned |
| Evidence-based standards | Re-base the SDLC and security-standards checks on measured evidence instead of presence. | Planned |
| Larger evaluation set | More golden cases per agent and human labels for the judge-agreement metric. | Planned |
| Published distribution | Signed installer and package releases through the update channel. | Planned |
