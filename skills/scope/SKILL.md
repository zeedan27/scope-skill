---
name: scope
description: Runs the S.C.O.P.E. framework (Specification, Connections, Organization, Polish, Execution) to build and evolve deterministic, production-grade web, desktop, mobile, CLI, full-stack systems, and automations through gated phases and post-launch delta cycles. Use at the start of any new project or vibecoding session, when adding features, fixing bugs, or refining UI/performance on an existing S.C.O.P.E. repo, when transitioning between phases, when choosing a tech stack across the 12 infrastructure layers, when vetting skills/MCP tools, and before any production deployment.
---

# S.C.O.P.E. Framework (System Pilot)

This skill provides the end-to-end engineering protocol. Short, always-on rules live in the project's root `AGENTS.md` (the Constitution). If missing, generate it during Phase 0 from `templates/AGENTS.template.md`.

At the entry of **every** phase and subphase (`1A`, `1B`, `2`–`5`), call `read_file` on that step's required `SKILL.md` and reference files **in full** (continue bounded reads if truncated; if missing or unreadable, stop and report the exact path—never improvise) **before** writing its detailed plan, designing UI, or exiting plan mode:
- Always read `references/skills-and-safety.md` and `references/stack-matrix.md` during Phase 0 and Subphase 1A; read `references/spec-and-convergence.md` during Phase 0 (brownfield), Subphase 1A, and Phase 3; read `references/review-and-quality.md` during Phase 3, Track B, and Phase 5.
- `references/stack-matrix.md`: The 12-layer stack, tier definitions (T0/T1/T2), and layer build standards.
- `references/spec-and-convergence.md`: Optional pre-spec viability triage, ambiguity taxonomy & `[NEEDS CLARIFICATION]` rules, spec-quality checks, observable contract semantics, Consistency & Convergence Audits, and Phase 0 brownfield `Sample-and-Expand` spec mining.
- `references/review-and-quality.md`: Adversarial read-only review loop, Guard the Bar & Ratchet-Ceiling checks, lockfile/source-first grounding, seam-first testing, Sequential-Undo UI trace, Chesterton's Fence, UIA + **Co-Pilot Live Verification**, and `Local Checks` vs. `Target Acceptance`.
- `references/skills-and-safety.md`: Built-in commands, skill & MCP inventory, platform packs, skill count rule, static MCP drift & zero-width/poisoned-config vetting, and permission posture.
- `references/config-templates.md`: Settings, `config-protection` + `typecheck-at-stop` hooks, MCP configs, git secret scanning, and UI rule templates.
- `references/caching-and-scaling.md`: Cache-control, unkeyed header cache-poisoning, HTTP security & web perimeter hardening, Redis, probes, and autoscaling.
- `references/ai-and-agents.md`: Runtime AI/LLM guardrails, portable path containment, DNS-rebinding defense, spend caps, and baseline evals (conditional: AI features only).
- `references/recon.md`: Safe inspection of existing sites (authorization tiers, safety rules, cleanroom recreation).

## Operating Principles
1. **Work & Plan Phase-by-Phase (Read Skills → Plan Phase → Execute → Stop):** Never write a detailed multi-phase implementation plan upfront. Greenfield projects run Phases `0 → 5`; initialized S.C.O.P.E. repos enter via **Post-Launch Continuation (`Cycle N+1`)**. Phase 1 runs sequentially as **Subphase 1A** (functional, stack, and schema spec + confirmation) then **Subphase 1B** (UI design spec), culminating in Gate 1. At each phase or subphase entry:
   - Check required skills, ask to install missing ones from `references/skills-and-safety.md`, and call `read_file` on their `SKILL.md` files first.
   - Write an elaborate plan for **only** the active step in `task_plan.md` using those loaded skills (in `/plan` mode, scope each handoff to one phase or `1A`/`1B` subphase).
   - Execute and verify that step (in multi-slice Phase 3, flush `task_plan.md`, `progress.md`, SOPs, and commit after **every** slice, pausing at `1–2`-slice batch checkpoints).
   - **Stop at the checkpoint/boundary**, present proof in `progress.md`, and wait for user approval before advancing. Start a fresh session at slice-batch or phase/cycle boundaries before context compacts, and isolate concurrent work on separate branches or worktrees.
2. **Deterministic Over Probabilistic**: LLMs reason probabilistically; business logic, schemas, and tests must be deterministic.
3. **Data-First**: Define schemas and contracts in `architecture/schemas.md` before writing executable code.
4. **Never Skip Gates or Phase Checkpoints**: Gate 1 (Phase 1), Phase 2–4 Checkpoints, and Gate 2 (Phase 5) require stopping and obtaining explicit user confirmation before advancing.
5. **No Hallucinated Business Logic or Silent Drift**: Never invent domain requirements or rewrite specs to excuse incomplete code. Ask bounded clarifying questions (`<= 5` per round), tag unresolved blockers inline as `[NEEDS CLARIFICATION: ...]`, and treat law docs—never ad-hoc code—as the source of intent.
6. **Self-Annealing**: On failure, diagnose both latent condition and trigger (using sibling controls and demand-normalized ratios when prod issues do not reproduce locally; `"auto-recovered"` is unexplained, not resolved), record `Symptom → Root Cause → Fix + Seam Regression Test → Prevention (SOP update)` in `progress.md` and the relevant SOP before moving forward. Three consecutive failures trigger the Three-Strike Breaker.

---

## Phase → Skill & Tool Map
- **Skills (`name` without `/`)** are `SKILL.md` files in `<skills>`, `.agents/skills/<name>/SKILL.md`, `.claude/skills/<name>/SKILL.md`, `~/.gemini/config/skills/<name>/SKILL.md`, or `~/.claude/skills/<name>/SKILL.md`. Activate them by calling `read_file` on their `SKILL.md`. If a required skill is not installed, **stop** and ask the user to install it using the command in `references/skills-and-safety.md` (Section 2).
- **Built-in Slash Commands (`/name` with `/`)** are runtime/UI commands (`/grill-me`, `/plan`, `/browser`, `/learn`, `/scope`, `/skills`, `/hooks`, `/mcp`).
- Keep at most 10 core skills and about 14 skills in total (built-in slash commands and MCP servers do not count). Every item below is inventoried, with its install command and guardrails, in `references/skills-and-safety.md`.

| Phase | Skills & Tools |
|---|---|
| **0. Init** | Inspect loaded `<skills>` & `<mcp_servers>` (or built-in `/skills`, `/hooks`, `/mcp`); read `references/skills-and-safety.md` |
| **1A. Functional Spec** | `/grill-me` (product, architecture & constraints discovery), `/plan`, `references/stack-matrix.md`, `references/spec-and-convergence.md`, `references/skills-and-safety.md`, `references/ai-and-agents.md` (if AI in scope); optional `last30days` (SaaS/product market signal) |
| **1B. Design Spec (UI)** | *(UI projects, after 1A locks)* Read Table 2c Design Skill Index (`references/skills-and-safety.md`), pick **1 Primary Visual-World Owner** per surface (+ optional specialist), read its `SKILL.md` in full; `/plan`; `/browser` (recon only, `references/recon.md`) |
| **2. Connections** | `context7` MCP (docs); platform MCPs (e.g. Supabase, Stripe) if selected; GitHub MCP (scoped) |
| **3. Organization** | `context7` (after lockfile/installed-source check); `references/spec-and-convergence.md` (Consistency & Convergence Audits); `references/review-and-quality.md` (Guard the Bar & adversarial review); read `supabase`, `stripe-best-practices` `SKILL.md` if in stack; `references/ai-and-agents.md` (if AI in scope); `test-driven-development` (red → green → refactor; skip T0 throwaways), `systematic-debugging` on errors, `verification-before-completion` & `requesting-code-review` on slices; conditional `subagent-driven-development` (T2 or 3+ independent slices) |
| **4. Polish** | Read chosen Primary Visual-World Owner's `SKILL.md` (real finish gate: e.g. `impeccable-finish-reviewer` + `impeccable-documenter`, `taste-skill` `copy-lint.mjs`/`consistency.mjs`/`gate.mjs`, or `awwwards`/`jury`), `web-design-guidelines`, and `vercel-react-best-practices` (React/Next) `SKILL.md`; `/browser` |
| **5. Execution** | Runtime-matched smoke tests (`/browser` on staging for web; compiled binary + **Co-Pilot Live Verification** for desktop/mobile/CLI/OS); `requesting-code-review` + `references/review-and-quality.md` pre-Gate 2 check; chosen platform pack; read-only infrastructure & observability MCPs; `/learn` to record session learnings |

### Skill-Skip Red Flags (STOP if you think this)
| Excuse | Reality |
|---|---|
| "User already gave colors/spec, so I'll design it myself" | Never bypass the Table 2c Primary Visual-World Owner. Read its `SKILL.md` first. |
| "I'll rationalize this SaaS dealer palette/font in `DESIGN.md`" | Never rubber-stamp a brief/energy mismatch (`"made for saas"` on a playful consumer app). Reject/re-deal, use `start.mjs brand`, or switch Primary Owner to `impeccable`. |
| "I grabbed an `impeccable` `seed:` string, so skip `serve-question`" | Never skip `impeccable`'s 7-world derivation and `serve-question` visual picker (or approved visual preview) on a new/replacement world. |
| "I'll design the UI / `DESIGN.md` alongside 1A discovery to save turns" | UI skills require locked product, surface, stack, and schema specs. Finish and confirm Subphase 1A first, then load UI skills in Subphase 1B. |
| "This task is simple / the skill is overkill" | Simple tasks drift fast. Check and read the phase's skills first. |
| "I remember how this skill works" | Skills evolve. Always call `read_file` on the current `SKILL.md`. |
| "I'll explore or write one quick file first" | Skills govern how you explore and plan. Check skills *before* acting. |
| "I'll plan all 5 phases now to save turns" | Upfront plans make later skills decorative. Plan one phase at a time. |
| "Slice unit tests pass, so Phase 3 is done / I'll adjust the spec to match code" | Passing slice tests don't prove full spec coverage. Run the append-only Convergence Audit (`references/spec-and-convergence.md`) before Phase 3 Checkpoint; never water down specs to match code. |
| "I'll finish all Phase 3 slices first and update `task_plan.md`/`progress.md` at the end" | Marathon runs trigger context compaction and stale docs. Flush `task_plan.md`, `progress.md`, and a commit after **every** slice, and pause every `1–2` slices so the user can continue or start a fresh chat. |
| "v1 shipped, so I'll patch bugs or add features ad-hoc without `/scope`" | Post-launch work routes through Continuation Tracks (Delta S.C.O.P.E., Fast-Path Anneal, or Refinement Loop) to protect `DESIGN.md`, `schemas.md`, and Gate 2. |
| "`impeccable detect` returned `[]` / tests pass, so Phase 4 is done" | Mechanical linters never judge visual ambition or copy voice. Run the Primary Owner's real finish gate (`impeccable-finish-reviewer` + `impeccable-documenter`, `taste-skill` `gate.mjs` + `copy-lint.mjs`, or `awwwards`/`jury`). |
| "My unit tests pass, so I'll review my own diff or disable a noisy lint/test check" | Agent-only `Suite` tests are circular, and self-review misses blind spots. Enforce **Guard the Bar** and dispatch a fresh read-only adversarial reviewer (`references/review-and-quality.md`). |
| "Playwright/Vite preview & logger unit tests pass, so this desktop/mobile/OS app passes Gate 2" | Mocked WebViews never test real IPC, native binaries, OS/hardware APIs, or live failure logging. Boot the compiled app, complete the **Co-Pilot Live Verification** checklist, and prove a live negative-path failure in UI + live logs (`references/review-and-quality.md`). |

---

## 🟢 Phase 0: Initialization (Mandatory Setup)

*Greenfield & Brownfield/Migration init — if `AGENTS.md` and `architecture/schemas.md` already exist on an initialized repo, skip Phase 0 and jump directly to **🔄 Post-Launch Continuation (`Cycle N+1`)**. If the user asks whether an unvalidated idea is worth building before committing to scaffolding, run the Optional Pre-Spec Viability Triage (`go` / `needs-clarification` / `kill`) in `references/spec-and-convergence.md` (Section 1) first.*

1. **Project Memory**: Create `task_plan.md` (phases, checklists), `findings.md` (research, constraints, Layer Decision Table, future-cycle Backlog), and `progress.md` (action log, test evidence). For existing non-S.C.O.P.E. repos or migrations:
   - Run the static untrusted-repo config preflight first (`references/spec-and-convergence.md`, Section 6), then inspect read-only via **Sample-and-Expand** (entry surfaces → 1 call-level down, tagging untouched modules `Deferred (unmined)`).
   - Reverse-populate `findings.md` (incumbent 12-layer state plus non-portable state: live DB data, user accounts, secrets, webhooks, DNS) and `architecture/schemas.md` (`WHEN → THEN` Requirements & `Invariants` verified against callers, anchored to `file:symbol`), and log undocumented legacy choices in `architecture/decisions.md` as `Reconstructed (pre-S.C.O.P.E.)` without overwriting `.git` or valid configs.
2. **Law Documents**: Initialize `architecture/schemas.md`, `architecture/decisions.md` (ADR log), and `architecture/maintenance.md`.
3. **Constitution**: Copy `templates/AGENTS.template.md` to project root as `AGENTS.md` (no frontmatter). If using Claude Code, symlink `CLAUDE.md` to `AGENTS.md`.
4. **Hygiene**: Initialize git (`git init`). Ensure `.gitignore` excludes `.env*` (except `.env.example`), `.tmp/`, `node_modules/`, and `.worktrees/`. Create `.env.example` with variable names only.
5. **Tooling Verification**: Read `references/skills-and-safety.md`. Check your loaded `<skills>` list and local skill directories (plus `/skills` and `/mcp`). If core or UI skills required for this project are missing, present their exact `npx skills add` commands from `references/skills-and-safety.md` and ask the user to approve installing them before planning.
6. **Hard Halt**: Do not write application code in `src/` or `tools/` until Gate 1 passes.

---

## 🏗️ Phase 1: S — Specification (Vision & Logic)

Specification runs in two sequential subphases: confirm **Subphase 1A** before starting **Subphase 1B** (skip **Subphase 1B** for headless backends, CLIs, and automations).

### Subphase 1A: Functional, Stack & Data Specification
1. **Functional Discovery (`/grill-me`)**: Read `references/spec-and-convergence.md` (Sections 1–3). Cover Core (North Star goal, integrations, source of truth, primary user actions/surfaces, delivery payload, behavioral "Do Not" rules) and Production (personas, roles/access, compliance, scale, budget, stack constraints), scanning the 6-category Ambiguity Taxonomy with bounded clarification rounds (`<= 5` targeted questions per round). For new SaaS or consumer product builds, offer optional `last30days` (`FROM_BROWSER=off`) to ground live user pain points and competitor gaps before locking scope. Encode confirmed answers in `findings.md` and mark unresolved blockers inline as `[NEEDS CLARIFICATION: ...]`. Defer visual/aesthetic questions to Subphase 1B.
2. **Tier, Layer & Skill Selection**:
   - Propose 2–3 Tier/stack options (T0/T1/T2) with tradeoffs and decide **SSR/SSG vs. SPA** upfront whenever public SEO, AI answer-engine discoverability, or social previews matter.
   - Record target runtime (`web`, `native desktop`, `mobile`, `CLI/daemon`) and any **sandbox-unreachable OS/hardware boundaries** requiring **Co-Pilot Live Verification**.
   - Fill the 12-Layer Decision Table in `findings.md` via `references/stack-matrix.md` (verifying host ToS/commercial eligibility, ephemeral-disk/sleep/expiring-DB limits, and hard-cap suspension vs. metered overage); read `references/ai-and-agents.md` if runtime AI/agents are in scope.
   - Classify surfaces (marketing, app UI, docs, or headless), brand energy, candidate Subphase 1B Primary Visual-World Owner from Table 2c (`references/skills-and-safety.md`, noting framework limits like Next.js static export), and Phase 2–5 Platform Packs.
3. **Data-First Modeling**: Define input/output payloads, DB entities/relations, RLS roles/permissions matrix, and API error/response contracts in `architecture/schemas.md` (right-size pure T0 static sites with no backend to static content/asset shapes only). For T1+ external, webhook, queue, CLI, and cross-service boundaries, also define observable contract semantics (authoritative owner/consumers, idempotency/retries/timeouts, ordering, and compatibility rollout) per `references/spec-and-convergence.md` (Section 3).
4. **Threat Modeling (T1+)**: Add a 1-page threat sketch in `findings.md` (critical assets, vectors, mitigations—including privilege escalation/self-role-upgrade, webhook replay/loop vectors, and prompt-injection/runaway-spend caps if AI is in scope).
5. **Phase 1A Checkpoint — Confirm Functional Spec**: Run the "Unit Tests for English" spec-quality check (`references/spec-and-convergence.md`, Section 2) to replace vague adjectives with measurable criteria and confirm zero unresolved `[NEEDS CLARIFICATION: ...]` blockers remain. Present `findings.md` and `architecture/schemas.md` and pause for user confirmation that scope, stack, and schemas are locked. Headless projects proceed to **Gate 1 Approval**; UI projects advance to **Subphase 1B**.

### Subphase 1B: Design & UI Specification (Conditional — UI Projects Only)
1. **Load Primary Visual-World Owner First (Never Solo or Blend)**: Never invent visual design or `DESIGN.md` solo—even when given colors, fonts, or references. Using Subphase 1A's locked surfaces and brand energy, consult Table 2c's Design Skill Index (`references/skills-and-safety.md`), assign **exactly 1 Primary Visual-World Owner per surface** (+ at most 1 Optional Specialist Add-on inheriting its palette/world), and call `read_file` on its `SKILL.md` in full. If missing, stop and ask to install via Table 2c.
2. **Design Brief & Optional Reconnaissance**: Ask a concise design batch for unresolved visual inputs (audience mood, brand/copy voice, existing logos/photos, aesthetic anti-patterns). For reference sites, follow `references/recon.md` authorization tiers and inspect via `/browser` without verbatim copying.
3. **Visual Vibe Gate & Skill-Driven Specification**: Grounded in Subphase 1A's locked routes and `architecture/schemas.md`, run the Primary Owner's full workflow (`references/skills-and-safety.md`, Section 2c).
   - Reject/re-deal any palette or font contradicting the brief (or switch owner / pass `impeccable` colors via `start.mjs brand`).
   - When `impeccable` owns a new/replacement world, complete `new-work-world.md` (`7` cultural worlds → `concept-seed` → `serve-question` visual picker; never grab only a `seed:` string).
   - Require user approval of an **actual visual preview** (HTML sketch, comp, or rendered palette/hero preview—not raw hex codes alone) alongside `PRODUCT.md`, `DESIGN.md` (or direction contract + seed `DESIGN.md`), and the screen-by-screen UI plan in `task_plan.md`.

### Gate 1 Approval (Macro Blueprint — Hard Stop)
Present the Macro Blueprint in `task_plan.md` (locked Subphase 1A + Subphase 1B spec + high-level Phase 2–5 placeholders; do **not** lock detailed Phase 2–5 code steps yet). Do not write `src/` or `tools/` code or exit Gate 1 until approved:
- [ ] **Subphase 1A locked**: Functional discovery, spec-quality check, zero open `[NEEDS CLARIFICATION: ...]` tags (resolved or moved to `Deferred` with revisit triggers), Tier (T0/T1/T2), 12-Layer Decision Table, planned skills/packs, T1+ threat sketch (`findings.md`), and right-sized schemas/contract semantics (`architecture/schemas.md`) confirmed.
- [ ] **Subphase 1B locked (UI projects)**: Single Primary Visual-World Owner selected from Table 2c, `SKILL.md` read in full, Visual Vibe Gate passed with user-approved visual preview, and `PRODUCT.md`, `DESIGN.md` (or direction contract + seed `DESIGN.md` for `impeccable` new worlds), and UI plan locked in `task_plan.md` (or install explicitly skipped by user).

---

## ⚡ Phase 2: C — Connections (Connectivity & Credentials)

1. **Skill-First Phase 2 Plan**: Read `references/config-templates.md` and (if in stack) `supabase` / `stripe-best-practices` `SKILL.md` via `read_file` for local CLI emulator/sandbox rules (ask to install if missing). Expand Phase 2 in `task_plan.md` into a detailed connectivity and handshake plan before running handshakes.
2. **Tooling & Frontmatter**: Confirm skills, hooks, and MCP servers load properly (preferring CLI + skill over wrapper MCPs where equivalent, and verifying static MCP pinning per `references/skills-and-safety.md`, Section 6). Enable `.agents/hooks.json` (`config-protection` + `typecheck-at-stop` from `references/config-templates.md`) and ensure `.agents/rules/*.md` files have valid `trigger:` frontmatter.
3. **Secret Hygiene**: The agent must never read, print, or commit `.env` or plain-text secrets. Use environment variables exclusively. Keep keys out of committed workspace configs.
4. **Handshake Verification**: Build and execute minimal test scripts to verify:
   - Database read/write access
   - Auth provider connection
   - External APIs and webhooks (including any free-tier outbound network, SMTP port, or account-verification restrictions)
   - Remote git repository and CI pipeline
   - Error tracking and logging capture
   - Native IPC roundtrip and OS/hardware device initialization (for desktop/mobile/device apps, handling benign startup transients without dropping capture)
5. **Least Privilege & Side-Effect Isolation**: Configure keys with minimum required scopes. Keep development, staging, and production keys separated. MCP keys live only in user global configuration. Pause or sandbox scheduled crons, outbound email/SMS, and live third-party webhooks in preview/staging/branch environments so non-production builds never contact real users or mutate live state.
6. **Isolated Browser**: Run `/browser` in an isolated session or profile with no personal user data or credentials.
7. **Phase 2 Checkpoint — Stop**: Record handshake results in `progress.md`, stop, and obtain user confirmation before reading Phase 3 skills and planning Phase 3.

---

## ⚙️ Phase 3: O — Organization (The 3-Layer Build)

1. **Skill-First Phase 3 Plan & Pre-Build Consistency Audit**: Before writing `src/` or `tools/` code:
   - Read `references/stack-matrix.md`, `references/spec-and-convergence.md`, `references/review-and-quality.md`, `references/caching-and-scaling.md`, `references/ai-and-agents.md` (if AI in scope), and every active stack skill's `SKILL.md` (`test-driven-development`, `requesting-code-review`, `verification-before-completion`, `systematic-debugging`, `supabase`, `stripe-best-practices`, chosen Layer 6/9/10 skills, `vercel-react-best-practices`, `design-taste-frontend`, plus conditional `subagent-driven-development` when T2 or 3+ independent slices apply) via `read_file` (ask to install if missing).
   - Expand Phase 3 in `task_plan.md` by mapping target files, cross-slice `Consumes / Produces` seam contracts (single canonical artifact for shared API/event types), and merge vs. deploy edges (new flags defaulting to current behavior), then break work into Vertical Feature Slices (`<= 5` code files per slice) with exact interfaces, test cases, and checkable steps (`write failing test → verify fail → implement → verify pass → review → commit`).
   - Run the strictly read-only **Consistency Audit** (`references/spec-and-convergence.md`, Section 4) across `AGENTS.md`, `findings.md`, `architecture/schemas.md`, `PRODUCT.md`/`DESIGN.md`, and `task_plan.md`, resolving any `CRITICAL`/`HIGH` gaps in `task_plan.md` first.

Follow the 3-Layer Architecture for every feature:
- **Layer 1: Architecture (`architecture/`)**: Standard Operating Procedures (SOPs) in Markdown describing goals, inputs, logic, and error boundaries. Stack SOPs include `data.md`, `auth.md`, `security.md`, `rate-limiting.md`, `caching.md`, etc. *Rule: Update the SOP before modifying code.*
- **Layer 2: Navigation**: Agent reasoning and deterministic routing between tools and SOPs. Avoid ad-hoc multi-step jumps.
- **Layer 3: Tools & Code**: Deterministic, test-covered code. Application source lives in `src/`; ops and automation scripts live in `tools/`. Intermediates go in `.tmp/`.

### Vertical Slice Workflow
For each vertical feature slice:
1. **Scope Gate**: List all target files. If touching more than 5 code files, pause and split the slice.
2. **Docs Update**: Update the relevant SOP and `architecture/schemas.md` if data shapes or logic change.
3. **Implementation**: Verify exact lockfile versions, installed package types/source, and config overrides *before* `context7` or library calls (never invent unverified API/config names). Follow `test-driven-development` with the seam-first real-collaborator ladder and literal expected values (`references/review-and-quality.md`; skip only for T0 throwaway prototypes). Log reversible two-way-door `Rulings` in `progress.md` without stalling while stopping on one-way doors; apply Chesterton's Fence before deleting unfamiliar guards.
4. **Verification & Review**: Run the canonical `check` command (`verification-before-completion`), enforce **Guard the Bar** (`references/review-and-quality.md`), and run the **adversarial read-only review loop** (`requesting-code-review` + `references/review-and-quality.md`: pinned diff + contract only, separate Spec/Standards passes, concrete-input trace, claim falsification, Impact Radius, refute-then-suppress, 3-round interdiff cap, plus blind pass on one-way doors).
5. **UI & Runtime Check (if applicable)**: Verify web viewports (mobile, tablet, desktop), console logs, and shared-store click-paths (no Sequential Undo resets per `references/review-and-quality.md`, Section 5) via `/browser`; for native desktop, mobile, CLI, or daemon slices, boot the **compiled runtime/emulator** (with UIA `AutomationId` + process-group/Job-Object teardown where applicable; never a mocked Vite/WebView tab, and mark physical hardware/OS actions `[PENDING CO-PILOT VERIFICATION]` until verified with the user).
6. **Commit & Per-Slice Doc Flush (Mandatory Before Next Slice)**: Check off Slice N (`[x]`) in `task_plan.md`, append concise verification proof + commit hash to `progress.md` (never dump raw logs), ensure touched `architecture/` SOPs are updated, stage **named slice files only** (never `git add .` or `git add -A`; inspect `git diff --staged`, redact home paths/secrets), and create a small "why"-first Conventional Commit. Never start Slice N+1 before Slice N is flushed and committed.

**Slice-Batch Checkpoint (Context Guardrail)**: Although Phase 3 plans all slices upfront in `task_plan.md`, execute only **1–2 slices per turn/batch** (`1` slice if heavy/UI; never marathon a large backlog in one session). After flushing and committing the batch, **stop**, report completed vs. next remaining slice(s) from `task_plan.md`, and let the user continue or open a fresh chat with accurate docs on disk. *(If `subagent-driven-development` dispatches slices in isolated subagents, still flush `task_plan.md`, `progress.md`, and commit after each merged slice.)*

7. **Pre-Checkpoint Convergence Audit (Append-Only)**: After planned slices pass tests and before the Phase 3 Checkpoint, run the **Convergence Audit** (`references/spec-and-convergence.md`, Section 5) comparing the live codebase against `AGENTS.md`, `findings.md`, `architecture/schemas.md`, `PRODUCT.md`/`DESIGN.md`, and `task_plan.md` (`missing`, `partial`, `contradicts`, `unrequested`).
   - Park out-of-scope ideas, non-urgent bugs, or tech debt in `findings.md` under `## Backlog (Future Cycles)` instead of adding scope creep or losing them when `task_plan.md` archives.
   - Leave `task_plan.md` unchanged if converged; otherwise append `### Phase 3 Convergence Slices` to `task_plan.md` and complete them via the Vertical Slice Workflow (stop for user approval and update law docs first if locked intent must change).

**Phase 3 Checkpoint — Stop**: Once all planned and convergence slices pass and `Converged` is logged in `progress.md`, stop and obtain user confirmation before reading Phase 4 skills and planning Phase 4.

---

## ✨ Phase 4: P — Polish (Refinement, UI & Quality)

1. **Skill-First Phase 4 Plan**: Call `read_file` on the chosen Primary Visual-World Owner's `SKILL.md` (plus `impeccable` polish/critique if applicable), `web-design-guidelines`, and `vercel-react-best-practices` (React/Next) `SKILL.md` files (ask to install if missing). Expand Phase 4 in `task_plan.md` into a detailed audit and remediation checklist derived from those loaded skills before modifying components.
2. **Payload & Copy Check**: Refine outward-facing output formats (emails, reports, notifications, UI copy). Prohibit leaking raw internal routes, policy predicates (`Block > Allow`), internal TTLs, or security/schema jargon into public Persuade headlines or primary CTAs (keep technical/policy details in Privacy, Terms, or Docs).
3. **Design Audit — Real Visual Finish Gate**: Mechanical linters (`impeccable detect --json`, ESLint, unit tests) never judge visual ambition or copy voice—never stop there.
   - Capture fresh desktop/mobile/emulator screenshots (from the **real native window / OS compositor / emulator** for desktop/mobile apps—using Co-Pilot capture when needed—never a mocked browser preview alone).
   - Complete the Primary Owner's real finish gate (`impeccable`: fresh `impeccable-finish-reviewer` + `bolder`/`delight` if timid + `impeccable-documenter`; `taste-skill`: `copy-lint.mjs`, `consistency.mjs`, `gate.mjs` `GATE: PASS`; `awwwards`: real-browser QA / `jury`), confirming promised live UI, diagram, and motion slots actually render.
4. **Accessibility & UX**: Aesthetic steering does not prove accessibility—audit against `web-design-guidelines` `SKILL.md`. Verify real WCAG contrast ratios, `:focus-visible` outlines, keyboard navigability, semantic tags, and explicit form labels.
5. **State Completeness**: Ensure every view handles 5 essential states: Loading, Empty, Success, Partial Error, and Fatal Error.
6. **Framework Performance**: For React/Next.js, apply `vercel-react-best-practices` `SKILL.md`. Sanitize bundles to ensure no environment secrets leak client-side.
7. **Discoverability, Compliance & Localization (Conditional)**: On public/marketing surfaces, verify `<title>`, favicon, Open Graph metadata, `robots.txt`, and `sitemap.xml`; when user accounts or personal data exist, verify privacy/terms pages and an in-app account + data deletion path; when i18n is in scope, translate target locales **only after base-language copy freezes**, verifying RTL layout and locale date/number/currency formatting.
8. **Phase 4 Checkpoint & User Review — Stop**: Demonstrate working flows and audit passes via `/browser` (web) or real compiled-window/emulator captures (native/mobile), log proof in `progress.md`, and stop for explicit user sign-off before reading Phase 5 skills and planning Phase 5.

---

## 🛰️ Phase 5: E — Execution (Deployment, CI/CD & Production Gate)

### Production Readiness Gate (Gate 2)
Do not deploy until all items are validated and logged in `progress.md`, or explicitly marked Deferred in the Layer Decision Table:
- [ ] Canonical `check` (local + required CI) passes with fresh evidence; zero **Guard the Bar** loosenings, silenced checkers, or empty/cancelled check runs.
- [ ] Secret scan passes (e.g. gitleaks); no secrets in git history, configs, or captures; `.env.example` is complete.
- [ ] Authentication verified per role: server-derived session identity, negative (unauthorized) access tests, no self-role elevation, and OAuth apps out of provider testing-mode caps.
- [ ] Row-Level Security (RLS) **and field-level projection** verified: User A cannot read or modify User B's records, and shared/public responses strip private fields.
- [ ] Server-authoritative pricing/entitlements, webhook signature/replay/loop guards, and HTTP security & web perimeter checks (`HSTS`, clickjacking `CSP` + independent `'unsafe-eval'` check, `Permissions-Policy`, `HttpOnly`/`Secure` cookies, no exposed `/.git/HEAD`, lockfiles, `.npmrc`, or `.js.map`, no arbitrary CORS credential reflection or unkeyed `X-Forwarded-Host` cache poisoning, fail-closed 404/500 errors per `references/caching-and-scaling.md`) verified; zero open Critical findings (waivers logged as Accepted Risk in `architecture/decisions.md`).
- [ ] Rate limiting active on sensitive/public endpoints (dry-run validated first).
- [ ] Preview/branch crons and outbound messaging isolated from production; runtime AI guardrails, two-tier spend/step caps, and baseline + refusal evals verified (`references/ai-and-agents.md`, if AI in scope).
- [ ] Database migrations execute cleanly using **Expand-and-Contract** for T1+ live changes; backup verified (T1+).
- [ ] Dependency security audit clean.
- [ ] Structured logging, bounded-cardinality metrics, and error tracker verified via a **live end-to-end negative-path failure** in the booted compiled/staging runtime (confirming both actionable UI/CLI error output and a correlated live on-disk/collector log entry—synthetic logger unit tests alone never count); symptom alerts and runbooks deployed and test-fired *before* release.
- [ ] Health and readiness endpoints (`/healthz/live`, `/healthz/ready`, and `/healthz/startup` if startup is slow) verified.
- [ ] Documented rollback procedure verified against **post-deploy** data/config state with numeric vs-baseline rollback criteria.
- [ ] Cost caps, budget alerts, and quota-exhaustion behavior (hard-cap suspension vs. metered overage billing) verified; commercial-use ToS and durable (non-expiring, non-ephemeral) storage confirmed (T1+).
- [ ] Runtime-matched staging/release smoke test passed (`Steps → Explicit Success Criteria → Cleanup`: `/browser` for web or booted compiled binary + UIA/process-group teardown for native/CLI/daemon), reporting `Local Checks` separately from `Target Acceptance` (`VERIFIED | FAILED | NOT PERFORMED | N/A`) in `progress.md`.
- [ ] **Co-Pilot Live Verification** completed on the compiled runtime for all OS, hardware, and sandbox-unreachable boundaries (audio/mic startup & non-zero capture, global hotkeys/input hooks, multi-monitor/window-affinity overlays, native permissions/keychain, external devices), with live application logs/telemetry inspected by the agent (`references/review-and-quality.md`, Section 8).
- [ ] Final adversarial code review + **Guard the Bar** audit completed via `requesting-code-review` and `references/review-and-quality.md` (T1+, with blind pass on one-way doors).
- [ ] Deployment follows the Deploy Rule (Execution Step 2): `git status` is clean, `.gitignore` and platform ignore files exclude secrets, and staging/preview comes first.

### Execution Steps
1. **Skill-First Phase 5 Plan**: Call `read_file` on `references/caching-and-scaling.md`, `references/skills-and-safety.md` (Deploy Rule), `references/review-and-quality.md`, and the chosen Layer 5/6 Platform Pack `SKILL.md` (ask to install if missing), and expand Phase 5 in `task_plan.md` with the platform-specific release, Gate 2 verification, and rollback plan before running Gate 2 or deploying.
2. **Deploy Rule**: Deploy only committed code, through Git (the platform's Git integration or CI) or the platform's own CLI with the user's approval. Before any CLI deploy: `git status` is clean, ignore files (`.gitignore` and the platform's ignore file) are verified to exclude secrets, and staging or preview comes first. Never use tools that upload a local folder or file contents as tool arguments (for example `deploy-to-vercel`, `cloud-run/deploy-local-folder`, or inline MCP file deploys). Connect infrastructure MCPs only for this phase in read-only mode, and disconnect immediately after.
3. **CI/CD Enforcement**: Merges must require green automated checks on feature branches.
4. **Resilience & Scaling**: Configure CDN caching headers, load-balancer health probes, and connection pooling (see `references/caching-and-scaling.md`).
5. **Maintenance & Handoff**: Finalize `architecture/maintenance.md` with operational runbooks, rollback steps, secret rotation guides, and revisit triggers for Deferred layers. Run `/learn` to store project adjustments.

---

## 🛠️ Definition of Done
1. Final payload is live in production/staging or delivered as specified.
2. Gate 2 checklist is fully satisfied with recorded evidence in `progress.md`.
3. Every layer in the Layer Decision Table has an explicit status and justified revisit trigger.
4. Root `AGENTS.md`, SOPs, and `architecture/maintenance.md` accurately mirror production reality.
5. Clean verification outputs are documented, and the user has signed off.

---

## 🔄 Post-Launch Continuation (Cycle N+1 — Evolution, Fixes & Polish)

Use this path whenever `AGENTS.md` and `architecture/schemas.md` already exist. Never restart Phase 0 or re-deal an existing `DESIGN.md` unless explicitly asked for a visual redesign.

### 1. Context Sync & Cycle Rollover (Mandatory Entry)
1. **Sync State**: Read `AGENTS.md`, `findings.md`, `architecture/schemas.md`, `PRODUCT.md`/`DESIGN.md` (if UI), `task_plan.md`, `progress.md`, and `git log -5`.
2. **Check Revisit Triggers & Backlog**: Review every `Deferred` layer and `## Backlog (Future Cycles)` item in `findings.md` (or GitHub Issues on larger team repos); promote triggered or selected items into the new cycle's scope.
3. **Archive Completed Cycles**: When starting a new cycle after Phase 5, move the finished `task_plan.md` checklist and verbose prior-cycle logs from `progress.md` into `architecture/archive/cycle-<NN>.md`, keep a concise milestone summary in `progress.md`, and reset `task_plan.md` and `AGENTS.md` (`Current Cycle & Phase`) for `Cycle <N+1>`. Evergreen law docs (`AGENTS.md`, `findings.md`, `architecture/*`, `PRODUCT.md`, `DESIGN.md`) are updated in place—never duplicated.

### 2. Continuation Track Router
| Post-Launch Need | Track | Path Through S.C.O.P.E. |
|---|---|---|
| **New feature, integration, or layer promotion** | **Track A: Delta S.C.O.P.E.** | **Delta 1A** (scoped `/grill-me`, `[NEEDS CLARIFICATION]` & spec-quality check on delta; update `findings.md` & `architecture/schemas.md`; confirm **Phase 1A Checkpoint**) → **Delta 1B** *(UI only: read incumbent Primary Visual-World Owner's `SKILL.md`; extend screens strictly within existing `DESIGN.md` tokens & voice—never re-deal palette/type)* → **Gate 1 Approval** → **Phase 2** *only if adding a new external service, webhook, MCP, or secret* (else skip) → **Phase 3** (with Consistency & Convergence Audits) **→ Phase 4** (touched/new views + finish gate) **→ Phase 5**. |
| **Bugfix, regression, or missed edge case** | **Track B: Fast-Path Anneal** | If the fix requires changing DB schemas, roles/RLS, or product rules, **stop, ask the user, and escalate to Track A**. Otherwise skip Phases 1–2: read `systematic-debugging` `SKILL.md` + `references/review-and-quality.md` → reproduce from symptom (or prod sibling controls + demand-normalized ratios) → fix both latent condition and trigger → update SOP in `architecture/` → **Phase 3** vertical slice (`test-driven-development`: failing seam regression test first → minimal fix → `verification-before-completion` + **Guard the Bar** + adversarial `requesting-code-review`) → `/browser` (web) or compiled-runtime + **Co-Pilot Live Verification** (native/OS/hardware) if UI/runtime touched → **Phase 5** regression suite & Deploy Rule. |
| **UI, UX, copy, a11y, perf, or visual redesign** | **Track C: Refinement Loop** | *Preserve look (default):* enter at **Phase 4** (read incumbent Primary Visual-World Owner, `web-design-guidelines`, `vercel-react-best-practices` `SKILL.md`; plan audit checklist in `task_plan.md`; pass real finish gate against incumbent `DESIGN.md`; stop at **Phase 4 Checkpoint**) → **Phase 5**. *Full visual redesign (explicit user request only):* enter at **Subphase 1B** (pick Primary Owner from Table 2c Design Skill Index, pass Visual Vibe Gate + **Gate 1 Approval**) → **Phase 3/4 → Phase 5**. |

---

## 📂 Target Project File Structure
```plaintext
├── AGENTS.md              # Project Constitution (concise, always-on)
├── task_plan.md           # Active cycle phases, goals, checklists, task state
├── findings.md            # Research notes, Layer Decision Table, threat model, future-cycle Backlog
├── progress.md            # Activity log, test runs, verification evidence
├── PRODUCT.md / DESIGN.md # Product brief and visual tokens (single source of truth)
├── .env / .env.example    # Local secrets (ignored) / Template names (committed)
├── architecture/          # SOPs (data.md, auth.md, etc.), schemas.md, decisions.md, maintenance.md, archive/
├── src/                   # Core application source code
├── tools/                 # Operational and automation scripts
├── tests/                 # Unit, integration, and E2E test suites
├── .agents/               # skills/, rules/, hooks.json, mcp_config.json
├── .github/workflows/     # CI/CD pipelines
└── .tmp/                  # Scratch files, test outputs, recon captures (ignored)
```
