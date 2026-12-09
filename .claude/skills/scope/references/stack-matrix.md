# Stack Matrix: The 12 Infrastructure Layers, Tiers, and Build Standards

## Contents
1. The 12 Infrastructure Layers
2. Project Tiers & Right-Sizing Matrix
3. Layer Decision Table Template
4. Build Standards by Layer
5. Layer → Skill / Tool Map

---

## 1. The 12 Infrastructure Layers
Every production-grade project evaluates all 12 layers. Each layer must be explicitly marked **Required**, **Lite**, or **Deferred** (accompanied by an architectural rationale and a measurable revisit trigger).

| # | Layer | Core Question |
|---|---|---|
| 1 | **Frontend** | What does the user see, interact with, and navigate? |
| 2 | **APIs & Backend Logic** | What are the business contracts, validation rules, and pipelines? |
| 3 | **Database & Storage** | Where does state persist; how is data migrated and backed up? |
| 4 | **Auth & Permissions** | Who is accessing the system, and what actions are authorized? |
| 5 | **Hosting & Deployment** | Where does the system run, and how is it delivered? |
| 6 | **Cloud & Compute** | What compute resources are needed, and what are their cost limits? |
| 7 | **CI/CD & Version Control** | How is code verified, integrated, tested, and rolled back? |
| 8 | **Security & RLS** | How are secrets, data tenants, and boundaries guarded? |
| 9 | **Rate Limiting** | How are public resources shielded from abuse or volumetric spikes? |
| 10 | **Caching & CDN** | What assets and read paths can be accelerated or cached? |
| 11 | **Load Balancing & Scaling** | How does the architecture respond when concurrent traffic grows? |
| 12 | **Error Tracking & Observability** | How are failures detected, diagnosed, and alerted in real time? |

---

## 2. Project Tiers & Right-Sizing Matrix
- **T0 Prototype:** Proof-of-concept, demo, single user, ephemeral or non-critical data.
- **T1 Production:** Active users, business data, strict requirements for reliability and security.
- **T2 Scale:** High concurrency, distributed load, stringent SLA/compliance constraints.

| Layer | T0 (Prototype) | T1 (Production) | T2 (Scale) |
|---|---|---|---|
| **1. Frontend** | Required (Functional) | + Accessibility (WCAG), states, responsiveness | + Performance budgets, micro-frontends |
| **2. APIs & Backend** | Required | + Schema validation, typed error shapes | + Idempotency keys, distributed queues |
| **3. Database & Storage** | Required (Local/SQLite OK) | Managed DB, versioned migrations, backups | + Read replicas, automated failover |
| **4. Auth & Permissions** | Lite (or none if internal) | Required (Role-based access, JWT/session) | + Multi-factor auth (MFA), audit trails |
| **5. Hosting & Deployment** | Local / Preview OK | Required (Staging + Prod environments) | + Multi-region active-active, zero-downtime |
| **6. Cloud & Compute** | Deferred | Required (Right-sized instances, cost caps) | + Autoscaling policies, anomaly alerting |
| **7. CI/CD & Version Control** | Git Required, CI Lite | Automated test/build gates on merge | + Staged canary releases, auto-rollback |
| **8. Security & RLS** | Secrets ignored, basic hygiene | RLS enabled, least privilege, dependency audits | + Threat modeling, penetration testing |
| **9. Rate Limiting** | Deferred | Required on public & compute-heavy routes | + Distributed token-bucket, bot challenge |
| **10. Caching & CDN** | Deferred | Lite (CDN for hashed static assets) | + Multi-tier caching, fine-grained invalidation |
| **11. Load Balancing & Scaling**| Deferred | Lite (Platform-managed scaling) | Required (Reverse proxy, connection pooling) |
| **12. Error Tracking & Logs** | Lite (Structured logs + `progress.md`) | Error tracking tool + human-routed alerts | + SLOs, distributed tracing, runbooks |

**Deferral Rule:** Any Deferred layer must include a concrete revisit trigger (e.g., *"Rate Limiting deferred until public launch or > 500 requests/min"*).

---

## 3. Layer Decision Table Template
Copy this table into `findings.md` during Subphase 1A (Specification):

```markdown
| Layer | Status (Required / Lite / Deferred) | Selected Tech | Rationale | Revisit Trigger |
|---|---|---|---|---|
| 1 Frontend | | | | |
| 2 APIs & Backend | | | | |
| 3 Database & Storage | | | | |
| 4 Auth & Permissions | | | | |
| 5 Hosting & Deployment | | | | |
| 6 Cloud & Compute | | | | |
| 7 CI/CD & Version Control | | | | |
| 8 Security & RLS | | | | |
| 9 Rate Limiting | | | | |
| 10 Caching & CDN | | | | |
| 11 Load Balancing & Scaling | | | | |
| 12 Error Tracking & Logs | | | | |
```

---

## 4. Build Standards by Layer
- **Frontend:** Implement 5 UI states (loading, empty, success, error, partial failure). Ensure full keyboard navigation, visible `:focus-visible` styling, and zero secrets leaked in client bundles. Visual tokens must strictly derive from `DESIGN.md`. For native desktop or mobile shells (e.g., Tauri, Electron, native mobile), verify UI states, multi-monitor/DPI scaling, overlays/window affinity, and real IPC in the **compiled native window/emulator** rather than a browser-only dev-server mock.
- **APIs & Backend:** Validate all input boundaries with schemas (e.g. Zod, Pydantic). Provide consistent error payloads with machine-readable error codes. Ensure mutating operations are idempotent. Compute prices, discounts, taxes, and entitlements strictly server-side (never trust client-submitted totals; verify one-time/credit purchases idempotently against server-confirmed checkout session IDs so 100%-discount `$0` orders without payment rows still grant accurately). For inbound webhooks, verify cryptographic signatures, deduplicate event IDs, and check state-transition deltas (e.g., previous-field values) so downstream updates do not trigger infinite loops. When sending outbound email, verify SPF/DKIM/DMARC, enforce bounce/complaint suppression lists, cap per-recipient hourly sends, and isolate auth/OTP streams from app/broadcast traffic so throttling never blocks login. When runtime AI/agents are in scope, follow `references/ai-and-agents.md`.
- **Database & Storage:** Apply all schema changes via ordered, reversible migrations. Use **Expand-and-Contract** for T1+ live schema changes (add nullable columns/dual-write first; drop, rename, or repurpose active columns only in a later deploy after no code reads the old shape) so previous app binaries survive rollback. Index foreign keys and queried attributes. Never store durable state (local SQLite, uploads) on ephemeral container filesystems or rely on auto-expiring free/trial databases or memory-only caches for T1+ data. Verify automated database backups and practice at least one restore (T1+).
- **Auth & Permissions:** Use standardized, vetted auth providers. Enforce authorization checks on the server for every protected route and derive caller identity exclusively from verified server sessions—never trust client claims or allow self-role elevation (mass-assignment protection). Enforce `Block > Allow` precedence on sign-in allowlists and return identical anti-enumeration responses on login, password-reset, and allowlist errors. Prefer `HttpOnly`, `Secure`, `SameSite` cookies over script-writable browser storage (preventing Safari ITP ~7-day eviction), retry the first authenticated request once after mobile/PWA sleep wake-up so short-lived tokens can refresh silently, pin auth SDK versions explicitly, and confirm OAuth apps exit provider "Testing mode" caps before production.
- **Security & RLS:** Implement Row-Level Security (RLS) on all user-owned records with default-deny policies, and enforce **field-level projection** so shared/public responses strip private columns. Ensure database views execute with `security_invoker`. Configure HTTP security headers per `references/caching-and-scaling.md` (Section 5). Run dependency audit scans prior to deployment. Any open **Critical** security finding blocks Gate 2; any waived lower-severity finding requires an explicit **Accepted Risk** rationale recorded in `architecture/decisions.md`.
- **Rate Limiting:** Protect public authentication, AI inference, and search endpoints. Return HTTP 429 with `Retry-After` headers. Roll out in dry-run/logging mode before enforcing.
- **Caching & CDN:** Leverage immutable caching for content-hashed assets (`max-age=31536000`). Never cache authenticated API endpoints or private user sessions in shared/public caches.
- **Hosting & CI/CD:** Follow the Deploy Rule (`references/skills-and-safety.md`, Section 1): deploy only committed code, through Git (the platform's Git integration or CI) or the platform's own CLI with the user's approval. Before any CLI deploy: `git status` is clean, ignore files (`.gitignore` and the platform's ignore file) are verified to exclude secrets, and staging or preview comes first. Never use tools that upload a local folder or file contents as tool arguments (for example `deploy-to-vercel`, `cloud-run/deploy-local-folder`, or inline MCP file deploys). Maintain strict separation between dev, staging, and production credentials. Maintain one canonical `check` command shared by local hooks (`check:fast`) and required CI (`check`), pin third-party CI Actions by 40-character commit SHA with `permissions: contents: read`, and classify CI failures (`code defect | transient (max 1 rerun) | env/secret | stale SHA`—never rerun flaky checks until green or treat empty/cancelled check runs as passing). Verify rollback validity against the **post-deploy** data/config state with numeric vs-baseline rollback criteria. Verify live platform ToS, commercial-use eligibility, and AI-training opt-out rules before selecting a free tier for production; confirm whether idle spin-down (cold starts, sleeping `robots.txt` blocks, missed webhooks/crons) or free-tier outbound network/SMTP port restrictions conflict with app requirements.
- **Scaling & Compute:** Set budget limits and instance ceilings, and explicitly verify each host's quota-exhaustion behavior—hard-cap service suspension (outage risk) vs. metered pay-as-you-go overages on bandwidth, builds, deploys, or compute (bill-shock risk). Configure health probes (`/healthz/live`, `/healthz/ready`, plus `/healthz/startup` for slow-booting services) and ensure graceful shutdown handling.
- **Observability:** Emit structured JSON logs with correlation IDs, timestamps, and error stacks (without secrets). Use metrics rather than log-parsing for timings and counts—histograms with `p50`/`p99` percentiles and bounded low-cardinality labels (never `userId`, raw URLs, or request IDs). Require minimum sample denominators on rate alerts to prevent low-traffic flapping, and deploy/test-fire symptom alerts with runbook links *before* release. Before Gate 2, verify at least one **live end-to-end negative-path failure** in the booted compiled/staging runtime—confirming real runtime failures surface in **both** the UI/CLI and the live on-disk/collector application log (synthetic unit tests on log writers alone do not count). When production bugs do not reproduce locally, compare against a **sibling control**, normalize by **demand-normalized ratios**, fix **both** the latent condition and trigger, and treat `"auto-recovered"` as unexplained rather than resolved.

---

## 5. Layer → Skill / Tool Map
Summary only. Install guardrails, conditions, and permission posture for every entry live in `references/skills-and-safety.md` (Sections 2–4).

| Layer | Recommended Skills & Tools |
|---|---|
| **1 Frontend** | `impeccable`, `frontend-design` or `design-taste-frontend` (`taste-skill`), `web-design-guidelines`, `vercel-react-best-practices`, `/browser` |
| **2 APIs & Backend** | `context7` MCP (live documentation lookup); `references/ai-and-agents.md` (conditional: runtime AI/agents) |
| **3, 4, 8 DB, Auth, Security** | `supabase` skill + Supabase MCP (when Supabase is chosen); `references/caching-and-scaling.md` (HTTP security headers) |
| **Payments (within 2 & 8)** | `stripe-best-practices` + Stripe MCP (when Stripe is chosen) |
| **5 Hosting & Deployment** | Platform Git integration; static/edge hosts (e.g. Cloudflare Pages/Workers, Netlify, Firebase Hosting, GitHub Pages) or one PaaS pack: Vercel, Render, Railway, or Fly.io |
| **6 Cloud & Compute** | Cloudflare (`wrangler`, `workers-best-practices`), GCP Cloud Run MCP, or Terraform MCP (T2) — see `references/skills-and-safety.md` |
| **7 CI/CD & Version Control** | Native git worktree tools; GitHub MCP (scoped, narrow toolsets) |
| **9 Rate Limiting** | One of `upstash-ratelimit-js` or `arcjet` (dry-run first) |
| **10 Caching & CDN** | `redis-best-practices` (if Redis); `references/caching-and-scaling.md` (incl. Next.js caching) |
| **11 Load Balancing & Scaling** | `references/caching-and-scaling.md` (probes, pooling, autoscaling) |
| **12 Observability** | `systematic-debugging` for root-cause diagnosis; Sentry/Datadog for prod |
| **All Layers** | `test-driven-development` (T1+), `verification-before-completion`, `requesting-code-review`, `references/review-and-quality.md`; `subagent-driven-development` (T2 / 3+ independent slices) |
