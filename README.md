# Awesome Cursor Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome [skills](https://docs.cursor.com/agent/skills) for [Cursor](https://cursor.com), the AI code editor.

Skills are reusable `SKILL.md` instruction files that teach the AI agent how to perform specific tasks — from setting up analytics to scaffolding entire projects. In cursor, they live in `.cursor/skills/` (personal) or project directories and are automatically discovered by the agent.

## Contents

- [Skills](#skills)
- [Plugins](#plugins)
- [Cursor Resources](#cursor-resources)
- [Contributing](#contributing)

---

## Skills

Ready-to-use `SKILL.md` files you can copy into your `.cursor/skills/` directory. Each one teaches the agent a specific engineering workflow.

### Cursor-Native

Skills that harness Cursor's unique agent capabilities — things only an AI inside Cursor can do.

- [`suggesting-cursor-rules`](resources/suggesting-cursor-rules/SKILL.md) - If you keep correcting the agent on the same convention, it suggests a `.cursor/rules/` file to encode it permanently.
- [`suggesting-cursor-hooks`](resources/suggesting-cursor-hooks/SKILL.md) - If you keep asking the agent to run the same check (lint, types, tests), it suggests a `.cursor/hooks.json` hook to automate it.
- [`switching-projects`](resources/switching-projects/SKILL.md) - Switch the active workspace to a different project using the `cursor-app-control` MCP, without opening a new window.
- [`saving-workspace-context`](resources/saving-workspace-context/SKILL.md) - Automatically persist research, decisions, and learnings to workspace files so knowledge survives across conversations.
- [`visual-qa-testing`](resources/visual-qa-testing/SKILL.md) - Open the app in Cursor's built-in browser, take screenshots, check console errors, and audit network requests after making changes.
- [`verifying-in-browser`](resources/verifying-in-browser/SKILL.md) - Start the dev server, open the app side-by-side with your code, and verify rendering, console, and network health.
- [`profiling-performance`](resources/profiling-performance/SKILL.md) - Profile CPU performance of a running app using Cursor's browser profiler to capture call stacks and identify slow functions.
- [`screenshotting-changelog`](resources/screenshotting-changelog/SKILL.md) - Generate visual before/after PR descriptions by screenshotting UI changes across branches.
- [`best-of-n-solving`](resources/best-of-n-solving/SKILL.md) - Try multiple approaches to a hard problem in parallel using isolated git worktrees, then pick the best solution.
- [`parallel-exploring`](resources/parallel-exploring/SKILL.md) - Explore a large codebase fast by launching multiple read-only subagents that investigate different areas simultaneously.
- [`grinding-until-pass`](resources/grinding-until-pass/SKILL.md) - Keep iterating autonomously — fix, run, check, repeat — until tests pass, the build succeeds, or linting is clean.
- [`finding-dev-server-url`](resources/finding-dev-server-url/SKILL.md) - Scan running terminals for dev server URLs and ports, report what's running where, and open the app in Cursor's browser.
- [`monitoring-terminal-errors`](resources/monitoring-terminal-errors/SKILL.md) - Watch a running process for crashes and stack traces, navigate to the failing file, and fix it automatically.
- [`detecting-port-conflicts`](resources/detecting-port-conflicts/SKILL.md) - Detect `EADDRINUSE` errors, find what's using the port, and resolve by killing the process or suggesting an alternative.
- [`tailing-build-output`](resources/tailing-build-output/SKILL.md) - Monitor a build process for warnings and errors as they stream, fix issues before the build finishes.
- [`responsive-testing`](resources/responsive-testing/SKILL.md) - Open the app at multiple viewport sizes (mobile, tablet, desktop), screenshot each, and report layout breakage.
- [`dark-mode-testing`](resources/dark-mode-testing/SKILL.md) - Toggle between light and dark mode in the browser, screenshot both, and flag missing token mappings or contrast issues.
- [`accessibility-auditing`](resources/accessibility-auditing/SKILL.md) - Use the browser's aria tree to audit for missing labels, broken tab order, ARIA misuse, and contrast issues.
- [`form-testing`](resources/form-testing/SKILL.md) - Fill and submit every form with valid/invalid data using the browser, verifying validation, error states, and success flows.
- [`parallel-test-fixing`](resources/parallel-test-fixing/SKILL.md) - When multiple tests fail, assign each to a separate subagent that fixes it independently in parallel.
- [`codebase-onboarding`](resources/codebase-onboarding/SKILL.md) - Launch parallel explore subagents to investigate architecture, data models, auth, APIs, and deployment — then synthesize an onboarding doc.
- [`comparing-branches-visually`](resources/comparing-branches-visually/SKILL.md) - Run two branches on different ports, screenshot the same pages from each, and produce a visual diff for PRs.
- [`auto-type-checking`](resources/auto-type-checking/SKILL.md) - Run `tsc --noEmit` after file edits to catch type errors immediately. Supports Cursor hooks for automation.
- [`suggesting-skills`](resources/suggesting-skills/SKILL.md) - When you're struggling with a task a known skill handles, the agent suggests installing it.
- [`parallel-ci-triage`](resources/parallel-ci-triage/SKILL.md) - Fetch failing GitHub Actions logs, assign each failing job to a parallel subagent, fix independently, then merge and re-run CI.
- [`parallel-code-review`](resources/parallel-code-review/SKILL.md) - Run four read-only subagents in parallel — security, performance, correctness, readability — and merge into one review report.
- [`network-request-auditing`](resources/network-request-auditing/SKILL.md) - Use the browser's network log to flag failed requests, slowness, duplicates, and risky payloads after real user interactions.
- [`recording-browser-flow-as-test`](resources/recording-browser-flow-as-test/SKILL.md) - Walk a flow in Cursor's browser, log each step, then emit a Playwright spec using role/name locators from the accessibility tree.
- [`building-skills-from-patterns`](resources/building-skills-from-patterns/SKILL.md) - Turn repeated multi-step workflows into a new `SKILL.md` under `.cursor/skills/` so the agent can reuse them.
- [`cursor-usage`](https://github.com/chocolatemale/cursor-usage) - Build a billing-cycle usage canvas from the local Cursor session. Keeps Settings quota bars, chargedCents list price, and the Stripe invoice on three separate rulers.

### Analytics & Tracking

- [`adding-analytics`](resources/adding-analytics/SKILL.md) - Add PostHog event tracking, page views, feature flags, and session replay to any web app.
- [`adding-feature-flags`](resources/adding-feature-flags/SKILL.md) - Add feature flags for gradual rollouts and A/B testing using PostHog or a simple local implementation.
- [`agent-kill-switch`](https://github.com/vivekchand/clawmetry/tree/main/skills/agent-kill-switch) - Install ClawMetry to see what the coding agents on the machine are doing and spending, stop one session on request, and hold risky tool calls for approval ([website](https://clawmetry.com)).
- [`posthog-llm-analytics`](https://github.com/PostHog/skills/tree/main/skills/posthog/llm-analytics) - Instrument LLM calls with token usage, latency, cost tracking, and model comparison.
- [`posthog-migrations`](https://github.com/PostHog/skills/tree/main/skills/posthog/migrations) - Migrate from other analytics providers (Amplitude, Mixpanel, GA) to PostHog.

### Error Tracking & Monitoring

- [`adding-error-tracking`](resources/adding-error-tracking/SKILL.md) - Add Sentry crash reporting, performance monitoring, and source maps.

### Authentication & Payments

- [`adding-auth`](resources/adding-auth/SKILL.md) - Add OAuth login, session management, and protected routes with Auth.js (NextAuth).
- [`adding-stripe`](resources/adding-stripe/SKILL.md) - Integrate Stripe checkout, subscriptions, webhooks, and customer portal.
- [`authsome`](https://github.com/agentrhq/authsome) - Local credential broker for AI agents. Log in once via OAuth2 or API key, encrypted vault stores credentials, local proxy injects them at request time so Cursor's agent never sees raw secrets. 45 providers bundled including GitHub, Google, OpenAI, Linear, Slack, Notion, Resend, Stripe.
- [`eu-einvoicing-en16931-compliance`](https://github.com/usernamap/eu-b2b-compliance-mcp/tree/main/skills/eu-einvoicing-en16931-compliance) - Validate, parse, generate, and convert EU/FR 2026 EN 16931 e-invoices (Factur-X PDF/A-3, Peppol UBL, XRechnung 3.0), run live INSEE/VIES/OpenPeppol audits, and generate/parse ISO 20022 SEPA pain.001, pain.008 & camt.053/054 XML via Remote MCP.

### Testing

- [`adding-e2e-tests`](resources/adding-e2e-tests/SKILL.md) - Set up Playwright with config, example tests, page objects, and CI integration.
- [`writing-tests`](resources/writing-tests/SKILL.md) - Analyze existing code and write comprehensive unit and integration tests with proper mocking, edge cases, and assertions.
- [`python-tdd-with-uv`](resources/python-tdd-with-uv/SKILL.md) - Test-driven development in Python using uv — red-green-refactor cycle with vertical slicing and fast dependency management.
- [`mattpocock-tdd`](https://github.com/mattpocock/skills/tree/main/tdd) - Vertical-slice TDD for AI agents — one test, one implementation, repeat. Prevents over-engineering and speculative tests.
- [`anthropic-webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Automated browser testing for web apps with screenshot verification and interaction flows.
- [`aftertaste`](https://github.com/mcbbugu/aftertaste) - Screenshot a preview URL and score whether the UI still looks like AI slop. Can write a Cursor skill from the fonts and colors it found.
- [`api-smoke-testing`](resources/api-smoke-testing/SKILL.md) - Discover API routes from the codebase, hit every endpoint, and report which ones return errors.
- [agent-qa](https://github.com/vostride/agent-qa/tree/main/skills) - Three Cursor-compatible Agent Skills for authoring, running, and triaging natural-language web/mobile tests with persistent execution memory.

### Workflow

- [`babysitting-pr`](resources/babysitting-pr/SKILL.md) - Monitor an open PR for CI failures, review comments, and merge conflicts — then fix them automatically to keep the PR merge-ready.
- [`creating-pr`](resources/creating-pr/SKILL.md) - Create clean, review-ready pull requests with conventional titles, structured descriptions, and linked issues.
- [`writing-commit-messages`](resources/writing-commit-messages/SKILL.md) - Write conventional commit messages with type prefixes, scopes, and meaningful descriptions.
- [`incident-response`](resources/incident-response/SKILL.md) - Handle production incidents — triage severity, mitigate, communicate status, and write blameless postmortems.
- [`systematic-debugging`](resources/systematic-debugging/SKILL.md) - Structured debugging methodology — reproduce, isolate, hypothesize, and verify using git bisect, binary search, and logging.
- [`chatcrystal`](https://github.com/ZengLiangYi/ChatCrystal/tree/main/skills) - Local-first memory recall and writeback skills for AI coding sessions via ChatCrystal Core and MCP.
- [`paleo`](https://github.com/mocasus/paleo) - A collection of 6 token-saving skills for AI coding agents (compress output, trim context, budget caps, merge chatter, summarize tool output, compact JSON) — benchmarked median 53.8% fewer output tokens, zero quality loss. Installs in Cursor via `npx skills add mocasus/paleo` (also Claude Code, Codex, Gemini CLI, OpenCode, Qwen).

### Infrastructure & DevOps

- [`adding-docker`](resources/adding-docker/SKILL.md) - Dockerize any app with a multi-stage Dockerfile, docker-compose, and .dockerignore.
- [`setting-up-ci`](resources/setting-up-ci/SKILL.md) - Set up a GitHub Actions CI/CD pipeline with linting, testing, type-checking, and deployment.
- [`setting-up-terraform`](resources/setting-up-terraform/SKILL.md) - Infrastructure-as-code with provider config, modules, remote state, and CI integration.
- [`antonbabenko-terraform`](https://github.com/antonbabenko/terraform-skill) - Terraform and OpenTofu skill — testing, modules, CI/CD, and production patterns.
- [`kubernetes-deploying`](resources/kubernetes-deploying/SKILL.md) - Deploy to Kubernetes — Deployments, Services, Ingress, ConfigMaps, health checks, and autoscaling.
- [`dropthehassle-publish`](https://github.com/bosmdavid-gif/dropthehassle-skill/tree/main/skills/dropthehassle-publish) - Publish AI-built sites and web apps to a free HTTPS link or your own domain (buy + auto-connect, no DNS). Server part? Link it via the Backend card.

- [`cohesivity`](https://github.com/cohesivity-org/cohesivity-plugin/tree/main/skills/cohesivity) - cohesivity.ai offers free agent native backend services. Anonymous account (no-signup) to get started through MCP or API. Hosting, postgres, email, storage, containers, LLMs, voice and third-party APIs. Includes free tiers and 5 USD/mo in AI and Search credits. Top-ups through x402.

- [Shipvela Publish](https://github.com/stefanautomateed/shipvela-codex/tree/main/plugins/shipvela/skills/publish) - Publish static websites through an OAuth MCP connection with owner review of staged files, then inspect deployment status and logs; requires a Shipvela account (Hobby: 3 projects and 20 publishes/month).

### Code Quality & Security

- [Insomnia Security Plugin & Skill](https://github.com/CQR-Cybersecurity-LLC/insomnia-mcp) - Claude Code / Cursor / Antigravity security plugin & MCP server delivering 160 SAST/taint, live secret validation, SCA/SBOM, Web DAST, OSINT, and 21,100+ 1-Day CVE verification tools (`https://mcp.insom.ai/mcp`, 50 free credits).
- [`reviewing-code`](resources/reviewing-code/SKILL.md) - Thorough code review focused on correctness, maintainability, performance, and best practices.
- [`auditing-security`](resources/auditing-security/SKILL.md) - Systematic security audit checking for OWASP Top 10 vulnerabilities, secrets exposure, and insecure patterns.
- [`auditing-performance`](resources/auditing-performance/SKILL.md) - Audit bundle size, rendering, database queries, and Core Web Vitals.
- [`sentry-code-simplifier`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/code-simplifier) - Refactor for clarity, consistency, and maintainability — eliminates dead code, fixes naming, and reduces complexity.
- [`sentry-find-bugs`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/find-bugs) - Scan local branch changes for bugs, security vulnerabilities, and code quality issues.
- [`sentry-code-review`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/code-review) - Code review following Sentry's engineering practices.
- [`sentry-security-review`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/security-review) - Security code review for injection, XSS, auth bypass, and IDOR vulnerabilities.
- [`sentry-django-perf-review`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/django-perf-review) - Django-specific performance review — N+1 queries, select_related, caching, and serialization.
- [`sentry-skill-scanner`](https://github.com/getsentry/skills/tree/main/plugins/sentry-skills/skills/skill-scanner) - Scan agent skills for security issues — prompt injection, exfiltration, and unsafe tool use.
- [`verifying-markdown-formatting`](resources/verifying-markdown-formatting/SKILL.md) - Verify headings, lists, links, code blocks, spacing, and style consistency in Markdown files.
- [`fixing-broken-links`](resources/fixing-broken-links/SKILL.md) - Crawl all URLs in a file, test each for HTTP 200, and fix or replace any broken links.
- [HOL Guard](https://github.com/hashgraph-online/hol-guard) - Security harness that intercepts tool calls in AI coding agents before files change or network is contacted.
- [`penthera`](https://github.com/danoszz/penthera/tree/main/skills/penthera) - Security scanner for web apps covering TLS, headers, auth hardening, secret scanning, IDOR/OAuth, and injection probes, with OWASP-mapped findings and SARIF output. Runs as a Cursor skill or CLI for authorized testing only.
- [review-pro](https://github.com/tufantunc/review-pro) - Tiered code review: triage selects the relevant specialists, they run in parallel, synthesis returns one verdict.
- [`jev-perspective-video-safety-gate-mcp`](https://github.com/ldc861117/jev-perspective-video-safety-gate-mcp) - Drop-in MCP safety & toxicity gate replacing Google Perspective API (sunsetting Dec 31, 2026) with Cursor zero-key MCP config, 3-second zero-dependency Python 3 smoke CLI ([v1.0.0](https://github.com/ldc861117/jev-perspective-video-safety-gate-mcp/releases/tag/v1.0.0)), and [Glama v1.0.0](https://glama.ai/mcp/servers/@ldc861117/jev-perspective-video-safety-gate-mcp) / [n8n #26394](https://n8n.io/workflows/26394) compliance ecosystem.

### Dependencies

- [`updating-npm-package`](resources/updating-npm-package/SKILL.md) - Safely update an npm package: check npmjs.com for the latest version, read release notes, auto-apply minor updates, and for major updates find the migration guide and produce a detailed validation report.
- [`dependabot-triage`](https://github.com/akshayrao14/git-practices/tree/main/skills/dependabot-triage) - Defensive Dependabot triage for JS/TS repos (npm, pnpm, yarn, bun) — picks the *minimal* patched version that supersets every CVE in the cluster, maps every import site into Public/API · Client-Bundle · Internal/Dev exposure buckets, enforces npm↔pnpm lockfile parity before opening the PR, and scrapes the changelog for `BREAKING` / `DEPRECATED` / `MIGRATION` keywords with a safety interlock. Standard and Fast-Track modes. Cross-agent (Cursor, Claude Code, Codex CLI).

### Frontend & UI

- [`anti-ui-slop`](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) - Stop generic UI in Cursor with a product-specific design contract, required loading/empty/error states, and a hard finish gate. Install with `npx skills add https://uizze.com --skill anti-ui-slop`; optional authenticated MCP tools find_ui_references and find_ui_materials provide UI evidence from 800,000+ real web and iOS screens.
- [`using-ui-stack`](resources/using-ui-stack/SKILL.md) - Enforce a design system (8px grid, color tokens, typography, dark mode, 5-state interactions) on every AI-generated component.
- [`converting-css-to-tailwind`](resources/converting-css-to-tailwind/SKILL.md) - Convert plain CSS stylesheets to Tailwind utility classes — selectors, media queries, pseudo-classes, animations, and arbitrary values.
- [`converting-css-modules-to-tailwind`](resources/converting-css-modules-to-tailwind/SKILL.md) - Migrate CSS Modules to Tailwind — handles `styles.xxx` removal, `composes`, conditional classNames, SCSS features, and cleanup.
- [`anthropic-frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) - Generate polished, production-ready frontend UI with consistent styling and responsive layouts.
- [`shadcn-ui`](https://ui.shadcn.com/docs/skills) - Managing shadcn components — adding, searching, debugging, styling, and composing UI.
- [`vercel-react-best-practices`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices) - 40+ rules for React/Next.js performance including eliminating request waterfalls and bundle optimization.
- [`vercel-web-design-guidelines`](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) - UI code auditing for accessibility, UX, and performance compliance.
- [`vercel-react-view-transitions`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-view-transitions) - Implement the View Transitions API in React/Next.js for smooth page and component animations.
- [`vercel-composition-patterns`](https://github.com/vercel-labs/agent-skills/tree/main/skills/composition-patterns) - Component composition, code splitting, and server/client boundary patterns for Next.js.
- [`react-native-patterns`](resources/react-native-patterns/SKILL.md) - Build mobile apps with React Native and Expo — navigation, platform-specific code, performance, and native modules.
- [`honest-dataviz`](https://github.com/dylnbaker15/Claude-Skills-For-Business-Intelligence/tree/main/honest-dataviz) - Decide whether it should be a chart at all, then fix form, colour and type so the result reads at a glance, survives a colour-blind reviewer, and implies no more certainty than the data has.
- [`bklit-ui`](https://github.com/bklit/bklit-ui/tree/main/skills) - Four skills for Bklit UI, open-source animated chart components for React and React Native installed from the `@bklit` shadcn registry: install, compose and theme charts, style them from plain-language descriptions, migrate from Recharts, shadcn/ui charts or TanStack Charts, and name chart parts. Install with `npx skills add bklit/bklit-ui`.
- [`stringers`](https://github.com/komako-workshop/stringers) - Open-source mobile UI & indie app builder skill with 300+ curated UI design systems (`DESIGN.md`), 100 on-device 60fps SwiftUI and Expo animations with source code, 166 real iPhone onboarding/paywall flows, and a 26-rule offline App Store rejection preflight scanner. Install with `npx skills add komako-workshop/stringers`.

### Planning & Architecture

- [`mattpocock-prd-to-issues`](https://github.com/mattpocock/skills/tree/main/prd-to-issues) - Convert a product requirements doc into a set of well-scoped GitHub issues.
- [`mattpocock-improve-architecture`](https://github.com/mattpocock/skills/tree/main/improve-codebase-architecture) - Analyze a codebase and propose concrete architecture improvements.
- [`mattpocock-grill-me`](https://github.com/mattpocock/skills/tree/main/grill-me) - Challenge assumptions and push back on ideas before committing to an approach.
- [`anthropic-mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) - Build Model Context Protocol servers from scratch with tool definitions and transport setup.
- [`architecture-decision-records`](resources/architecture-decision-records/SKILL.md) - Document technical decisions as ADRs with context, options considered, and rationale.
- [`database-design`](resources/database-design/SKILL.md) - Design database schemas — tables, relationships, indexes, constraints, and ORM setup.
- [`@hanv89/azure-arch-skill`](https://github.com/hanv89/azure-icons-for-architecture-diagrams) - Draw Microsoft Azure and Microsoft Fabric architecture diagrams in PlantUML with `<img:URL>` references to 840 first-party-MIT icons; per-vendor `INDEX.md` lets the agent grep by name/tag instead of guessing filenames. Install: `npx @hanv89/azure-arch-skill@latest install --agent=cursor` (per-project install into `<cwd>/.cursor/rules/`).
- [software-product-discovery](https://github.com/zhyyhz7785/software-product-discovery/tree/main/skills/software-product-discovery) - Web-search competitors, score them, and decide what to build before writing implementation code.
- [`archify`](https://github.com/tt-a1i/archify) - Interactive diagramming skill (Apache-2.0) for Cursor, Claude Code, Codex, and Devin: 10 validated self-contained HTML diagram types, offline Direct Edit, 8 presets (incl. hand-drawn), `.excalidraw`/`.pptx` export, 8-language Code Analysis, and `archify-action` PR drift guard.
- [Wondel.ai Skills](https://github.com/wondelai/skills) - 67 skills that apply methods from well-known business, design and engineering books to your own product, from product discovery and pricing to interface reviews, refactoring and system design.

### Documentation

- [`adding-api-docs`](resources/adding-api-docs/SKILL.md) - Generate OpenAPI/Swagger documentation with interactive docs UI.
- [`anthropic-doc-coauthoring`](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) - Structured workflow for co-authoring technical documentation with an AI agent.
- [`anthropic-docx`](https://github.com/anthropics/skills/tree/main/skills/docx) - Generate Word documents (DOCX) programmatically with formatting, tables, and images.
- [`anthropic-pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) - Generate PDF documents with layouts, charts, and structured content.
- [`anthropic-pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) - Create PowerPoint presentations with slides, layouts, and visual content.
- [`anthropic-xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) - Build Excel spreadsheets with formulas, charts, and data formatting.
- [`ste-lite`](https://github.com/dtnghla/ste-lite) - Apply ASD-STE100 Simplified Technical English to agent replies, with examples and a checker script.

- [`humanpen-skill`](https://github.com/humanpen/humanpen-skill) - Agent skill for document translation, citation conversion, condensation, and rewriting through the credit-based HumanPen API.

### Utilities

- [`exporting-to-png`](resources/exporting-to-png/SKILL.md) - Export code snippets, diagrams, terminal output, or UI components to PNG images via headless browser or CLI tools.
- [`generating-images`](resources/generating-images/SKILL.md) - Generate or edit images (icons, logos, blog heroes, OG images, illustrations, mockups) using OpenAI `gpt-image-2`. Supports text-to-image, image-to-image, masked inpainting, and parallel batch jobs.
- [`kudosity-messaging`](https://github.com/kudosity/skills) - Send SMS, MMS, WhatsApp and RCS from your agent via the Kudosity platform — 8 skills covering message sends, contact lists, delivery webhooks and credential setup.
- [`prompt-engineering`](resources/prompt-engineering/SKILL.md) - Write effective LLM prompts — system prompts, few-shot examples, chain-of-thought, and structured output.
- [`gop`](https://github.com/DeAI1227/God-Of-Prompt/tree/main/skills/gop) - Turn rough requirements into six-part XML system prompts, then execute them immediately.
- [`seo-auditing`](resources/seo-auditing/SKILL.md) - Audit technical SEO — meta tags, structured data, Open Graph, sitemaps, and Core Web Vitals.
- [`seo-analysis`](https://github.com/nowork-studio/toprank/blob/main/seo/seo-analysis/SKILL.md) - Full SEO audit using Search Console, URL inspection, PageSpeed, technical crawling, metadata checks, schema review, and a prioritized 30-day action plan.
- [`writing-copy`](resources/writing-copy/SKILL.md) - Write marketing copy for landing pages, CTAs, emails, microcopy, and product descriptions.
- [`concise`](https://github.com/Cpp1022/concise) - Chinese-first concise mode skill. Compresses Cursor agent replies on two layers (expression + content) with auto-relax for safety, multi-step, and parameter-heavy cases. Works across Cursor, Claude Code, and Codex CLI.
- [`orkas-video-router`](https://github.com/Orkas-AI/Orkas-VideoStudio/tree/main/packages/skills/video-router) - Route video briefs to composition, editing, generation, or end-to-end assembly with the MIT-licensed OrkasVideoStudio toolkit.
- [`last30days`](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md) - Research any topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web from the last 30 days, ranked by real engagement, and get one cited brief. Install with `npx skills add mvanhorn/last30days-skill -g -a cursor`.
- [`hyperframes`](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes) - Make, edit and render videos from Cursor: the agent writes the video as HTML, CSS and GSAP animation, and the open-source (Apache 2.0) HyperFrames CLI renders it to MP4. Install with `npx skills add heygen-com/hyperframes -a cursor`.
- [`firecrawl`](https://github.com/firecrawl/skills) - Search the web, scrape pages to Markdown or JSON, parse PDFs and documents, crawl and map sites, and click or fill forms on dynamic pages through the Firecrawl CLI. Includes skills for adding the Firecrawl API to app code and workflows such as deep research and SEO audits. Install: `npx skills add firecrawl/skills`.
- [`deja-search`](https://github.com/vshulcz/deja-vu/blob/main/skills/deja-search/SKILL.md) - Search the coding sessions already on your disk — Cursor, Claude Code, Codex and 20 more agents — for the fix, decision or command from an earlier session before re-deriving it; needs the `deja` binary.
- [`free-llm-apis`](https://www.skills.sh/mnfst/awesome-free-llm-apis/free-llm-apis) - Select an LLM provider with a permanent free tier for text inference and configure the API key.

## Plugins

Official Cursor marketplace plugins with bundled skills. Install via **Cursor Settings > Plugins**.

- [Figma](https://cursor.com/cn/marketplace/figma) - (`generate-design`, `code-connect-components` + 5 more) Design-to-code and design system management.
- [Linear](https://cursor.com/cn/marketplace/linear) - Issues, projects, documents, and sprints via MCP.
- [Slack](https://cursor.com/cn/marketplace/slack) - Channel search, messaging, and Slack actions via MCP.
- [Datadog](https://cursor.com/cn/marketplace/datadog) - (`datadog-mcp-setup`) Query logs, metrics, traces, and dashboards.
- [Stripe](https://cursor.com/cn/marketplace/stripe) - (`stripe-best-practices`, `upgrade-stripe`) Payment integration and SDK migration.
- [Firebase](https://cursor.com/cn/marketplace/firebase) - (`firebase-ai-logic`, `firebase-auth-basics` + 9 more) Backend, auth, and AI infrastructure.
- [Shopify](https://cursor.com/cn/marketplace/shopify) - (`shopify-admin`, `shopify-custom-data` + 14 more) GraphQL, Liquid, and extensions.
- [dbt Labs](https://cursor.com/cn/marketplace/dbt-labs) - (`adding-dbt-unit-test`, `building-dbt-semantic-layer` + 7 more) Data modeling and analytics engineering.
- [Sentry](https://cursor.com/cn/marketplace/sentry) - (`sentry-code-review`, `sentry-browser-sdk` + 26 more) Error tracking and SDK integration.
- [Vercel](https://cursor.com/cn/marketplace/vercel) - (`ai-architect`, `deployment-expert`, `performance-optimizer` + 25 more) Deploy and optimize web apps.
- [Svelte](https://cursor.com/cn/marketplace/svelte) - (`svelte-file-editor`, `svelte-code-writer` + 2 more) Svelte 5 development and validation.
- [Elastic](https://cursor.com/cn/marketplace/elastic) - (`cloud-create-project`, `cloud-manage-project` + 31 more) Elasticsearch and Observability.
- [Postman](https://cursor.com/cn/marketplace/postman) - (`api-readiness-analyzer`, `postman-routing` + 11 more) API lifecycle management.
- [Sanity](https://cursor.com/cn/marketplace/sanity) - (`content-modeling-best-practices`, `seo-aeo-best-practices` + 6 more) CMS and content workflows.
- [Langfuse](https://cursor.com/cn/marketplace/langfuse) - (`langfuse`) LLM tracing, prompt management, and evaluation.
- [CockroachDB](https://cursor.com/cn/marketplace/cockroachdb) - (`cockroachdb-sql-patterns`, `cockroachdb-app-patterns` + 2 more) Distributed DB management.
- [Encore](https://cursor.com/cn/marketplace/encore) - (`add-infrastructure`, `create-service` + 20 more) TypeScript/Go backends with auto infrastructure.
- [AWS Amplify](https://cursor.com/cn/marketplace/aws-amplify) - (`amplify-workflow`) Full-stack apps with auth, data, and storage.
- [AWS Serverless](https://cursor.com/cn/marketplace/aws-serverless) - (`aws-lambda`, `api-gateway` + 2 more) Serverless application lifecycle.
- [Pendo](https://cursor.com/cn/marketplace/pendo) - (`account-health`, `feature-adoption` + 2 more) Product analytics and session replays.
- [GitLab](https://cursor.com/cn/marketplace/gitlab) - (`gitlab-ci-author`, `backlog-health` + 7 more) Issues, MRs, and CI/CD pipelines.
- [Sourcegraph](https://cursor.com/cn/marketplace/sourcegraph) - (`searching-sourcegraph`, `sourcegraph-deepsearch`) Code search across repos.
- [Miro](https://cursor.com/cn/marketplace/miro) - (`miro-mcp`, `diagram` + 4 more) Board context, diagrams, and code generation.
- [Cloudinary](https://cursor.com/cn/marketplace/cloudinary) - (`cloudinary-docs`, `cloudinary-transformations`) Media management and optimization.
- [Appwrite](https://cursor.com/cn/marketplace/appwrite) - (`appwrite-cli`, `appwrite-web` + 8 more) BaaS with database, auth, and storage.
- [ClickUp](https://cursor.com/cn/marketplace/clickup) - Task management, time tracking, and collaboration via MCP.
- [Box](https://cursor.com/cn/marketplace/box) - (`box`) Content management, AI Q&A, and extraction.
- [Chargebee](https://cursor.com/cn/marketplace/chargebee) - (`chargebee-integration`) Billing operations and webhook handling.
- [Circle](https://cursor.com/cn/marketplace/circle) - (`bridge-stablecoin`, `use-circle-wallets` + 7 more) Stablecoin payments and smart contracts.
- [Runlayer](https://cursor.com/cn/marketplace/runlayer) - (`mcp-builder`, `mcp-security-audit`, `plugin-builder`) MCP security and governance.
- [Superpowers](https://cursor.com/cn/marketplace/superpowers) - (`code-reviewer`, `brainstorming` + 13 more) TDD, debugging, and collaboration.
- [Omni](https://cursor.com/cn/marketplace/omni) - (`omni-content-builder`, `omni-ai-optimizer` + 9 more) Analytics and dashboard creation.
- [Braintrust](https://cursor.com/cn/marketplace/braintrust) - AI evaluation, experiments, and evaluation logs via MCP.
- [Parallel](https://cursor.com/cn/marketplace/parallel) - (`parallel-web-search`, `parallel-deep-research` + 2 more) Web search and data enrichment.
- [Tavily](https://cursor.com/cn/marketplace/tavily) - (`tavily-cli`, `tavily-extract` + 4 more) Web search, crawling, and deep research.
- [Astronomer](https://cursor.com/cn/marketplace/astronomer) - (`airflow`, `airflow-plugins` + 19 more) Data engineering and Airflow integration.
- [Meta Reality Labs](https://cursor.com/cn/marketplace/meta-reality-labs) - (`hz-immersive-designer`, `hz-new-project-creation` + 11 more) Quest and Horizon OS development.
- [Plain](https://cursor.com/cn/marketplace/plain) - Support threads, customer management, and help center articles.
- [Turbopuffer](https://cursor.com/cn/marketplace/turbopuffer) - Vector and full-text search database integration.
- [Superpower Builder](https://github.com/redhuntlabs/superpower-builder) - Interview-driven meta-builder that turns recurring tasks into reusable `SKILL.md` files, routed by kind (workflow, discipline, content, subagent) with baseline-vs-with-skill pressure-testing on each generated skill. Ships 25 bundled superpowers covering dev (TDD, plan/execute) and non-dev (research, writing, decisions) work. Installs via Cursor plugin descriptor (`.cursor-plugin/plugin.json`).
- [ClickHouse Loom](https://cursor.com/marketplace/clickhouse-loom) - (`loom`, `loom-code` + 2 more) Shared memory linked to code, a code index and document search from a self-hosted server via MCP.

## Cursor Resources

### Cursor Rules

Cursor Rules (`.cursorrules` / `.cursor/rules/`) are complementary to skills — rules are always-on conventions, skills are on-demand workflows.

- [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - The most comprehensive collection of `.cursorrules` files, categorized by framework and language.
- [sanjeed5/awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc) - Curated `.mdc` format rules with a generator tool.
- [tugkanboz/awesome-cursorrules](https://github.com/tugkanboz/awesome-cursorrules) - Showcases modern Cursor Rules system with MDC format.

### Learning

- [Cursor Skills Documentation](https://docs.cursor.com/agent/skills) - Official docs on creating and using skills.
- [Cursor Marketplace](https://cursor.com/marketplace) - Browse and install official plugins with bundled skills.
- [Agent Skills Specification](https://agentskills.io) - The open standard for defining agent capabilities.
- [Deep Dive SKILL.md](https://abvijaykumar.medium.com/deep-dive-skill-md-part-1-2-09fc9a536996) - In-depth walkthrough of the SKILL.md format.

### Directories

- [cursor-skills GitHub Topic](https://github.com/topics/cursor-skills) - Browse community repos tagged with cursor-skills.
- [skills.sh](https://skills.sh/) - Leaderboard and directory for popular skill repositories.
- [AgentDepot.dev](https://agentdepot.dev/) - Open-source explorer for agents, skills, and rules.
- [CursorDirectory](https://cursor.directory/) - Community directory for Cursor rules and configurations.
- [awesome-agentic-ai](https://github.com/adriannoes/awesome-agentic-ai) - Learning hub of Cursor, Claude Code, and Codex skills, prompts, notebooks, and papers.
- [Awesome Web Scraping Skills](https://github.com/The-Web-Scraping-Insider/awesome-web-scraping-skills) - Curated list of Agent Skills for web scraping, crawling and browser automation.

### Tools

- [npx skills](https://github.com/vercel-labs/skills) - CLI to search, install, and manage skills.
- [Routed](https://github.com/bshea-1/Routed) - Universal local router for Agent Skills across Cursor, Claude Code, Antigravity, and MCP with zero-token sub-20ms hybrid matching.
- [PostHog/context-mill](https://github.com/PostHog/context-mill) - Assemble context for AI agents into Agent Skills-compliant packages.
- [Anthropic Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Official skill for drafting, testing, and optimizing custom SKILL.md files.
- [Skills Config Manager](https://github.com/zhyyhz7785/skills-config-manager) - Local-first library and ledger for Cursor skills and rules; the library is not in effect until you deploy.

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

If you know of a great Cursor skill that isn't listed here, please open a PR. Include:
- A link to the skill or repository
- A brief description of what it does
- Which category it belongs to
