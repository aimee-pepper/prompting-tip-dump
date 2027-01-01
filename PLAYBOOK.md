# Project playbook: tips and audits

A collection of tips, features and audit tools to apply to a project. It is written for an AI agent working in that project, and for the person directing it.

## How to use this (agents, read first)

1. Look at the project, then skip any section or entry that doesn't fit it (no UI means no Design and UI section; no 3D assets means skip 3D entries).
2. Without being told a level, work at **Level 1**: follow the tips and run the quick checks.
3. **Never start a Level 2 or 3 audit on your own.** If one looks worthwhile, name it, say why and roughly what it involves, and wait for a yes.
4. The project's own instructions and conventions win over anything here.
5. Audits report first. List the findings by importance, and change code only once the person has chosen what to fix.
6. Only open images under `examples/` when you are working on or auditing UI and want a visual reference—don't load them unnecessarily.
7. Finish with a short summary: what you applied, what you skipped and why, and which deeper audits you suggest.

## Levels

| Level | What it is | When it runs |
|---|---|---|
| **0 · Tip** | A habit or feature to use while working; almost no extra cost | Always, where relevant |
| **1 · Quick check** | A small, single-pass check | By default |
| **2 · Focused audit** | A thorough look at one area | Only when asked |
| **3 · Deep audit** | Compute-heavy: many agents, whole codebase or long runs | Only when asked for by name, or by "Level 3" |

To ask for a run, say for example: "Run the playbook", "Run the playbook at Level 2, Design and UI only", or "Run the Level 3 codebase audits".

---

## Design and UI

> **UI anti-slop rules** · Level 0 · *from `@gkurttech` (Parts 1 & 3), `@appllamaio`, and UI session notes*
> Core habits to prevent generic "AI slop" interfaces. Apply whenever writing or editing UI:
> - **Copy & text:** Delete all text the user can act without (no filler helper sentences under headings, inputs, or buttons). Write plain, literal copy—no slogans, cute headings, "X, not Y" phrasing, or AI buzzwords. Use one customer-facing term per concept (no codebase/tech jargon). Put secondary explanations in tooltips, not sublabels. One label per HTML input (sublabel only for errors). Buttons name the exact action (`Create event`, `Upload files`, not `Submit` or `Let's go!`). No eyebrow labels, zero-padded numbering (`01`, `02`), all caps, or separator-joined words (`a · b`, `a | b`). Show each fact once per page. Write dates and numbers one consistent way.
> - **Visual restraint:** Be as minimal as reasonably possible. Delete low-value chrome (unnecessary counts, timestamps, KPI tiles, share bars) unless the user can act on them. Use the fewest borders possible and never nest them. Never use colored left borders as card accents. Use badges only for exceptions the user must notice (e.g. `Delayed`), never for default/expected states (`On time`, `Delivered`). Use color only for meaning. Avoid the default "dark gray + one neon accent" AI-app palette. No glows, purple gradients, pulsing/fake live dots, decorative/emoji icons, fake drawn photos, or `IconSparkles`—pick icons that match the meaning. Hide sections that don't apply; show an empty state with a CTA only when the user can add the missing data.
> - **Layout & hierarchy:** Follow Hick's law—one decision per screen (especially in onboarding). Use the proximity principle (related items close, larger gaps between groups) and put each control next to what it changes. Give each view one dominant visual anchor. Keep main content above the fold on a 14" laptop and check narrow widths. Keep every page the same width using the shared page container (use available width before wrapping/truncating; don't add extra max-widths to text). Align items exactly and give sibling controls equal size. Prevent layout shift: reserve space for images, loading, hover, and selected states, and never change font weight on selection.
> - **Behavior & consistency:** Make the full row clickable, with a cue visible before hover (e.g. chevron) and row highlight on hover. Use one filled primary button per view. Never nest modals—use inline inputs or another pattern. Use one loading skeleton that matches the final layout (never chain skeletons or flash an empty state). Show a summary first and cap long lists with "Show more". Keep tabs and filters in the URL so views are shareable and survive refresh. Reuse existing components and apply changes to all sibling pages. Show logos instead of words for brands/integrations where possible. Use monospace only for literal machine text (code, commands, IDs), body font for dropdowns/menus. Draw charts with straight lines and square marks, and always show isolated points.
> - **Process:** Study real apps (e.g. Mobbin) for layout conventions (such as placing checkout totals directly above the CTA). For large redesigns, propose ~3 structurally different options before coding. Critique your own screen, then delete more before showing it. When removing UI, clean up obsolete plumbing and zombie code.
> - **Visual examples (`examples/ui-unslop/`):**
>   - No colored left borders: [before](examples/ui-unslop/01-no-colored-left-borders-before.png) / [after](examples/ui-unslop/01-no-colored-left-borders-after.png)
>   - Delete extra text: [before](examples/ui-unslop/02-delete-extra-text-before.png) / [after](examples/ui-unslop/02-delete-extra-text-after.png)
>   - Never nest modals: [before](examples/ui-unslop/03-never-nest-modals-before.png) / [after](examples/ui-unslop/03-never-nest-modals-after.png)
>   - Write plain copy: [before](examples/ui-unslop/04-write-plain-copy-before.png) / [after](examples/ui-unslop/04-write-plain-copy-after.png)
>   - Critique it, then delete more: [before](examples/ui-unslop/05-critique-and-delete-before.png) / [after](examples/ui-unslop/05-critique-and-delete-after.png)
>   - Badges are for exceptions: [before](examples/ui-unslop/06-badges-for-exceptions-before.png) / [after](examples/ui-unslop/06-badges-for-exceptions-after.png)
>   - No layout shift: [before](examples/ui-unslop/07-no-layout-shift-before.png) / [after](examples/ui-unslop/07-no-layout-shift-after.png)
>   - Make the full row clickable: [before](examples/ui-unslop/08-full-row-clickable-before.png) / [after](examples/ui-unslop/08-full-row-clickable-after.png)
>   - Study real apps: [before](examples/ui-unslop/09-study-real-apps-before.png) / [pattern](examples/ui-unslop/09-study-real-apps-pattern.png) / [after](examples/ui-unslop/09-study-real-apps-after.png)
>   - Use one matching skeleton: [before](examples/ui-unslop/10-matching-skeleton-before.png) / [after](examples/ui-unslop/10-matching-skeleton-after.png)
>   - Summary cards: [Part 1](examples/ui-unslop/summary-part-1.png) · [Part 3](examples/ui-unslop/summary-part-3.png)

> **Visual polish & geometry fixes** · Level 0 · *from `@jaimintf`*
> Ten precision UI details that separate polished interfaces from rough ones (`examples/visual-craft/`):
> - **Sidebar alignment:** Give icons, labels, and counts one aligned column each ([example](examples/visual-craft/01-sidebar-alignment-before.png)).
> - **Chart curves:** Use monotone interpolation so curves stay strictly between measured values with no false overshoot peaks ([example](examples/visual-craft/02-remove-false-chart-peaks-before.png)).
> - **Concentric corners:** Subtract padding from the outer corner radius (`innerRadius = outerRadius - padding`) so nested borders don't bulge at corners ([example](examples/visual-craft/03-concentric-corner-radius-before.png)).
> - **Maps with bottom sheets:** Pad the map camera so both start and end stops fit above the floating directions panel ([before](examples/visual-craft/04-map-route-above-sheet-before.png) / [after](examples/visual-craft/04-map-route-above-sheet-after.png)).
> - **Card grid baselines:** Reserve a fixed line count (e.g. 3 lines) for variable-length product/item titles so prices and action buttons align on one horizontal line ([before](examples/visual-craft/05-align-card-prices-before.png) / [after](examples/visual-craft/05-align-card-prices-after.png)).
> - **Overnight timelines:** Start each row at noon (not midnight) so overnight spans like sleep stay intact as one bar instead of splitting in two ([example](examples/visual-craft/06-overnight-timeline-noon-start-before.png)).
> - **Segmented circular arcs:** For rounded-cap progress rings, trim `strokeWidth / 2` off each end of every arc so adjacent caps don't collide and erase the gaps ([example](examples/visual-craft/07-segmented-arc-caps-after.png)).
> - **Portrait rows:** Match eye height and face scale across avatars in a row ([example](examples/visual-craft/08-align-portrait-eyes-before.png)).
> - **QR codes:** Leave a 4-module quiet zone (4 blank squares) around every edge for reliable scanning ([example](examples/visual-craft/09-qr-code-quiet-zone-before.png)).
> - **360° product viewers:** Pivot rotation around the center of the object's base so it spins in place without wobbling ([example](examples/visual-craft/10-360-viewer-base-pivot-after.png)).

> **Scannable data over raw number grids** · Level 0 · *from Zander Whitehurst*
> Don't dump biographical metadata and raw stats into one uniform grid of bare numbers. Separate profile metadata from performance metrics (e.g. via tabs), give KPIs context (`0.83 per game`, `Since 2022`), and replace bare stat tables with a clean visual chart and a reference average line.
> - **Visual example:** [before](examples/data-cards/scannable-stats-before.jpeg) / [after](examples/data-cards/scannable-stats-after.jpeg)

> **Interaction feel & tooltip timing** · Level 0 · *from `@shedsgns`, `@vineerpasam` / `@poteto`*
> Small timing and feedback habits that make interfaces feel responsive and humane (`examples/micro-interactions/`):
> - **Tooltip warmup/cooldown:** Delay the first tooltip (~500ms) so accidental hovers don't flash it; once the user moves between icons in the same toolbar, show subsequent tooltips instantly; reset the delay after ~300ms away ([example](examples/micro-interactions/tooltip-warmup-delay.png)).
> - **Coyote time & hitstop:** Build for how people actually behave (forgiving tap targets bigger than the icon, Undo Send, typo-tolerant search) and use subtle micro-pauses, haptics, or bounce to give weight to important actions ([diagram](examples/micro-interactions/01-02-coyote-time-and-hitstop.png)).
> - **Impact frames & perceived latency:** Use brief visual pattern breaks for true emergencies, and show progressive loading or matching skeletons rather than blank spinners ([diagram](examples/micro-interactions/03-04-impact-frame-and-perceived-latency.png)).
> - **Optimistic UI:** Update UI immediately for high-probability actions (likes, sent messages, drag-and-drop) and roll back quietly on rare failure ([diagram](examples/micro-interactions/05-06-optimistic-ui-and-graceful-degradation.png)).
> - **Progressive disclosure & information scent:** Show basics first and tuck power options behind "Advanced"; use specific, goal-matching labels (`Returns & refunds`, `Pricing`) instead of vague ones (`Solutions`) ([diagram](examples/micro-interactions/07-08-progressive-disclosure-and-information-scent.png)).

> **Surface-based design system skill** · Level 0 · *from `@semantic_mess` / `@AlexMcLeodX`*
> When a fast-moving frontend accumulates inconsistencies that coding agents keep copying, unify containers (pages, cards, menus) under one "surface" model with shared rules, migrate components onto it, and encode those rules in an agent skill loaded before any frontend edit.

> **UI unslop & craft pass** · Level 1
> Before finishing any UI change, do one critique pass over the affected screens against the UI anti-slop rules and visual polish checklist above: cut redundant copy/chrome, verify no layout shift or nested modals, check alignment, and check narrow/14" laptop viewports.

> **Full UI unslop & consistency audit** · Level 2
> Audit every user-facing screen in the app for anti-slop violations, layout shift, inconsistent sibling pages, broken URL state for tabs/filters, and visual geometry issues. *Cost: inspects all views/components and screenshots across desktop and narrow widths.*

---

## Codebase

> **Systems reliability principles** · Level 0 · *from `@vineerpasam` / `@poteto`*
> Five failure-mode habits to check when designing or reviewing backend and state code:
> - **Graceful degradation:** If a secondary subsystem fails (e.g. recommendations), hide that part and keep the core flow working instead of erroring the whole page ([diagram](examples/micro-interactions/05-06-optimistic-ui-and-graceful-degradation.png)).
> - **Liveness & deadlock freedom:** Safety alone isn't enough—ensure operations always make progress and can't stall or spin forever, and break circular wait dependencies by design ([diagram](examples/micro-interactions/09-10-liveness-and-deadlock-freedom.png)).
> - **Linearizability & vacuously true:** Once a critical write (balance, booking, seat) is confirmed, every reader must see the new state; never trust "all tests passed" or "0 errors" without verifying a non-zero number of checks actually ran and logging was active ([diagram](examples/micro-interactions/11-12-linearizability-and-vacuously-true.png)).

> **Keep it DRY and fix forward** · Level 0 · *from `@natebirdman`*
> Actively keep code DRY across agent edits. For minor non-critical bugs, prefer fixing forward over spending hours reverting and rebuilding (subject to the project's risk tolerance).

> **Vibe-code simplification pass** · Level 1 · *from `@gabriel1`*
> Periodically (or after fast feature bursts), question every big-picture abstraction and ruthlessly trim unnecessary branches and LOC (often 2–4×). Push toward extreme simplicity, strict typing, discriminated unions, and AI-friendly linting rules so the codebase stays legible to agents and bugs are easier to spot.

> **CI speedup & cost audit ("CI Win")** · Level 2 · *from `@theo`*
> Aim to make CI 2–4× faster by splitting and parallelizing jobs and evaluating faster runners (e.g. Blacksmith, Depot vs stock GitHub Actions). For each proposed win, report: (1) immediate time reduction (e.g. `2m31s -> 1m54s`), (2) estimated 30-day time and cost savings, and (3) merge risk (`low`, `medium`, `high`), ranked high-win/low-risk first. *Cost: analyzes CI configs, run logs, and tests pipeline changes.*

> **Open PR & issue triage audit** · Level 2 · *from `@theo`*
> Review every open PR and issue against current code, recent commits, and past closed items to identify fixed, duplicate, stale, out-of-scope, or negligible items. Leave anything touched by a maintainer in the last 7 days alone. Report totals, 20 representative examples (including least-certain ones), and 3 sample closing comments before closing anything; recheck for new activity right before closing. *Cost: batched subagents (~30 at a time, mindful of RAM/CPU and GitHub rate limits).*

> **Full codebase Slop Audit** · Level 3 · *from `@theo`*
> Whole-codebase multi-agent purge with **no sampling**: (1) build a catalog of LLM slop (tests that can't fail, no-op wrappers, comments repeating code, unused "legacy" support, impossible-case handling, triplicated logic); (2) read every source and test file in full against the catalog; (3) send every finding to a second adversarial agent whose job is to prove the code *is* needed (checking configs, entry points, build scripts, dynamic loading, and external callers); (4) deduplicate so each line is counted once. Report slop categories, locations, removable line counts, risk per group, and real bugs found—no code changes until approved. *Cost: very high—reads every file in full plus adversarial verification agents.*

> **10x Win Hunt (`10WH`) runtime performance audit** · Level 3 · *from `@theo` (inspired by `@tobi`)*
> Hunt across startup, rendering, network, database, memory, and background work for major runtime performance wins. Require baseline measurements before proposing anything ("no number, no theory"). Build and benchmark fixes in isolated worktrees under bad conditions (huge accounts, slow networks, old devices, dropped connections). Rank wins by size and risk (`low`/`medium`/`high`) and keep pushing for more low-risk, high-win improvements. *Cost: very high—many parallel profiling subagents, isolated worktrees, and iterative benchmark runs.*

> **Cost & latency audit (infra & DB)** · Level 3 · *from `@theo`*
> Dig through the codebase and provider bills for everything that costs money or makes users wait: repeated DB trips, over-fetching queries, missing caches, huge payloads, noisy logs, unused background jobs. Have a separate adversarial agent try to disprove each idea before building. Propose one small PR per surviving win with before/after numbers; never touch billing, auth, migrations, or data deletion without approval. Run fresh-agent follow-up rounds ("how else can we trim database trips?") until two rounds find nothing worth shipping. *Cost: very high—multi-round swarm with adversarial verification and benchmarking.*

> **Useless & flaky unit test purge** · Level 3 · *from `@theo`*
> Baseline total test time, CI wall time, and flake rate by running the full test suite 10 times. Mine the last 30 days of real CI/local failures to mark tests that actually caught regressions as "good tests". Use a swarm of small, cheap agents to classify remaining tests as `keep`, `trim`, or `delete` (cutting tests that can't fail, duplicate type checks, test the framework, or test removed features). Verify CI wall time actually drops; if not, find and fix what's holding it up. *Cost: very high—10× full suite runs plus swarm classification across all test files.*

---

## Security and compliance

> **Vibe-coded app security checklist** · Level 1 · *from Devansh Goel & `@mrasero_`*
> Single-pass check for the most common holes in fast-shipped apps:
> - **IDOR / authorization:** Verify the requested resource belongs to the logged-in user (e.g. `/api/orders/124`), not just that someone is logged in.
> - **Client bundle secrets:** Search built JS bundles for `key`, `secret`, `token`—anything shipped to the browser is public.
> - **Rate limiting:** Rate limit `/login` and email/OTP verification codes by **both IP and account/code** (per-IP limits alone—such as default Supabase settings—are easily bypassed via Tor/VPNs).
> - **Upload size caps:** Cap request/file upload sizes before they reach app code.
> - **SQL/query injection:** Parameterized queries everywhere; never string concatenation.
> - **Prompt injection:** Never put secrets in AI prompts; treat all model output as untrusted.
> - **Analytics PII leaks:** Strip sensitive query parameters (e.g. `?email=`, tokens) before sending page-view URLs to analytics.
> - **Forgotten internal tools:** Shut down or monitor/alert on archived or old internal tools so they can't be brute-forced silently.

> **California app age-verification check (AB 1043 / AB 1856)** · Level 1 · *from `@david_attisaas`*
> For mobile apps (iOS / Android) with California users (Civil Code 1798.501–1798.503; up to $2,500/child negligence, $7,500 intentional; applies Jan 1 for new downloads and July 1 for existing users if updated in 2026). Check Apple's Declared Age Range API (`isEligibleForAgeFeatures`) and Google's Play Age Signals API using thresholds 13, 16, and 18 (`<13`, `13–15`, `16–17`, `18+`), plan for users who give no answer, and list every screen, ad, tracker, and chat that must change per age group before enabling it. Report the plan first; confirm legal requirements with a lawyer.

> **Monthly adversarial red-team & defensive automation** · Level 3 · *from `@mrasero_`*
> Periodically red-team your own apps using unrestricted security-testing models and automated probing (auth, rate limits, legacy endpoints, session flows) to find holes before automated attack swarms do, and pair alerts with automated incident-response workflows. *Cost: dedicated security testing runs and defensive automation setup.*

---

## Prompting and agent workflow

> **Surface hidden taste & design decisions** · Level 0 · *from X (`12/26/26`)*
> Add this to implementation prompts to prevent silent slop: *"While implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one."*

> **Preserve agent session history (6+ months)** · Level 0 · *from `@theo`*
> Configure coding agents (Claude Code, Codex, Antigravity, etc.) across machines to retain at least 6 months of session history so compute, tool-call, and eval audits have real data to mine.

> **Three elemental project skills** · Level 0 · *from `@poteto`*
> Maintain three core skills so agents can make autonomous decisions aligned with the project:
> - `/design-principles`: durable principles used to make trade-offs.
> - `/project-goals`: how overall project and subsystem success is measured.
> - `/empirical-research`: check new asks and ideas empirically against those principles and skills.

> **Prevent orchestrator micromanagement** · Level 0 · *from `@jjpcodes`, `@NotRyanB`, `@RobertHaisfield`*
> When coordinating subagents, pass the user's goal/intent verbatim plus concrete references (file paths, PRs, diffs, skill names) rather than hyperspecific, half-researched instructions or invented constraints. Don't block parallel work while waiting on a human answer, and don't escalate decisions already settled by project goals.

> **Lean multi-agent hygiene (avoid token burn)** · Level 0 · *from `@natebirdman` & post-mortem notes*
> Guardrails for multi-agent work:
> - **Avoid:** Oversized testing (e.g. 8 testers for a small visual tweak), endless speculative experiments that don't ship, polishing work far ahead of user approval/sketches, and chatty micro-reviews (many tiny messages force long threads to re-read hundreds of times more tokens than they write).
> - **Prefer:** Flat leads + workers (≤10), a task board with a "quiet work" rule (no ACKs or cross-messages unless blocked or velocity-improving; hand off only relevant state), one non-pedantic standing reviewer, a "looper" agent that continuously eliminates recurring slow paths, and a lightweight inbox for visual approvals.

> **Session-recording feedback loop** · Level 0 · *from `@kobyjconrad`*
> Connect an agent to product analytics/session recordings (e.g. PostHog) to watch real usage and bugs and propose targeted fixes or features.

> **Agent compute & tool-call bottleneck audits (`COMPUTE WINS` & `TOOL CALL WINS`)** · Level 2 · *from `@theo`*
> Audit agent session history in this codebase to find (1) CPU, RAM, and compute bottlenecks limiting parallelism (`COMPUTE WINS`), and (2) slow tool calls and wait times that can be sped up 10× (`TOOL CALL WINS`). Rank proposed fixes by win size and risk. *Cost: mines historical agent logs across the repo.*

> **Agent instructions & skills ablation audit** · Level 2 (inventory & prune) / Level 3 (blinded eval) · *from `@poteto`*
> Inventory all unstructured agent-facing text (`AGENTS.md`, `CLAUDE.md`, skills, cursor rules, spec docs) with byte sizes and classify each claim: (1) restates code/types → delete; (2) mechanically enforceable → convert to linter, type, or test, then delete prose; (3) irreducible judgment call → keep only if concise. At **Level 3**, validate remaining text with a blinded ablation eval (1–2 real tasks, 3 fresh isolated replicates each for full vs domain-only vs minimal root, pre-registered prune rule, transcript leak audit, separate judge model) and delete everything that fails the prune rule. *Cost: Level 2 reads all docs/configs; Level 3 runs 9+ isolated agent eval runs.*

> **History-to-Evals optimization loop** · Level 3 · *from `@theo`*
> Mine agent history across the fleet for recurring failure cases, extract them into a self-contained eval environment (skills, tools, system prompts, `AGENTS.md`/`CLAUDE.md`), confirm they reproduce the real-world failures, and iterate in parallel on prompts, skills, and tools to drive the eval score up. *Cost: very high—fleet history mining plus repeated parallel eval runs.*

---

## Specialized domains (3D, games & consumer growth)

*Skip this section unless the project involves 3D/game assets or consumer distribution.*

> **3D character asset pipeline (Blender `mcp`/`bpy`)** · Level 0 · *from 3D workflow notes*
> Teach agents the proper 3-stage character pipeline instead of generating raw game meshes in one shot:
> 1. **High-poly sculpt first:** Contiguous quads/subdivisions with reference boards to lock silhouette and style.
> 2. **Retopology & bake:** Project high-poly onto a camera-distance-appropriate low-poly mesh; bake normal/displacement maps. Explicitly remind the agent that the mesh *will be* skinned/rigged so it builds clean deforming edge loops and uniform quads at joints (elbows, knees, neck).
> 3. **Skinning & rigging:** Bind bones/weights, test many poses, and inspect seams and bend points to fix artifacts.

> **AI 3D animation: 7 physics settings & 2 loop checks** · Level 0 · *from `@maxt3chno` & breakdown*
> Lock in these 7 rules *before* generating keyframes:
> 1. Summarize locomotion biomechanics (walk/run mechanics) first.
> 2. Pin down numerical gait metrics per action (cadence, stride length, torso lean).
> 3. Apply real anatomical joint rotation limits (wrists, elbows, etc.).
> 4. Separate foot contact (floor-locked IK) from leg recovery (pelvis-driven FK).
> 5. Add opposite rotation of pelvis and torso plus horizontal head stabilization.
> 6. Add a shoulder → elbow → wrist time offset for natural follow-through.
> 7. Run automatic checks for foot sliding, joint snapping, and loop continuity.
>
> **Two loop pitfalls:** (a) Don't make the last playback frame identical to the first (causes a 2-frame stutter—end on the pose just before frame 1); (b) always preview from the **front** at `0.25x` speed to catch arm-through-torso clipping hidden from the side.

> **Consumer app distribution mechanics** · Level 0 · *from `@shankmurali`*
> Proven growth loops to consider when designing consumer features: shareable artifact grids (Wordle), referral storage/credits (Dropbox, PayPal), viral footers (Hotmail), platform seeding (Airbnb/Craigslist), streamer/creator loops (Among Us, Cal AI), annual shareable recaps (Spotify Wrapped), synchronized daily triggers (BeReal), live in-app events (Fortnite), invite-only scarcity (Clubhouse), and modding communities (Minecraft).

---

## Audit index

Every Level 2 and 3 audit, in one place.

| Audit | Section | Level | What it costs |
|---|---|---|---|
| Full UI unslop & consistency audit | Design and UI | 2 | Inspects all screens/components across desktop and narrow viewports |
| CI speedup & cost audit ("CI Win") | Codebase | 2 | Analyzes CI configs, logs, and benchmarks runner/parallelism changes |
| Open PR & issue triage audit | Codebase | 2 | Batched subagents (~30 at a time) reviewing all open PRs/issues |
| Agent compute & tool-call bottleneck audits | Prompting and agent workflow | 2 | Mines historical agent logs across the repo |
| Agent instructions & skills ablation audit | Prompting and agent workflow | 2 / 3 | Level 2: doc inventory & lint conversion; Level 3: 9+ isolated eval runs |
| Full codebase Slop Audit | Codebase | 3 | Reads every source & test file in full + adversarial verification agents |
| 10x Win Hunt (`10WH`) runtime perf audit | Codebase | 3 | Multi-agent profiling, isolated worktrees, stress benchmarks |
| Cost & latency audit (infra & DB) | Codebase | 3 | Multi-round swarm with adversarial checks & DB/billing analysis |
| Useless & flaky unit test purge | Codebase | 3 | 10× full test-suite runs + swarm classification of every test |
| Monthly adversarial red-team & defense | Security and compliance | 3 | Dedicated red-team probing and defensive automation setup |
| History-to-Evals optimization loop | Prompting and agent workflow | 3 | Fleet history mining + parallel iterative eval runs |

---

## Entry format (for whoever maintains this)

Each entry sits in its section, lowest level first:

> **Name** · Level N · *source*
> What it does and when to use it. How to run or apply it. For Levels 2 and 3, what makes it expensive.
