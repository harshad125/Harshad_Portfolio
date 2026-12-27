# Portfolio Architecture & Design

## Product and implementation
A single-page static portfolio served from the project root. Use semantic HTML, plain CSS and a small dependency-free JavaScript module. Keep content and interactive behavior browser-only: navigation, reveal states, case-study disclosure, active section indication and mailto contact. Do not add a backend, database, server-side rendering, external API calls, frameworks, bundlers or a contact form. Use a relative asset path for the supplied résumé PDF.

## Design direction
**Movement:** Dark editorial engineering portfolio with a quiet command-line / systems-diagram influence.

**Core principles:** (1) Make experience and craft the focus, not decorative technology clichés. (2) Create a legible, high-contrast reading rhythm across narrative sections. (3) Let systems concepts read like concise engineering case studies. (4) Keep motion purposeful, accessible and subordinate to content.

**Color philosophy:** Deep midnight navy/graphite (`#080D18`, `#0D1422`) gives the site a focused, workshop-like atmosphere. Electric blue (`#5B8CFF`) signals links and system flow; mint (`#78E4CD`) marks status and connective detail; warm ivory (`#F1F3F5`) makes long-form copy comfortable. Muted slate supports secondary text without losing contrast.

**Layout paradigm:** An asymmetrical editorial composition, not a centered card grid. Use a narrow persistent index rail / top bar, large left-aligned typography, a right-hand animated event-flow diagram, full-width section transitions, a vertical experience timeline and staggered wide project rows. Collapse these into a deliberate single-column narrative on mobile.

**Signature elements:** A custom HJ monogram with a tiny signal dot; fine graph-paper/grid texture with restrained orbiting nodes; numbered chapter markers and thin connector lines that echo event-driven architecture.

**Interaction philosophy:** Navigation behaves like a compact document index. Case study details disclose in place using native accessible controls. Links have unmistakable focus/hover states. No essential content appears only on hover; no hijacking scroll or cursor.

**Animation:** Brief, low-amplitude entrance fades/vertical shifts on first reveal; a slow moving signal along the hero flow paths; subtle hover translation on actionable elements. Respect `prefers-reduced-motion`, and retain fully readable static fallbacks. Avoid auto-playing media, continuous parallax and flashing effects.

**Typography:** Use a clean system sans-serif stack for body and headings, with a restrained monospace stack only for labels, metadata and code-like details. Establish hierarchy with a large responsive display headline, compact uppercase section metadata and short readable paragraph widths. Do not require remote font downloads.

**Brand essence:** A practical full-stack engineer who connects product-facing interfaces to resilient systems. Personality: thoughtful, pragmatic, curious.

**Brand voice:** Clear, specific and quietly confident; prioritize verbs, implementation details and evidence over superlatives. Example lines: “I build the connective tissue between products and the systems behind them.” “From live communication to dependable workflows, I turn complex requirements into usable software.”

**Wordmark:** A custom geometric H/J ligature in a rounded square, paired with a small live-signal dot; use the same mark as a text-safe monogram/favicon if no raster asset is needed.

**Signature brand color:** Electric blue `#5B8CFF`.

## Information architecture
1. Header: wordmark, accessible anchor navigation, résumé download.
2. Hero: identity, full-stack positioning, brief systems-focused introduction, contact and résumé actions, animated but static-safe event-flow visual.
3. Proof strip: confirmed strengths such as 2+ years from work dates and 1,000+ problems solved (avoid implying that the architecture concepts are built products).
4. About: concise developer approach and engineering interests.
5. Experience: reverse-chronological roles with résumé-grounded highlights.
6. Systems: four requested architecture concepts, each with goal, flow, patterns/reliability considerations and technologies; label them as concepts.
7. Toolkit and education/achievement.
8. Contact: email call-to-action and résumé download; no fake form or invented social URLs.
9. Footer: compact attribution and back-to-top.

## Architecture story guardrails
- Supplier order ingestion: scheduled supplier adapters, field mapping/normalization into a canonical order, queued async processing, idempotency/retries/dead-letter handling and Supabase persistence, coordinated through a Next.js application. Treat as a proposed design, not a claimed production integration.
- Activity logging: domain events, observer/publisher boundary, immutable structured records, adapters/repository, correlation IDs and pluggable sinks/filters; distinguish audit events from noisy diagnostics.
- Notifications: a central dispatcher with notification intent, channel strategy/adapter, provider factory or registry, recipient preferences, templates, retry/idempotency, in-app/email/push channels; no claim that this exact platform exists in production.
- Video learning: playlist/video model, FFmpeg-based transcoding into segmented streaming formats, object storage/CDN, Socket.IO rooms for live comments, persistent personal notes scoped to a user and video, and graceful offline/slow-network behavior. Clearly identify as an architecture concept.

## Runtime and validation
Serve files from project root on the declared preview port with Python's standard HTTP server. Provide root-level `/manus-routes.json` with `/` before starting/validating the preview. For a publishable static package, `build.sh` copies the site, route manifest and assets into `dist/` without adding a dependency. Validate assets and links with HTTP and inspect automatic source diagnostics. Keep all visitor-facing links relative except `mailto:`.
