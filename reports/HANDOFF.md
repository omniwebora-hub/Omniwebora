# HANDOFF: Omniwebora website rebuild (read this first in a new session)

Last updated: 2026-10-29. Written so a fresh Claude Code session can continue without the previous chat.

## 0. Governing documents (in priority order)
1. `docs/governance/04_CLAUDE_CODE_GOVERNOR_MASTER_PROMPT.md`: the current master contract (gated: baseline → content lock → design → Higgsfield → build → SEO/a11y → QA → delivery).
2. `docs/governance/01_SOURCE_TRUTH_AND_DECISION_REGISTER.md`, `02_FINAL_CONTENT_AND_SITEMAP.md`, `03_MOTION_AND_VISUAL_SYSTEM.md`, `05_SCREENSHOT_AUDIT_AND_ACCEPTANCE_MATRIX.md`.
3. Earlier directives (superseded where they conflict): `docs/handoff/MASTER_CLAUDE_CODE_PROMPT.md` (Higgsfield hero rebuild) and the user's "critical creative direction correction" (restrained, credible, 80% architectural/editorial, 20% tech motion; no sci-fi). Oldest brief archived in `docs/handoff/archive/`.
4. Source of business truth: `reference/brochure/omniwebora_brochure_8pages.pdf` (rendered pages in `reference/brochure/pages/page-1..8.png`). Visual target: `reference/02_INTENDED_TARGET.png` (= `reference/target_hero/*`). Failed old hero: `reference/01_CURRENT_FAILED_RESULT.jpg`.
5. Owner instructions given in chat: **"The logo whatever is there already is fine"** (keep the three-loop mark; do not switch to the brochure's circular mark). Use **Higgsfield only** (no MuAPI). Never invent clients, metrics, testimonials, contact details. Preserve the approved hero, scroll film and closing pull-back.

## 1. Stack and commands
- Next.js 16.4.3 (App Router, Turbopack, static generation), React 19.3, TypeScript, CSS Modules, GSAP 3.15 (ScrollTrigger), Zod 4. Runtime deps: `gsap next react react-dom zod` only.
- Tests: Vitest (`tests/unit`), Playwright + axe (`tests/e2e`, runs `next start -p 3100` itself; needs `npm run build` first).
- Commands: `npm run dev` (3000) · `npm run build` · `npm start` · `npm run typecheck` · `npm run lint` · `npm test` · `npx playwright test`.
- Launch configs (`.claude/launch.json`): `omniwebora-dev` (3000), `omniwebora-prod` (`npm start -p 3200`). Use `preview_start` with these names; stop the prod server before `npm run build` (Windows file locks).
- QA scripts: `node qa/film.mjs [url] --sizes=1440x900 --steps=0.2,0.5,1 [--scan] [--reduced] --tag=x` (hero/film/scan screenshots) and `MSYS_NO_PATHCONV=1 node qa/shoot.mjs [url] --routes=/,/pricing --sizes=1440x900,390x844 --full --tag=x` (all routes; **MSYS_NO_PATHCONV=1 is required in Git Bash**). Screenshots → `qa/screenshots/` (gitignored).
- Lighthouse is installed only in the session scratchpad (not the repo). To re-run: `npm i lighthouse@13` in a temp dir; `CHROME_PATH` = Playwright chromium (`~/AppData/Local/ms-playwright/chromium-1248/chrome-win64/chrome.exe`). Reports go to `qa/lighthouse/*-final.report.{json,html}`.
- ffmpeg is not installed globally; for asset work install `ffmpeg-static` in a temp dir and pass `FFMPEG=<path>` to `scripts/cinematic/build_assets.py`.
- Git: branch `master`, **no commits yet**. Nothing has been committed, pushed or deployed. Do not commit unless the user asks.

## 2. Phase 1: hero rebuild (DONE, user-approved, PROTECT)
- Higgsfield (claude.ai MCP connector, tool prefix `mcp__7185dc62-...__`) generated:
  - H00 hero keyframe (GPT Image 2.5, job `a4c1fd66-3fbd-4f9c-a919-c51ccb7a6bab`), R01 pull-back (`0a40cbcc-643a-43a1-9bc4-972d5b166eb9`), D01 colonnade (`e0b0bcfa-0896-4389-97e6-95c52c8616bc`), A01 studio table for About (`6a9896a2-232b-461e-bbea-21d13dcd67b9`).
  - H01 push-in video (MiniMax H3, `2608f30c-c7cb-49d0-803a-fe1fb193a555`, accepted). Rejected: Kling dolly (`877879d3-…`, cube geometry drift) and Kling idle loop (`b224cf86-…`, camera panned).
  - Uploaded target reference media id `97522e60-52fe-4929-b094-c6db5bf7111c`. Credits: ≈ 600 → ≈ 549 (all cheap stills + three ~10-credit clips).
- Raw downloads: `assets/higgsfield/raw/` (gitignored, re-downloadable). Pipeline: `scripts/cinematic/build_assets.py` → `public/assets/cinematic/*.webp`, 56-frame sequence `public/assets/cinematic/h01/{lg,md}/fNNN.webp`, and `src/content/cinematic.generated.ts` (per-frame cube track).
- Hero implementation: `src/components/hero/Hero.tsx` (+ `Hero.module.css`): cover-fitted 16:9 "plate" computed with container units; logo on the cube core is real SVG; four glass panels positioned relative to the tracked cube (`src/content/heroWorld.ts`); CSS-only intro reveal (LCP-safe "dawn" overlay instead of a filter on the LCP image). `HeroCinema.tsx`: GSAP ScrollTrigger scrubs one timeline over the sticky hero (`--film-length: 115vh`), canvas frame sequence with adjacent-frame cross-blend, camera-matched logo + panels, staged frame loading (coarse frames after load, the rest on first scroll), pointer parallax, `data-film`, `data-frames`, `data-progress` attributes for tests. Film only for `(min-width:1024px) and (min-aspect-ratio:5/4) and (prefers-reduced-motion:no-preference)`; mobile = stacked layout with portrait crop.
- Film hand-off: the section after the hero (`ServicesShowcase`) has a negative top margin in film mode so its heading rises over the last frame.
- Closing scene: `src/components/sections/FinalInquiry.tsx` + `PullbackMotion.tsx` (R01 image, scrubbed scale-down).
- Fonts: Newsreader display cut self-hosted (`src/app/fonts/newsreader-display-500-latin.woff2`, 24 KB, OFL in `src/app/fonts/Newsreader-OFL.txt`), Hanken Grotesk via next/font/google.
- Phase 1 measured (before Phase 2 changes): Lighthouse desktop home 95 (LCP 1.46 s, TBT ~0, CLS 0); mobile home 86 (LCP 4.06 s simulated, TBT ~75 ms, CLS 0); interior 93–95; a11y 100. e2e 47/47 at that time.

## 3. Cleanup already done (audited, project-local only)
Inventory with byte sizes: `reports/removed_inventory.txt`. Summary:
- Removed the failed R3F engine (`src/components/3d/*`, old HeroStage/HeroFallback/PanelVignette, `lib/heroStore.ts`, `lib/quality.ts`) and deps `three @react-three/fiber @react-three/drei @react-three/postprocessing postprocessing @types/three`.
- Removed MuAPI: `.mcp.json` (only had muapi), `scripts/launch-claude-with-muapi.ps1`, `MUAPI_KEY` from `.env.example`. **NOT removed (secrets, user must act): a plaintext MuAPI key in `.claude/settings.local.json` and `.env.local` → tell the user to revoke/rotate it and delete those lines.**
- Removed obsolete QA probes (`qa/interact.mjs`, `probe.mjs`, `states.mjs`), old Lighthouse reports and screenshots, superseded docs (`docs/design-direction.md`, `interaction-storyboard.md`, `asset-manifest.md`, `qa-report.md`).
- Phase 2 removals: old `/services*` and `/process` routes, `InquiryForm`, `ContactForm`, `HomeSections`, `ProcessThread`, `WorkConcepts`, `illustrations/*` (ServiceArt, ConceptArt), `content/services.ts`, `content/process.ts`, `content/work.ts`, `PreviewFrame`. 308 redirects added in `next.config.ts` for old URLs.

## 4. Phase 2: governance rebuild (IMPLEMENTED; QA IN PROGRESS)
### Gate docs written
`reports/BASELINE_AUDIT.md`, `reports/PRESERVATION_MAP.md`, `reports/CONTENT_DECISIONS.md`, `content/FACT_REGISTER.md` (F01–F26 with brochure page refs), `content/CONTENT_MATRIX.md`, `design/EXPERIENCE_SYSTEM.md`, `design/ROUTE_STORYBOARDS.md`.

### Content layer (`src/content/`)
- `solutions.ts`: six families (`web-development`, `mobile-apps`, `custom-software`, `ai-automation`, `cloud-integrations`, `enterprise-platforms`) with H1, lede, needs, brochure capabilities, scope questions, FAQs, CTA, `inquiry` value, `preview` kind; `heroCategories` (the 4 hero labels from the approved design); `brochureServices` (22 lines, p.6); `evolution` (p.3).
- `pricing.ts`: all 13 tiers exact (p.2 web ×6, p.5 software ×3, p.4 enterprise ×4), `enterpriseMatrix` (17 rows), `PRICE_DRIVERS` (p.7), `PRICING_DISCLAIMER` (p.8, verbatim), `formatInr`/`formatBand` (Indian grouping: ₹1,00,000; lakh notation). Only legible inclusions; `withheld` counts garbled bullets.
- `approach.ts`: seven stages Discover→Scale (p.7) with typical deliverables and artefact kind.
- `industries.ts`: 6 contexts (professional services marked as editorial proposal; healthcare caution).
- `principles.ts`: 4 proposed principles (About). `navigation.ts`: Solutions (mega) · Industries · How We Work · Work (Work, Concept Lab) · Pricing · About + "Start a Project". `searchIndex.ts`, `site.ts` (`brochureTagline: "Innovate. Build. Transform."`).

### Routes (all static except `/api/inquiry`)
`/` · `/solutions` · `/solutions/[slug]` ×6 · `/industries` · `/approach` · `/pricing` · `/work` · `/concept-lab` · `/about` · `/contact` · `/thank-you` (noindex) · `/privacy` (draft, noindex) · 404.

### Components (each route has its own signature interaction)
- Home (`src/app/page.tsx`): Hero (protected) → `ServicesShowcase` (now 6 solutions, heading "What can we build together?") → `home/HomeChapters.tsx`: `FrictionChapter` (WorkflowShift slider: disconnected→connected), `EvolutionChapter` (EvolutionSelector), `IndustriesChapter`, `ConceptChapter` (live ApprovalDemo), `ProcessChapter` (StageExplorer compact), `InvestmentChapter` (ScopePicker) → `FinalInquiry` (protected visual; CTAs "Start Your Project" / "Explore Pricing").
- Solutions: `solutions/CapabilityMap.tsx` (+ `GoalFilter`), `SolutionTemplate.tsx` (shared lower sections; tone light/dark), `ResponsiveBrowser` (web), `PhoneJourney` (mobile), `ModuleConsole` (software), `AutomationRunner` (AI, dark), `TopologyMap` (cloud, dark), `LayerExplorer` (enterprise); `pricing/TierList.tsx` on web/software/enterprise pages.
- Pricing: `pricing/PricingDesk.tsx` (tablist tracks, all tiers in HTML, `#websites|#software|#enterprise` deep links, enterprise matrix), `pricing/ScopeGuide.tsx` (rule-based match to brochure tiers, never a computed price; hands summary to contact via `sessionStorage["omni:scope"]` and `/contact?from=pricing`), FAQPage JSON-LD.
- Concept Lab: `demos/CommerceDemo.tsx`, `BookingDemo.tsx`, `ApprovalDemo.tsx` (shared `demo.module.css`, `labs.module.css`), each labelled "Illustrative demonstration · Not client work", with Reset.
- Approach: `approach/StageExplorer.tsx` (7-stage rail, HTML artefacts, arrow keys).
- About: `about/ArtefactDesk.tsx` on the A01 studio-table still (4 artefacts ↔ 4 principles), 22-line capability index, stages, audiences.
- Industries: `industries/IndustryWorkstation.tsx`.
- Contact: `contact/BriefStudio.tsx` (steps: need → situation/timing/budget → details → review; live summary aside; prefill from `?service=` incl. legacy values and from the scope guide; posts JSON to `/api/inquiry` with `brief` summary; navigates to `/thank-you` only on `res.ok && body.ok`; otherwise shows the server message, e.g. 503 `transport_unconfigured`).
- Shared: `lib/tabKeys.ts` (arrow-key tabs), header mega-menu (`layout/Header.tsx`, closes on Escape/outside click/route change), footer (`layout/Footer.tsx`).
- Inquiry backend extended: `lib/inquiry/options.ts` (8 services, situations, timelines, brochure budget bands, `SHOW_BUDGET_FIELD = true`), `schema.ts` (+`situation`, `brief`), `transport.ts` (brief in email, escaped). Still honest 503 when no transport env vars.
- Analytics events (no provider configured): `nav_service_click`, `pricing_track_select`, `scope_guide_complete`, `contact_start`, `contact_submit_success`, `demo_open`, `project_cta_click`, plus legacy ones (`src/lib/analytics.ts`).

### Verified so far in Phase 2
- `npm run build` ✓ (23 static pages), `tsc` ✓, `eslint` ✓, unit tests 33/33 ✓.
- `qa/shoot.mjs` on all 17 routes at 1440×900 and 390×844: one H1 each, no horizontal overflow, no console/HTTP errors. Full-page screenshots: `qa/screenshots/g1-*` (**not yet visually reviewed**).
- Playwright: 63 passed, **9 failed**, 8 skipped (device-specific). Failing (seen): contact brief "no fake success" flow (desktop+mobile), pricing scope-guide → contact hand-off (desktop+mobile), axe on `/about` (mobile); four more not captured in the truncated output. Status of the fixes is tracked in §6.

## 5. Open items for the owner (do not invent)
Final logo approval (brochure circular mark vs site three-loop mark; user currently says keep site mark) · legal name, email/phone/address, domain · whether brochure prices and plan names are current, GST/hosting/domain inclusion · approved case studies/testimonials · mailbox/CRM for enquiries (`RESEND_API_KEY` + `INQUIRY_TO_EMAIL` + `INQUIRY_FROM_EMAIL`, or `INQUIRY_WEBHOOK_URL`) · approved privacy text (`site.privacyPolicyApproved`) · `NEXT_PUBLIC_SITE_URL` and `NEXT_PUBLIC_ALLOW_INDEXING=true` on the production domain only · rotate the exposed MuAPI key.

## 6. Progress log (append below)
- 2026-10-29: Handoff written. Next: diagnose and fix the 9 failing e2e tests → visual review of `g1-*` screenshots and fixes → Lighthouse on new routes → write Gate 7 reports (`DELIVERY_SUMMARY`, `CONTENT_APPROVAL_CHECKLIST`, `ASSET_AND_MODEL_CLEANUP`, `SEO_AUDIT`, `PERFORMANCE_AUDIT`, `FORM_DELIVERY_TEST`, `BROWSER_VISUAL_QA`) and `assets/ASSET_MANIFEST.md`; update README and CLAUDE.md.
- 2026-10-29 (later): Fixed the 9 e2e failures. 4 were test bugs (clicking text spans that sit under transparent radio/checkbox inputs → now `getByRole(...).check()`; a `role="alert"` locator that also matched Next's route announcer → filtered by text). 5 were real a11y defects: white-on-gold annotation chips (now #7a5b28) on /about and /approach artefacts, and horizontally scrolling tables without keyboard access (now `tabIndex=0 role="region" aria-label`) on /solutions, /pricing, /solutions/enterprise-platforms and the booking demo. Also fixed: navy-on-navy header on the dark pages (/solutions/ai-automation, /solutions/cloud-integrations added to `DARK_HERO_ROUTES` in Header.tsx). Result: build ✓, tsc ✓, eslint ✓, unit 33/33, e2e all passing (8 device-specific skips). Visual review of all routes at 1440 and 390 done (contact grids in `qa/screenshots/g1-top-grid*.jpg`, `g1-mobile-grid.jpg`).
- 2026-10-29 (later): Lighthouse fixes: contact CLS 0.241 → 0 (BriefStudio server-rendered as the Suspense fallback; URL prefill via `BriefStudioFromUrl`); home weight 994 → 713 KiB (`cv-auto` on new home chapters, lighter evolution background); heading-order fixed on /approach and /solutions. Scores: interior mobile 99–100, home mobile 83–86 (LCP ≈ 4.1 s simulated), home desktop 93–96. e2e 72 passed / 8 skipped; unit 33/33. NEW: `qa/form-delivery.mjs` proves real delivery through a local webhook (success → payload incl. structured brief → /thank-you; webhook 500 → honest error). Next: Gate 7 reports + asset manifest + README.
- 2026-10-29 (final for this session): Gate 7 delivered. Written: `reports/DELIVERY_SUMMARY.md`, `CONTENT_APPROVAL_CHECKLIST.md`, `ASSET_AND_MODEL_CLEANUP.md`, `SEO_AUDIT.md`, `PERFORMANCE_AUDIT.md`, `FORM_DELIVERY_TEST.md`, `BROWSER_VISUAL_QA.md`, `assets/ASSET_MANIFEST.md`; README, CLAUDE.md and `docs/architecture.md` rewritten; stale docs corrected. Titles shortened to ≤ ~60 chars. Final build: build ✓, tsc ✓, eslint ✓, Vitest 33/33, Playwright 72 passed / 8 skipped / 0 failed, `qa/form-delivery.mjs` 2/2. Higgsfield balance 555.

## 7. Where to pick up next
1. Owner items in `reports/CONTENT_APPROVAL_CHECKLIST.md` (logo files, contact/legal, domain, price confirmation, privacy text, mailbox/CRM, MuAPI key rotation). When answers arrive: edit `src/content/site.ts` / `pricing.ts` and flip the `verified` / `confirmed` flags; set env vars; re-run all tests.
2. Optional performance work if field data shows mobile home LCP > 2.5 s (see `reports/PERFORMANCE_AUDIT.md` "next steps").
3. Cross-browser check on real Safari/iOS and Firefox (only Chromium was available).
4. Commit (only when the user asks): suggested first commit includes everything except gitignored raw media/screenshots/lighthouse HTML.


### 2026-10-29: Phase 3 Solutions pilot (IMPLEMENTED, awaiting owner review)
- Plan: `design/IMMERSIVE_PLAN.md` §7–§9 (§9.1 is the as-built chapter table).
- Higgsfield: 3 keyframes (S00/S01/S02, GPT Image 2.5 4K) and 2 clips (S10/S11, MiniMax H3), all accepted first time with no retries. Balance went from 555 to 518.25, so **36.75 credits** were used. Ledger: `assets/ASSET_MANIFEST.md`.
- Code:
  - `src/components/film/SolutionsFilm.tsx`: sticky stage, chapters, dolly, steps.
  - `src/components/film/frames.ts`: FrameSet.
  - `src/components/film/FlatOnly.tsx`: `useFilmMode` and the mobile fallback.
  - `src/app/solutions/page.tsx` and `chapters.module.css`.
  - `scripts/cinematic/build_film.py` writes `src/content/film.generated.ts`.
  - `ResponsiveBrowser` and `ModuleConsole` gained `embedded` and controlled props.
- QA:
  - `node qa/solutions-film.mjs` scrubs forward and back at 1440×900, 1100×760, 1920×1080 and 390×844, plus `--reduced`. It reports no console errors, no 4xx and no overflow.
  - `node qa/solutions-interact.mjs`: the wall UIs are clickable, the user override works, and the `#business-software` deep link and refresh land on the lit console.
  - Screenshots are in `qa/screenshots/solutions/`.
- Tests: `npm run check` green (tsc, eslint, Vitest 33/33, build); Playwright 72 passed / 8 skipped.
- NOT done (waiting for pilot approval): the other four solution rooms, the Home 5-beat narrative, the other wings and nav transitions.

### 2026-10-29: Phase 3 / Gate 1 performance and Gate 3 start (IN PROGRESS, session hit its usage limit)
Owner feedback: the hero is smooth; Solutions had small jumps at the room joins, and the interface "pops" onto the board.

**Root causes (measured, not guessed):**
- Earlier QA ran on SwiftShader (software rendering). Real Chrome on this laptop uses the Intel UHD iGPU (`qa/perf/gpu-check.mjs`).
- v0 drew the raw scroll position with no easing (the hero uses GSAP `scrub: 0.6`). Its 64 sparse frames gave visible steps.
- Chrome kept re-decoding discarded `<img>` frames: 1.2–1.8 s of `Decode LazyPixelRef` per run, worst frames 66–83 ms (`qa/perf/results/v0-baseline-*.json`).
- The join flash: a timed 0.35 s still crossfade showed the previous room. The CDP screencast captured it (`qa/perf/joins_solutions_motion_before/strip-enter-web.png`).
- Other GPU-side stalls: hardware decoder start-up and first upload of each 2560px still.

**Fixes (built, running on :3200):**
- `src/components/film/engine.ts` (FilmEngine) runs one eased rAF loop (τ 0.16 s) that idles when settled. It caches layout, writes styles only on change, and never re-renders React per tick.
- Camera moves now use short-GOP H.264 scrubbing at 158 frames per clip: `v1600.mp4` / `v1280.mp4`, CRF 25, keyint 8, from `build_film.py`. `qa/perf/seek-bench.mjs` measured ~5 ms p50 seeks on the Intel iGPU. `?engine=frames` gives the ImageBitmap windowed fallback.
- Media loads one segment at a time in idle time and is released when distant. Stills use srcset plus `will-change: opacity`.
- Joins are fully scroll-driven. The still is swapped while the clip covers it; the interface fades in over the first 5% of a hold; the dolly runs 5–30% in and 72–95% out. Camera-move chapters went from 135 to 170svh.
- Verified with `qa/perf/join-check.mjs --motion` plus `join_diff.py`: there is no flash at either join after the fix (`qa/perf/joins_solutions_motion_after/strips.png`).
- The full benchmark matrix (1920/1440/1100, CPU 4×, cold cache, headed 128 Hz, frames vs video) was still running into `qa/perf/results/*.json` and `matrix.log`. Ignore `v0-baseline-*-headed.json`: it ran on the new build.

**Gate 3 (six rooms): generated so far** (reference = H00 plus a room still):
- Keyframes accepted (GPT Image 2.5, 4K), saved in `assets/higgsfield/raw/`:
  - S03 Mobile niche `24a8e902-d7b8-4748-97ab-317aa95f34bc`
  - S04 AI study `ec18cd04-2cb0-4046-9732-ffb4ea8753d2`
  - S05 Cloud glass room `3ef46034-f16c-4af2-909f-4933e7757799`
  - S06 Enterprise mezzanine `2541bc16-25c7-4131-9adb-60ebd65d66bc`
- Clips submitted (MiniMax H3, 6 s; download with `jobs_wait`):
  - web→mobile `c74608e8-ad32-42a2-9b15-95f055440893`
  - mobile→ops `a383fef7-f45f-4641-8b32-4043e8d44047`
  - ops→ai `7010091e-31a8-4a92-bac0-a403e52bf6dd`
- NOT yet submitted (rate limit 429; max 3 concurrent): ai→cloud (start S04, end S05, truck right past the bookshelf) and cloud→enterprise (start S05, end S06, crane up to the mezzanine).
- New room order: Websites → Mobile → Business software → AI → Cloud → Enterprise. S11 (web→ops) is superseded.

**Next:**
1. Download the clips and add the segments to `build_film.py`.
2. Add embedded and controlled-step props to PhoneJourney, AutomationRunner, TopologyMap and LayerExplorer, like ModuleConsole.
3. Turn SolutionsFilm into a ROOMS config and add the per-room copy.
4. Point the nav mega-menu at the room anchors: `/solutions#websites`, `#mobile-apps`, `#business-software`, `#ai-automation`, `#cloud-integrations`, `#enterprise-platforms`.
5. Then Gates 4–10 (Home, Industries, Concept Lab, Pricing, About, Contact).

### 2026-10-29 (later): owner facts, six-room gallery, performance, display interfaces
**Owner facts applied** (`content/FACT_REGISTER.md` O01–O05):
- Six services only: Digital Marketing added, Cloud removed, AI renamed Business Automation, with redirects for the old slugs.
- No currency anywhere. A unit test enforces this outside the fictional demo shops.
- Website plans are Basic / Standard / Premium, details pending, in `src/content/pricing.ts` and `components/pricing/PlanBoard.tsx`.
- The brief's "plan in mind" replaces budget bands.
- `/work` is deleted and redirects to Concept Lab. The nav is Solutions · Industries · How We Work · Concept Lab · Pricing · About.
- Home is slimmed to hero → services → stages → closing.
- How We Work has a personalised `JourneyPlanner` covering business model × wants → seven stages → brief.

**Gate 1 performance** (Intel UHD iGPU, which real Chrome uses here; earlier QA was SwiftShader):
- Engine `src/components/film/engine.ts`, eased τ 0.16 s.
- Short-GOP H.264 scrubbing, `v1600`/`v1280` per segment, 158 frames, CRF 25, keyint 8.
- Media is prepared in idle time and released when distant.
- Joins are scroll-driven; there are no timed fades, which were the "jump" the owner saw.
- Interfaces on the walls never scroll themselves, so the wheel always moves the page.
- Measured on six rooms:
  - Slow pass: 0.5–0.8% frames over budget.
  - Fast pass: 0.2%, zero long animation frames.
  - Reversal: 0.2%.
  - Image decode during scroll fell from 1.8–2.4 s to 0.08–0.3 s.
  - Seeks: p95 6.6 ms.
  - Zero blank or fallback frames.
  - Decoded media stays at or under 41 MB.
- Tools:
  - `qa/perf/scroll-bench.mjs`
  - `seek-bench.mjs`
  - `join-check.mjs --motion` + `join_diff.py`
  - `wheel-over-screen.mjs`

**Solutions gallery** (`src/components/film/SolutionsFilm.tsx`, `src/content/gallery.ts`, `src/app/solutions/page.tsx`):
- Order: gallery entrance → Websites → Mobile (redesigned smartphone S03b) → Custom software → Business automation (S04) → Digital marketing (S07 campaign studio) → Enterprise (S06 mezzanine) → finale out to the terrace (S08, clip S17).
- In the finale, the facade's six lit windows are links back into the rooms.
- Display interfaces live in `src/components/displays/` (WebDisplay, PhoneApp, OpsDisplay, FlowDisplay, CampaignDisplay, PlatformDisplay). They are designed at display resolution with general, any-business content.
- The detail pages and the mobile layout keep the full demos in `src/components/solutions/*`.
- Rebuild only changed clips with `ONLY=id1,id2 FFMPEG=… python scripts/cinematic/build_film.py`.

**Higgsfield job IDs (this phase):**
- Keyframes:
  - S03 `24a8e902` (superseded)
  - S03b `694c932f`
  - S04 `ec18cd04`
  - S05 `3ef46034` (unused: cloud removed)
  - S06 `2541bc16`
  - S07 `2e575f4b`
  - S08 `46a477a5`
  - S08n `3d87175e`
  - H02 `1c281dee`
  - P01 `48ecb4a2`
  - P02 `73740f1f`
  - P03 `93dbc900`
  - L01 `362a692d`
  - C01 `04e08202`
- Clips:
  - S12 `c74608e8`, S13 `a383fef7` (superseded)
  - S12b `317bcd90`, S13b `4e2e35a0`
  - S14 `7010091e`
  - S15 `e4afc822`
  - S16 `da49600a`
  - S17 `bc64a134`
- Balance went from 437 to about 366 before the Pricing/Contact images.

**Next:** Home film (H02 product wall + facade + S08→S08n time-of-day), Pricing scope atelier (P01→P02→P03), Concept Lab overhead studio (L01), Contact pavilion (C01), then Industries and About.

### 2026-10-29 (evening): every page cinematic; owner revisions
**Owner revisions applied:**
- Content on every display is general (any business). The fictional brands and one-sector examples are gone.
- The phone room was regenerated as an unmistakable smartphone (S03b plus clips S12b/S13b).
- Every board now runs a purpose-built interface for its device (`src/components/displays/*`).
- Legibility pass: all chapter copy sits on solid cards (no text on imagery). Sizes and contrast went up, and the displays use the site's Hanken Grotesk.
- Concept Lab is removed: route, nav, footer, sitemap and the demo components. `/concept-lab` and `/work` redirect to `/solutions`.
- Pricing: Basic / Standard / Premium apply to Website only. Every other service shows "Quoted on your requirements" cards, built from that service's scope questions.
- "Start a Project" is now "Contact Us" everywhere, including the protected hero's button label.
- Solutions menu: a 3×2 grid with a thumbnail of each room. Every item opens its exact room (`/solutions#slug`). "Walk the gallery from the start" scrolls to the top even when you are already on /solutions.
- Landing hero is slower and smoother: film length 115vh → 175vh, GSAP scrub 0.6 → 1.1.

**Pages built on the reusable `CinemaFilm`** (`src/components/film/CinemaFilm.tsx`: blocks + clips + stills + plate-space overlays, `data-show` fades, `dolly` / `dollySteps` / `frame`):
- Home (`components/home/HomeFilm.tsx`):
  - hero end → through the glass core (H10) → product wall (one booking #1042 across phone, tablet and wide schedule; storyboard strip)
  - → out to the terrace (H11), where the six lit windows link to the rooms
  - → sunset to night (H12) while the seven stages advance
  - → protected FinalInquiry
- Pricing (`components/pricing/PricingFilm.tsx`):
  - the scale model grows Basic → Standard → Premium (P01, P10, P11), with plan cards and a scale indicator
  - then PlanBoard (other services quoted on requirements), scope guide and FAQ
- Contact (`components/contact/ContactFilm.tsx`): terrace → along the terrace at dusk (C10) → the brief card beside the lit pavilion.
- Industries (`components/industries/CityFilm.tsx`, uses FilmEngine directly):
  - a 2.5D pan across a 21:9 dusk city panorama (I01)
  - six district markers, each with an example-use-case card
- About (`components/about/StudioFilm.tsx`): top-down drafting table (A10). Discovery notes, then a pencil wireframe on the paper (multiply blend), then the live booking screen on the tablet.

**QA:**
- `node qa/page-film.mjs <base> / /pricing /contact /industries /about`. Set `MSYS_NO_PATHCONV=1` in Git Bash.
- 0 console errors / 4xx on every page.
- Unit tests 33/33.
- Playwright: all pass after the Home showcase test was replaced with a Home-film test.

**Higgsfield (this round):**
- Keyframes:
  - S03b `694c932f`, S08 `46a477a5`, S08n `3d87175e`
  - H02 `1c281dee`
  - P01 `48ecb4a2`, P02 `73740f1f`, P03 `93dbc900`
  - L01 `362a692d` (now unused)
  - C01 `04e08202`, I01 `7e0ad822`, A10 `3391be01`
  - Uploaded hero end frame: media `3b1d617b`
- Clips:
  - S12b `317bcd90`, S13b `4e2e35a0`, S17 `bc64a134`
  - H10 `13c98689`, H11 `22405644`, H12 `94769c42`
  - P10 `a4cb7781`, P11 `b7c4dfd4`
  - C10 `0894ebdf`

**Pending from the owner:**
- Website plan inclusions (Basic / Standard / Premium).
- Company details: location, contact email, legal name.
- Confirmation of the Digital Marketing capability lines.

### 2026-10-29 (late): owner feedback on legibility, menu, About
- **No boxes over scenes.** Film chapter copy is minimal: kicker, title, one story line ("On the wall" / "On the table") and the action. It is white type on a soft left-edge shade (`chapters.module.css` "Minimal chapter copy").
  - Closing texts over the pool (Solutions finale, Home services) use dark ink with a light halo and a shapeless glow, kept below the window labels.
  - Gold-on-image kickers are gone.
  - The Contact brief stays a white card (it is a form).
- **Solutions mega-menu:** `.nav ul { display:flex }` was overriding the grid. It is now a 3×2 grid with each room's picture above its name; every item goes to `/solutions#slug`.
- **Website wall:** the phone is centred and the enquiry card sits to its right.
- **About** is now continuous: studio worktable (A01) → clip about-in (`85d672fc`) → top-down drafting table with sketch → app → clip about-out (`f1256b5c`) → dusk pavilion with a "Contact us" invitation.
- **Industries cards:** the same minimal treatment, showing two module lines.

### 2026-10-30: finished the owner's open feedback, How We Work film, page transitions (session 4)
The owner's instructions were recovered from the previous transcript (`~/.claude/projects/…/2aba53c0-….jsonl`, user turns and queued messages). Done this session:

**Owner feedback, verified in screenshots at 1440×900 (`qa/page-film.mjs`, `qa/spot-shots.mjs`):**
- **No boxes over scenes.**
  - The left-edge shade behind chapter copy (`chapters.module.css` `.panelWrap::before`) is now feathered top and bottom. Before, its straight edges showed as a dark box sliding in and out between chapters.
  - Home "Beyond launch" was a dark card. It is now white type on a feathered shade (`HomeFilm.module.css` `.nightWrap`).
- **Copy no longer crosses the scenes.**
  - Chapter copy fades with its chapter: in over the last 60% of entry, out over the first 30% of exit. The fade uses CSS scroll-driven animations: `view-timeline: --chapter` on `.hold`/`.outro`, and keyframes `chapterCopy`/`homeCopy`.
  - It is wrapped in `@supports (animation-timeline: view())`. Without that support the copy simply scrolls, as before.
  - This fixed "Six services, one building" sliding over the window labels, and similar overlaps on every film page.
- **The camera never frames past the edge of a plate.**
  - `CinemaFilm` `zoomTo` now clamps the camera position. A grey band had appeared on About when the camera pushed in to the paper.
  - About's drafting-table chapter has its own `frame`, so the sketch sits clear of the copy.
  - The About tablet's empty lower half now shows a booking summary (`IdeaWall.tsx` `IdeaTablet` step 3).
- **Industries pan bug.** The panorama was allowed to pan 30% of the viewport beyond its left edge, showing the navy background. The pan is now clamped at the edge.
  - The card takes the side away from its district, set through `data-side` on the film root. The shade follows the card.
- **No blink at hold-to-hold joins.** `CinemaFilm` now carries an overlay across a join when it was already showing in the previous hold.

**How We Work is cinematic ("the planning table").** Built from the unused Higgsfield still L01 (top-down glass table, two tablets and a laptop). No new generation was needed.
- Chapters, all film-only except the first: `table` (wide), `trade` (push to the left tablet: what you do), `wants` (laptop: up to three), `stages` (right tablet: the seven stages written for your business, advancing with the scroll), `send` (wide, with a CTA).
- The table and the full planner below share one selection:
  - `src/content/planner.ts` holds TRADES, WANTS and `planFor()`.
  - `src/components/approach/plannerState.tsx` holds `PlannerProvider`, `usePlanner` and `useSendPlan`.
- The full planner, `JourneyPlanner`, now uses both. On phones and with reduced motion the page is the intro plus the full planner.
- Files: `src/components/approach/PlanFilm.{tsx,module.css}`, `src/app/approach/page.tsx`.
- QA: `node qa/plan-table.mjs` runs choose → plan → shared planner → brief hand-off. **7/7 PASS.**

**Page transitions.**
- `<ViewTransition default="page">` from React 19.3 wraps the page content in `layout.tsx`.
- The page you leave fades and eases slightly forward (260 ms). The next fades in (420 ms).
- The header is its own transition layer, so it stays on top.
- Reduced motion turns the transition off. Browsers without the API swap the page as before.
- **Bug fixed along the way.** `<html>` lacked `data-scroll-behavior="smooth"`, so Next's scroll-to-top on navigation ran as a smooth scroll and overshot: pages opened 1000–5500 px down. The attribute is now set.
- QA: `node qa/route-transitions.mjs` checks four nav hops, back, and the mega-menu deep link. **PASS:** every page opens at 0 and a transition ran each time.

**Tests:**
- build ✓, tsc ✓, eslint ✓, Vitest 33/33.
- Playwright: **68 passed / 8 skipped / 0 failed**, including axe on every route.
- The site-search e2e test now retries Ctrl+K until hydration; the shortcut works, but the test pressed it too early.
- `qa/shoot.mjs`: all 10 routes at 390×844 and 1440×900 have one H1 and no overflow.

**Scroll benchmark** (`qa/perf/scroll-bench.mjs`, Intel iGPU):
- /approach: frames over budget 0.1% / 0% / 0.1% (slow, fast, reverse); no LoAF.
- /about: 0.8% / 0.9% / 0.5%; 1–2 non-blocking LoAFs; 0 blank or fallback frames.

**Higgsfield (important for the next session).**
- The connector that generated everything (tool prefix `mcp__7185dc62-…`, with generate_image, generate_video and jobs_wait) was **not attached** to this session.
- The connector that was attached, "Higgsfield AI" (`claude-mcp.higgsfield.ai`, prefix `mcp__00515886-…`), can only import Claude Motion videos and read the balance. It cannot generate.
- The owner turned a connector on mid-session. Connector changes load on the next turn, so check `session_connectors_status` first.
- Balance: 246.25 credits.

**Next:**
1. If generation is available, give How We Work its own establishing shot and one camera move into the table. Keep the same chapters; the clip goes in as a `seg` before `trade`.
2. Contact "C4" (owner directive phase 2): subtle scene feedback as the brief fills in. Not built.
3. Owner items are unchanged (`reports/CONTENT_APPROVAL_CHECKLIST.md`): website plan details, company details, Digital Marketing lines, mailbox.

### 2026-10-30 (later): owner review: hero, transitions, text motion, scenic continuation (session 4, part 2)
**Higgsfield CLI set up** (owner request): `npm i -g @higgsfield/cli` (v1.2.2), `higgsfield auth login` (owner signed in), workspace `db034276-…` selected, 246.25 credits. Skills installed with `npx skills add higgsfield-ai/skills` into `.agents/skills/` (symlinked in `.claude/skills/`). Generate with `higgsfield generate create <model> … --wait` (e.g. `minimax_h3`, `kling3_0`, `seedance_2_5`, `gpt_image_2_5`). Nothing generated yet this session.

**Hero** (owner: "clumsy… keep the theme, make it a tech-solution feel"): six service nodes on an orbit around the crystal, each wired into the core (gold wires with travelling light, a glowing port at each node); hover/focus opens the room's live preview above the node; nodes size to their text and grow outward from the crystal (anchored at their inner edge, `innerEdge()`); taglines hide under 1366 px. Mobile: two-column node grid. The push-in, parallax and camera-matched growth are unchanged.

**Hero → Home film** (owner: "the same crystal comes again without any transition"): the Home film now overlaps the hero's last viewport, stays invisible while it rises, and appears on the exact last frame (same focal point and over-scan as the hero plate), so the camera simply carries on into the crystal. The arrive copy fades in only after the cut.

**Text motion** (owner: "text going up is weird… let it vanish or something"): all chapter copy now dissolves in place: during a chapter's entry/exit it is moved against the scroll by exactly the scroll distance while it fades (`chapterCopy`, `homeCopy`). Industries intro dissolves in place too.

**Industries cards** (owner: "near the marked one, on the water, not over the buildings"): the card sits on the water below its marker with a leader line, follows the marker during the pan, dissolves between districts.

**Home stages** (owner: image 4 "not good"): the boxed chips became a light rail across the water (gold line, seven nodes, done/now states).

**Scenic continuation** (owner: "static pages after the scenic animation all look bad… everything continuous"): `src/components/sections/Scenic.tsx` wraps everything below the film on Industries, How We Work, Pricing, About and Solutions. A scene from the page's film stays behind (settling slowly as you scroll); sections are frosted sheets with open scenery between; CTA bands sit on the scene; the film's last frame **crossfades** into the scene (the scenic layer starts one viewport early with its backdrop held still and fading in). Footer: the night terrace behind a navy gradient.

**Tests:** build ✓, tsc ✓, eslint ✓, Vitest 33/33, Playwright all passing on re-run (the hero node click test now retries a click that lands during hydration). Axe had flagged text on translucent sheets (axe ignores the scene behind): sheets are now 0.93 / 0.84 opaque and CTA bands use a feathered shade.

**Not done:** new Higgsfield footage (CLI is ready). Candidates: a How We Work establishing move into the planning table; a dedicated detail-page treatment for `/solutions/[slug]` (those pages are still the earlier static layout).
Final run this pass: Playwright **68 passed / 8 skipped / 0 failed**, Vitest 33/33. The axe spec now waits for finite load-in animations to finish before scanning (`settle()` in `tests/e2e/a11y.spec.ts`); a disabled "Next" in the phone demo got readable contrast.

### 2026-10-30 (night): new Home, scenic chapters everywhere, footer scene (session 4, part 3)
Owner: "I don't like the scene… remove the crystal… one continuous meaningful story… more scenes… the white sheets scrolling up are bad: make the scene itself portray it… footer too… Industries got worse, fix only the intro text."
- **Home rebuilt from scratch** (`design/HOME_SCRIPT.md`): one CinemaFilm from the first frame. The Omniwebora building on the terrace is first a luminous drawing (hero, H1), becomes a study model, is built, and lights up at golden hour; its six bays are the six services (links into their rooms). Then in through the centre bay (H11 reversed) to the product wall, back out, sunset → night with the stage rail, and the invitation at night. Crystal hero, push-in film, FinalInquiry and PullbackMotion removed (files deleted; heroWorld.ts kept for the unit test).
- **No content sheets**: the Scenic wrapper is gone. Sections that films now tell are `flat-only` (phones/reduced motion). New in-place chapters: About (what we solve, six services, seven stages, who we work with, then the invitation), How We Work (working together, questions, then send), Pricing (every other service, eight drivers, scope guide on a form card, questions). Industries closes inside its film ("Talk about your workflow"). `FilmOnly`/`FlatOnly` keep interactive tools single in the DOM.
- **Footer**: a scene. Wide screens: `main` lifts away to reveal the sticky footer underneath (it never scrolls up); a seamless Higgsfield night loop plays only while revealed (`FooterScene.tsx`).
- **Industries**: card placement reverted to the earlier side-card version; the intro is pinned (sticky) and dissolved by the engine (JS), no CSS scroll timeline.
- CinemaFilm dolly now only pushes in (`z ≥ 1`); bug where a large dolly target zoomed out and showed an edge.
- Tests: Playwright 67 passed / 7 skipped / 0 failed; flat-layout tools are tested with reduced motion; Home film test walks every chapter. `qa/plan-table.mjs` 5/5, `qa/route-transitions.mjs` PASS, `qa/shoot.mjs` all routes ok at 390 and 1440.
- Not done: `/solutions/[slug]` detail pages are still the earlier layout; Contact "C4".

### 2026-10-30 (late night): the rest (session 4, part 4)
- **Solution pages** (`/solutions/[slug]`) are films in their gallery room (`src/components/solutions/RoomFilm.tsx`): intro (H1) → "On the wall" (camera pushes onto the display, the live interface plays its steps; clicks hold) → situations → capabilities → page extra (website plans / rules-AI-people / what marketing will not promise) → scope questions → questions → next step. Reading chapters push in ~1.5× on a view computed from the room's display so the display always sits right of the words. Phones/reduced motion: stacked chapters plus the full interactive demo (`flat-only`). `SolutionTemplate` deleted; `ARRIVE`/`DESIGN` exported from SolutionsFilm.
- **How We Work** opens at eye level in the studio (new still L02) and cranes up onto the planning table (clip L10) before the table chapters.
- **Contact "C4"**: the brief announces its progress (`omni:brief` event); ContactFilm eases the camera toward the lit pavilion and warms its glow (visual feedback only).
- **Thank-you and 404**: a single scene each (`SceneHero`): the lit pavilion; the building as a drawing.
- Tests: Playwright 67 passed / 7 skipped / 0 failed; Vitest 33/33; `qa/shoot.mjs` all 15 routes ok at 390 and 1440 (404 page returns 404 by design).
- Credits: 169.25 left.

### 2026-10-30 (latest, cut short by the usage limit): words in place, nav (session 4, part 5)
Owner: "I hate the way texts move up on scroll… nav bar looks bad… Solutions click should go to the start, hover shows a small text list… remove the 'Step inside' pills… after Home, direct users to Solutions… form boxes occupy the screen."
- DONE: words never scroll. Each `.hold` runs on 100svh under the next (`margin-bottom:-100svh`); the engine measures reading length without the overlap and marks exactly one `[data-current]` chapter; CSS crossfades the current chapter's words in place (timed, not scroll-linked). All scroll-driven copy animations removed. Chapter titles are statement-size. Camera-move pills hidden. Scope-guide card and Contact brief card smaller, translucent, appear in place.
- DONE: header. Solutions is a link to /solutions (start of the gallery); hover/focus shows a small dark list of the six rooms (names only). Over film/scene pages on wide screens the header has no band: white type on a feathered top shade (`html:has([data-film="on"],[data-scene])`).
- NOT DONE: Home's final chapter pointing to Solutions; update e2e tests that used the old mega-menu (see failures below); screenshot review of the new text behaviour on every page.

### 2026-10-30 (session 4, part 6): Home → Solutions walk-in, no boxes, no words over displays
Finishes part 5's open items and the owner's "text boxes occupying the screen" / "direct users to Solutions".
- **Home ends in Solutions.** The last chapter ("invite") is now "Walk through the six rooms" (Explore Solutions / Contact us). After it, a `handoff` chapter: the camera pushes into the centre bay of the night building, the Solutions gallery's first frame (s00) fades in, and finishing the scroll opens `/solutions` (which starts on that same corridor). Generic `handoff: { href, still }` on a CinemaBlock (`CinemaFilm.tsx`); it fires only on the visitor's own wheel/touch/keys (a Back-button scroll restore glides through it and must not bounce). `/solutions` is prefetched one chapter early. QA: `node qa/home-handoff.mjs` (frames, URL, Back stays on Home).
- **Engine: the last chapter ends when the scene does** (`engine.ts` measure): its words now go just before the sticky stage starts to scroll away (previously the footer rose under live words, e.g. Contact). `.hold:last-child` keeps its full `--hold` reading length.
- **Contact brief on the scene, no card**: white type on a feathered dusk shade (left), glass chips, translucent fields, ivory primary button; the summary aside is one line under the steps. Chapter is 175svh, the brief is sticky and stays put. Short windows: details on one row, smaller title. QA: `node qa/brief-shots.mjs` (each step at 1440×900 and 1366×768).
- **Bug fixed: hash jumps landed short** (html `scroll-padding-top` = header): `#brief` and Pricing `#others` now target an offset anchor inside the chapter, so "Start the brief", "Every other service" and intent links land on the chapter. Arriving on `/contact` with `?service=`, `?plan=` or `?from=` goes straight to the brief.
- **Pricing scope guide** is in the chapter's own column on the shade (no right-hand card; `.tool`/`.toolWrap` removed); two questions side by side, then the two short ones, the answer as one line + hand-off. Fits without inner scrolling at 1280×720 … 1920×1080. Plan scale overlay: names with a fine line, no boxes.
- **Words never over a display**: gallery rooms use `.panel.beside` (column ends at the display's left edge, computed from plate geometry: `50vw − 0.16 × max(100vw, 16/9·100svh)`); solution pages' intro / live demo / next step put the words *below* the display (`.panelWrap.low`). Other reading chapters narrowed to 40vw. How We Work "together"/"faq" now push onto open marble (no device behind the words). QA: `node qa/overlap-check.mjs /solutions/<slug>` → all clear except a 10 px brush of the phone stand on Mobile's intro.
- **Nav**: test rewritten for the link + hover list; dead dropdown state removed from `Header.tsx`; the list shows on hover or keyboard focus (`:focus-visible`), so a mouse click doesn't leave it open over the next page.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright **67 passed / 7 skipped / 0 failed**. E2E film tests bring a chapter on stage first (`toChapter()` in `site.spec.ts`).
- Not done / for review: Pricing "Eight things we look at first" is still eight short columns (readable, but dense); enterprise display is cropped at the right in its reading chapters (pre-existing framing).

### 2026-10-30 (session 4, part 7): owner review: no auto-jump, next step on every page, phones, contact
- **No automatic page change.** Home's walk-in hand-off removed (the generic `handoff` option stays in `CinemaFilm` but is unused). Instead **every page ends with a "Next" step** at the top of the footer scene (`NextStep.tsx`): "Walk through the six rooms → Explore Solutions"; on Solutions pages, "Tell us what you're building → Contact us". Home's last chapter is the Contact invitation again.
- **Home "One idea" strip**: browser-default `dd` indent removed, columns top-aligned (text was ragged and at different heights).
- **Pricing plan names** (Basic / Standard / Premium overlay): dark ink with a light halo, readable on the bright marble.
- **Scope guide removed** from Pricing (film, flat, FAQ entry, e2e test, component files). Brief wording "From your plan" (How We Work hand-off still works).
- **Contact brief stays put**: chapter 400svh (about three screens of scrolling before it leaves). **Bug fixed**: focusing a field in the pinned brief made the browser scroll the page and the brief vanished (caused the flaky e2e brief tests); `ContactFilm` now keeps the page on the brief when focus lands in it.
- **Phones (and reduced motion): no white cards.** Each chapter is a tall picture fading into deep navy, words in white on the fade and the dark ground below; Home's services list is a calm left-aligned list (name in the display face, one line under it, no underlines); Contact brief white-on-dark like desktop; Industries intro and Solutions outro on dark; inline demos sit on their own light "screen" surface; footer shade deeper on phones. Review shots: `node qa/mobile-shots.mjs` → `qa/screenshots/mobile/`.
- **Owner facts (O06)**: public email **info@omniwebora.com** (footer, Contact). Every brief is addressed to it (`INQUIRY_INBOX` in `transport.ts`; `.env.example` updated). Delivery still needs `RESEND_API_KEY` + `INQUIRY_FROM_EMAIL` (verified sending domain) or `INQUIRY_WEBHOOK_URL`; until then the error message offers **"Email it to info@omniwebora.com instead"** (a ready-filled mailto with the whole brief). **WhatsApp**: link component ready (`ContactLinks.tsx`, `wa.me`), shown once `NEXT_PUBLIC_WHATSAPP_NUMBER` is set; the owner has not given the number.
- **Logo**: the owner sent a new logo image in chat, but it is not on disk; it needs to be saved into the project (e.g. `public/brand/omniwebora-logo.png`) before it can be cut out and placed.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright **65 passed / 7 skipped / 0 failed** (twice), axe clean on all routes (desktop + mobile).

### 2026-10-30 (session 4, part 8): handover cleanup, repository
- **Repository**: first commit on `main`, remote `origin` = https://github.com/omniwebora-hub/Omniwebora.git. The first push was refused (local git is signed in as an account without write access to the omniwebora-hub organisation); push again once access is granted: `git push -u origin main`.
- **Cleanup**: removed unused components and styles (ArtefactDesk, HomeChapters, ServicesShowcase, ShowcaseObserver, ServicePreview, LazyPreview, TopologyMap, labs.module.css, principles.ts), the unused hand-off code in `CinemaFilm`, scope-guide and tool-panel styles, seven unreferenced cinematic stills, and the obsolete hand-off QA script. README rewritten for handover (project map, env vars, deployment, previous landing).
- **Not in git** (see `.gitignore`): local AI tooling (`.claude/`, `.agents/`, `skills-lock.json`, `.mcp.json`), raw Higgsfield downloads (`assets/higgsfield/`), heavy QA output (`qa/perf/results/`, join frame folders, screenshots), `.env*` files.
- **Previous landing page (v1)**: its media stays in `public/assets/cinematic/` (`h00-hero-*`, `h01/`, `h01-end-*`, `r01-pullback-*`) with `src/content/heroWorld.ts`; the v1 component code was deleted in session 4 part 3, before this repository existed, so restoring v1 means rebuilding its component from these assets.
- **Vercel**: team "Omniwebora" (`omniwebora`) is connected; create the project from the GitHub repo once it is pushed (framework Next.js, no extra settings; env vars per README).
- **Deployed (2026-10-30)**: Vercel project `omniwebora` in team "Omniwebora", production at **https://omniwebora.vercel.app** (deployed from this checkout with the Vercel CLI; `.vercelignore` keeps `.env*`, raw media, docs and QA out of the upload). Env: `NEXT_PUBLIC_SITE_URL=https://omniwebora.vercel.app` (production + preview). Indexing stays off (noindex) until the real domain. Verified live: every route 200, 404 page, robots/sitemap, footage streaming, form API validation, film chapters, contact brief steps (1440/1366) and phone layouts via the QA scripts. Brief delivery still needs `RESEND_API_KEY` + `INQUIRY_FROM_EMAIL` in Vercel (until then: mailto fallback to info@omniwebora.com). To redeploy: `vercel deploy --prod --scope omniwebora`, or connect the GitHub repo in Vercel once it is pushed so every push deploys.
### 2026-10-30 (session 5): Home opens on the crystal again; Home is a scroll film on phones too
Owner: the first screen felt plain; they loved the earlier crystal landing and sent a reference (four frames: the crystal on its pedestal with glass service cards and "Ideas we bring to life.", then the camera holding on the crystal). It must flow into the existing story. And phones "look like a PDF": Home must be a scroll animation there too.
- **Opening (desktop)**: `arrive` on the v1 golden-hour still (H00) with the mark and the word "Omniwebora" in the crystal's core (SVG, `HomeOpening.tsx`, camera-matched with `H01_TRACK`), the six services as light glass cards around it (names from `solutions.ts`, one line from `heroPanels`; links into their rooms, `tabIndex -1`), H1 in ink on a light wash (as in the reference). First scroll: the cards drift out and clear. `push` (clip H01, now a film segment `home-push`) → `core` (hold, "Six services, planned as one system.") → `dive` (new clip `home-dive`: into the core, the drawing's lines appear inside it, out onto the drawing; its last frames dissolve into the exact K1 still) → 01 Innovate and everything after unchanged.
- **Phones and tablets** (motion allowed): `CinemaFilm phone` runs the same film (`PHONE_FILM_QUERY` in `FlatOnly.tsx`; `.phoneFilm` rules in `SolutionsFilm.module.css`, `chapters.module.css`, `HomeFilm.module.css`; only Home opts in). Portrait framing: each block may set `focus` (plate x kept mid-screen), panned and eased across clips. Words sit at the bottom on a soft shade, crossfading in place; the facade labels and the stage rail are hidden (the services and stages are in the words). Phones scrub the v1280 encodes and keep fewer clips warm (`engine.ts reach`). Reduced motion keeps the stacked layout (now with the crystal still).
- **Removed**: the first pass of this session (crystal composited into the drawing, orbiting names, `spark` chapter); superseded by the reference. See `assets/ASSET_MANIFEST.md`.
- **QA**: `node qa/crystal-opening.mjs [base]` (desktop walk, four other sizes with a numeric cards-vs-words check, phone walk with real touch drags, reduced-motion phone) → `qa/screenshots/crystal-opening/`; `node qa/crystal-perf.mjs` (frame pacing through the opening).
- Credits: 169.25 → 142.25.

### 2026-10-31 (session 5, part 2): no overlaps, words in the water, final
Owner: "overlapping… ensure all of that… if the text comes above in sky or below in water around the one it's trying to portray it will be good… this is final, no more copies."
- **Opening cards never overlap**: the driver measures the words and the crystal's glass (plate x 0.625–0.86) per screen, shifts the camera sideways to balance the two gaps (`FrameHook` may now return a landscape pan), and sizes each side's three cards to the space left (`data-compact` under 175 px, drawn previews only when a card has room, cards hidden rather than overlapping on very small windows). Checked numerically at 1280×800, 1440×900, 1536×864, 1920×1080: no card over another, the crystal or the words. Cards carry small drawn previews (site, apps, dashboard, flow, trend, layers), as in the owner's reference. Hero lede capped at 30rem.
- **Words in the water**: Home 01 Innovate, 02 Design, 03 Build and 04 Transform put their words below the building (`.panelWrap.water`: title left, line beside it, bottom shade), so they never cross the building or its six window labels. **Industries**: the district card is a band in the water under the skyline (title, what changes, modules and links); no district or label is covered, so markers no longer fade out.
- **Cleanup**: the retired v1 frame sequence (`h01/`, `h01-end`), the pull-back stills and 39 unused clip start frames removed; `heroWorld.ts` keeps only what the site uses (stills, crystal rest, the six cards); unit tests updated. The separate worktree was merged into `main` and removed: `main` is the only version.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright 65 passed / 7 skipped / 0 failed.

### 2026-11-02 (session 5, part 3): crystal motion and text transitions
Owner: "so many issues with the crystal moving… text movements and transitions check and push."
- **The mark swam off the crystal**: it followed H01_TRACK (56 samples from the retired v1 frame sequence), which does not match the 158-frame `home-push` clip. New `src/content/homePushTrack.ts` from `scripts/cinematic/track_crystal.py` (scale by template matching, position from the dark core's centre fitted smoothly; checked on close-ups). The mark now reads the **frame actually on screen** (`FilmFrame.shown`, from `requestVideoFrameCallback`; the engine wakes on each new picture), so it stays locked while a seek catches up.
- **No sliding camera**: the sideways framing that balances the first screen is now constant for the whole Home film (it used to ease back during the dive, sliding the footage). Overlays are in plate coordinates, so everything stays aligned.
- **Crystal hold words** end before the crystal's gold ring on every screen (`--core-room`, measured per screen by the opening).
- **Text transitions are sequential**: the old chapter's words fade out (0.32 s), then the new ones fade in (0.6 s); never two chapters' words on screen at once.
- QA: `node qa/opening-frames.mjs [base] [WxH]` (the opening frame by frame with the camera and mark transforms). Tests: Vitest 33/33, Playwright 65 passed / 7 skipped / 0 failed.

### 2026-11-03 (session 5, part 4): the mark centred; every page a scroll film on phones
Owner: "the Omniwebora text is not exactly in the centre… I want everything mobile friendly… a scroll based website altogether; on mobile easier to scroll."
- **Mark centred**: the crystal core's centre was read by hand from its hexagon's corners on gridded close-ups of four frames of `home-push` (`CORE_KEYS` in `scripts/cinematic/track_crystal.py`), fitted smoothly; the mark block (icon + name) is centred on it (`translate: -50% -50%`, `transform-origin: 0 0`). Checked on screen at rest, mid push-in and on the hold, desktop and phone (`qa/mark-centre.mjs`, `qa/core-centre.py`).
- **Phones: every page is a scroll film** (`CinemaFilm` now runs on phones by default; Solutions gallery and Industries use `usePhoneFilm` too; `FlatOnly` / `.flat-only` mean reduced motion only). Portrait framing: wall screens and the finale's windows placed on the plate as on desktop (`.phoneFilm` rules in `SolutionsFilm.module.css`); the gallery camera keeps each room's screen mid-screen; camera pushes frame their subject in the upper screen above the words; How We Work's table chapters (were hidden on phones) now run; Industries pans district by district with a short card in the water; chapter words at the bottom on a soft shade, lists trimmed to fit one screen (`qa/phone-film.mjs` flags overflow); Contact brief white-on-dark on phones too and scrolls like a page. No new vertical footage was needed: the 16:9 plates are panned and pushed per chapter.
- Tests: Vitest 33/33, Playwright 66 passed / 8 skipped / 0 failed (new: every page runs the film on a phone with no sideways scroll).

### 2026-11-03/04 (session 6): portrait cut for phones (Home and Pricing)
Owner: "how we crop to make it mobile friendly is not good… make video specifically for that ratio… quality should not be a compromise… know desktop or mobile from the aspect ratio and adapt… use Higgsfield."
- **Portrait cut**: a film may carry `portrait: PortraitCut` (`CinemaFilm.tsx`): 9:16 clips, stills and per-chapter cameras. On screens taller than wide (`PORTRAIT_QUERY = (max-aspect-ratio: 1/1)`, `usePortraitCut`) CinemaFilm switches to it (`data-cut="portrait"`): 9:16 plate (`SolutionsFilm.module.css`), engine `aspect: 9/16`, portrait stills (720/1080/1440 srcset), landscape-only framing (focus pans, landscape dollies) dropped. Overlays receive `cut` and pick portrait rects. Dense phone screens get the 1080×1920 encode. Films without a portrait cut keep the previous phone framing (16:9 plate panned per chapter).
- **Home**: all scenes re-generated at 9:16 (crystal, push-in, into the core, drawing → model → built → lit, product wall in depth, walk out, dusk → night). Product wall: every step frames one display in the upper screen (idea, app, website, schedule). The mark sits on the crystal at rest and on the hold (`P_REST`, `P_END` in `HomeOpening.tsx`, measured from the portrait core) and fades while the camera moves.
- **Pricing**: model table re-generated at 9:16 with the two growth clips; one fixed portrait framing (`dollyHold`) lifts the model above the words; two explanatory lines are dropped on phones (`.introLede`).
- New: `scripts/cinematic/build_portrait.py`, `src/content/portrait.generated.ts`, `qa/portrait-cut.mjs` (phone runs the portrait cut, 9:16 plate with no sideways crop, only portrait clips requested, no errors; desktop keeps landscape) → 9/9 PASS.
- Tests: Vitest 33/33, Playwright 66 passed / 8 skipped / 0 failed.
- **Not yet in portrait** (credits): Solutions gallery (~92 credits: 8 stills + 7 clips), About (~28), Contact (~16), How We Work (~16), thank-you/404 stills (~6). Industries pans a 21:9 panorama, which already suits a tall screen. Balance after this session: see ASSET_MANIFEST.

### 2026-11-04 (session 6, part 2; cut short by the usage limit)
Owner: text must dissolve the way it came, never scroll up; the contact form neat and in sync with the scene everywhere; the mark in the crystal "vibrates like hell" (showing it at rest and losing it on scroll is fine); a new logo (eye + globe, "OmniWebora" navy/gold, "Vision for a connected world") made to match the site, not pasted as an image; 200 credits topped up ("make the best use of it").
- **Mark**: no longer follows the moving footage (`HomeOpening.tsx`): rests on the crystal, dissolves as the scroll begins, gone during the push-in, returns steady on the hold, dissolves into the dive. Both cuts.
- **Text never moves** (measured with the new `qa/text-motion.mjs [base] desktop|phone /routes…`): was 85 moves on desktop. Holds now run on **200svh** under the next chapter (desktop and phone), so words stay pinned a full screen past the hand-over; in/out is one symmetric dissolve (fade + soft focus, no translate) for panels, Solutions intro/outro and Home's strip/night wrappers. Last chapter: the engine now ends it at 90 % judged on the real scroll too (`engine.ts`). After the 200svh change only the last chapters still moved (8); the 90 % end fix is built but **not yet re-measured**: run the audit first.
- **Portrait cut, remaining pages**: keyframes generated and saved in `assets/higgsfield/raw/portrait/`: PS00_gallery, PS01_web, PS03_mobile, PS02_ops, PS04_auto, PS07_marketing (reviewed: first three good; last three not yet looked at). Still to generate: PS06 enterprise, About (PA01 studio, PA10 drafting table top-down with paper + tablet, PC01 pavilion shared with Contact), How We Work (PL02 eye level, PL01 top-down with three devices in a column), then the clips (gallery 7 × 12, About 2 × 12, Contact 1 × 12: PS08_lit → PC01, How We Work 1 × 12) and code: SolutionsFilm portrait support (it has its own engine wiring), RoomFilm portrait stills + screen rects, About/Contact/PlanFilm `portrait` props, SceneHero `<picture>` portrait sources. Balance 186 credits.
- **Not started**: the logo (build as SVG in the site's palette: navy/gold eye with a globe iris, "Omni" navy + "Webora" gold wordmark; keep "Vision for a connected world" as the owner's tagline), the Contact brief look review on desktop and phone.
- Tests not re-run after this part.

### 2026-11-04 (session 6, part 3): crystal mark, new logo, chapter buttons, portrait cut everywhere
Owner: the mark in the crystal "looks shit"; "make it easier to scroll in phone; button type to go next and next; scrolling good on desktop and mobile"; continue the work (portrait footage for every page, the logo).
- **Crystal**: no mark and no name inside the glass any more. A light-drawn eye-and-globe was tried first; the owner judged it off-centre and not seamless ("either make it so good… or just remove it"), so the core is left as filmed: `CoreMark`, the mark's driver code and its styles are removed (`HomeOpening.tsx` / `.module.css`); the e2e test now asserts there is no overlay in the core.
- **Logo** (`Logo.tsx`): vector redraw of the owner's eye-and-globe logo in the site palette (cobalt/violet upper lid, brass lower lid, deep-blue globe ringed in gold), wordmark "Omni" + brass "Webora" (Hanken Grotesk 700). The footer adds "Vision for a connected world" between brass rules (owner's tagline). Over film scenes on wide screens "Omni" turns white and "Webora" a lighter brass (`--logo-gold`). `src/app/icon.svg` is the new mark. The accessible name includes the tagline where it is shown (axe label-in-name).
- **Chapter buttons** (`src/components/film/ChapterNav.tsx`, mounted in `layout.tsx`): on every film page a small glass pill (↑, "03 / 13", **Next**) steps chapter by chapter, and through each step of multi-step chapters (product wall, Solutions rooms, About craft, How We Work stages, Industries districts). The page glides there itself (eased, 0.9–2.6 s by distance) so the camera plays the move instead of cutting; any wheel/touch/key takes over at once. After the last chapter, **Continue** goes past the film to the footer's next step (never backwards: on wide screens the footer is revealed from under the page). Hidden while typing in a form field. Stops come from the engine (`FilmEngine.stops()`; a hold may list `stops`, CinemaFilm derives them from `steps`). Bottom right on wide screens, bottom centre on phones; the phone word panels, Industries cards and Home/Industries bottom bands leave room for it.
- **Easier phone scrolling**: phone chapters are about a quarter shorter (`.phoneFilm .hold` = `--hold × 0.76`, camera moves 105svh, was 130svh).
- **Portrait cut on every page** (Higgsfield, 9:16): Solutions gallery (7 clips + gallery still; each room's display measured from its clip's last frame; camera settles each display in the upper screen, the "On the wall" note left out on phones so the words stay under the display), every solution page (its room's portrait frame, one steady framing), About (studio → drafting table → pavilion; paper then tablet framed above the words; pavilion lifted), How We Work (re-composed table: two tablets side by side above the laptop, open marble below for the words; the first take stacked all three devices and was replaced), Contact (terrace → pavilion), thank-you/404 (`SceneHero` `<picture>` portrait sources). Shared helpers in `src/components/film/portrait.ts`. The About paper/sketch styles were wide-screen only, which drew a black box on phones: now they apply wherever the film runs.
- **Home on phones**: the opening words are compact and sit under the crystal (title 2.1–2.9rem, actions in one row).
- New QA: `node qa/chapter-nav.mjs [base] desktop|phone /routes…` (clicks Next through each film: moves forward, words shown, buttons never over visible words; screenshots in `qa/screenshots/chapters/`). `qa/portrait-cut.mjs` now covers every page → 34/34 PASS.
- Credits: 186 → 46.75 (see ASSET_MANIFEST).
- **Words never scroll up** (`qa/text-motion.mjs`): desktop all 7 pages steady; phone Home and Solutions steady (the Solutions closing words were plain page content on phones and scrolled up: now pinned and dissolved like every chapter, `.phoneFilm .outroInner`). A short last chapter now also ends a third of a screen before the stage leaves (`engine.ts` `leaveAt`), which fixed About's "Bring the idea" moving while it dissolved.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright 66 passed / 8 skipped / 0 failed, `qa/portrait-cut.mjs` 34/34, `qa/chapter-nav.mjs` all pages desktop + phone (remaining reports were test artefacts, fixed in the script, or the overlaps fixed above). Phone text-motion for Industries, How We Work, Pricing, About and Contact was not re-run after the last changes.
- **Pushed and deployed (2026-11-04)**: commit `bb0f199` on `main` pushed to GitHub; production deployment `omniwebora-bczz3tshh` (Vercel CLI, `vercel deploy --prod --scope omniwebora`) is live at https://omniwebora.vercel.app. Verified live: every route 200, new logo and favicon, no overlay in the crystal, phone footage served, chapter buttons on a phone (13 stops, `qa/chapter-nav.mjs` against the live URL).

### 2026-11-04 (session 6, part 4): one gesture, one chapter
Owner (with a screenshot of the buttons over a room's step chips): "overlapping… very efforts taking and hard to scroll in desktop and mobile; smooth but so much effort; it should be easy to scroll; should not keep swiping."
- **One gesture, one chapter** (`ChapterNav.tsx`): scrolling stays native, but when the visitor stops between chapters the page glides on to the next chapter (or back to the start of the one scrolled into from below). One wheel notch or one short swipe = one chapter; a long fling still travels. Gestures only rest on chapters. Nothing settles while a form field has focus or the chapter holds a form (the contact brief), or once the film has ended. Any glide stops the moment anything else moves the page (a hash link, a field brought into view).
- **Steps play themselves**: a multi-step chapter (`FilmBlock.autoplay`: Home's product wall, every Solutions room and room page demo, About's drafting table, How We Work's seven stages) rests 2.6 s on each step, then glides to the next; any touch, click, key or scroll stops it (a click in the interface leaves that chapter to the visitor). `FilmEngine.stops()` now returns `{ y, chapter, step, steps }`.
- **Shorter films**: chapters run at 0.55 × their written `--hold` on wide screens and 0.5 × on phones; a camera move is 100svh on wide screens (was 170) and 80svh on phones (was 105); the Solutions intro 270svh (was 315). Home on a 1440×900 screen went from 32 screens of scrolling to 10 gestures end to end.
- **Buttons never over anything**: the Solutions room step chips sit above the buttons; the reserved corner on wide-screen bands is 260px; Pricing's plan scale sits a little higher on the table; on phones the Solutions closing screen is the title and actions only (the boxed room list and the "choose a window" line are left out; the phone footage has no window links). The buttons read "Next" throughout (the brief has its own "Continue").
- New QA: `node qa/gestures.mjs [base] desktop|phone /routes…` (one wheel notch / one real touch swipe at a time; each must land on the next chapter; counts gestures per film; checks the product wall plays itself). `qa/chapter-nav.mjs` now flags any visible text under the buttons (not only chapter words).
- **Wordless pauses** (a hold whose block is `aria-hidden`, e.g. Home's "evening") are not chapters: the page glides through them. Home's fixed camera moves were shortened too (push 100svh, dive 110svh, dusk 160svh; Contact's arrival 100svh).
- **Contact brief**: marked `data-free-scroll`: while it is on screen the page never settles or glides, and the buttons stay hidden (the brief has its own step buttons; a button reappearing under the pointer when a field lost focus could catch a click). The brief now fetches its validation code in the background once the page is idle, so "Review brief" answers at once instead of downloading it first.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright 66 passed / 8 skipped / 0 failed. The brief's "first invalid field" test passed 47 of 48 repeated runs (the same rate as without the buttons; repeating the send test more than 5 times in 10 minutes trips the API's rate limit by design). A stray `next start` left running on another port made a whole repeat run fail once: stop old servers before measuring.

- Film QA on the final build: `qa/gestures.mjs` PASS on all 8 film pages, desktop and phone (Home 9 gestures end to end, Solutions 8, Industries 8, How We Work 8, Pricing 6, About 7, a room page 7); `qa/chapter-nav.mjs` PASS on all of them, desktop and phone (no text of any kind under the buttons). Not yet committed, pushed or deployed (see part 5).

### 2026-11-04 (session 6, part 5): the owner's own logo; one size for the six cards
Owner (with the logo image and a screenshot of the opening's cards): "use the same logo, no change; and on the landing page all these in different sizes; make it minimal and nice."
- **Logo**: the owner's file is used unchanged (`assets/brand/omniwebora-logo-source.jpg`). `scripts/brand/make_logo.py` only cuts it from its white background (colour to alpha against white for the page-white, the glow under the eye and the letter holes; the eye's own highlights stay) and writes `public/brand/omniwebora-logo-{480,960,1440}.webp`, the browser icon `src/app/icon.png` (the eye, 256 px) and `src/app/apple-icon.png`. The redrawn SVG logo, `icon.svg` and the old provisional mark are gone; `site.logo` points at the owner's file (verified, so the organisation JSON-LD now carries it).
- The artwork is made for a light ground, so the header over every scene on wide screens is a light frosted band again (as in the art direction; the dark shade with white type is gone, `DARK_HERO_ROUTES` is empty), and the footer shows the full logo on a light plaque.
- **Opening cards**: the six are one size (the width the narrower side allows, the height of the tallest), minimal: a fine brass rule, the short service name, one line. The drawn previews (which made the left three larger) are gone. Checked at 1280×800, 1366×768, 1440×900, 1536×864, 1920×1080: one size, no overlaps, clear of the words.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright 66 passed / 8 skipped / 0 failed, `qa/chapter-nav.mjs` Home and Solutions desktop + Home phone PASS.
- **Pushed and deployed (2026-11-04)**: parts 4 and 5 in commit `b0a68ff` on `main`; production deployment `omniwebora-iyqndo1rn` is live at https://omniwebora.vercel.app. Verified live: every route, the icons and the logo files 200; `qa/gestures.mjs` against the live URL: Home 9 gestures and Solutions 8 on a phone, Home 9 on desktop, the product wall plays itself; `qa/chapter-nav.mjs` Home desktop PASS.


### 2026-11-10 (session 7): the owner's 6–7 November review (document "Discussed on 6th November Omniwebora") and WhatsApp notes
Owner, from the document and chat: the six captions like the "Our Core Services" reference; erase "Digital solutions studio"; Contact: "Enquiry us" instead of "Start the brief", the form after it, "consultation free" in the form; remove Industries; How We Work: fill the blank laptop and tablets, the left words overlap the tab, modify pages 1–5, remove pages 7 and 8; Pricing: enhance the plan colours, insert the Basic/Standard/Premium prices; About in one page (two at most); Solutions: fonts, short easy words, the owner's lines for Web Designing and Application Development, remove "… in detail"; chat: the font is too light (bolder), the header "mixes into the background", add a Home link.
- **Type**: headings are Newsreader display at **600** (`src/app/fonts/newsreader-display-600-latin.woff2`, the 500 file removed); body copy weight 500.
- **Header**: one near-opaque light band on every page with a fine rule and soft shadow (`Header.module.css`; the translucent "glass" and film-page variants are gone), so the logo never blends into a light scene. The Solutions hover list is a solid white card with ink text. **Home** is the first nav item (desktop and the phone menu).
- **Industries removed**: route, components, content, panorama stills, nav/footer/sitemap/search entries and tests; `/industries` redirects to `/solutions` (308). FACT_REGISTER O07.
- **Home**: the kicker is gone; the six opening cards follow the owner's reference: deep-blue glass, a glowing line icon per service, the name in bold white ("Website Development", "Mobile App Development", "Custom Software Development", "Business Automation", "Digital Marketing", "Enterprise Solutions"; `heroPanels.title` in `heroWorld.ts`, icons in `HomeOpening.tsx`). One size, laid out per screen as before.
- **Contact**: "Enquire with us" (primary button) jumps to the form; the form carries a "Free consultation" note under its steps, and the summary line says the first consultation is free (owner-approved, O07; the unit test no longer lists it as a withheld claim).
- **How We Work** (6 pages, was 8): pages 7 (questions) and 8 (take it into your brief) removed, and the reduced-motion FAQ with them; pages 1–5 have short copy. Page 1's laptop and tablets show the planner's three screens mapped onto the glass in perspective (`src/components/film/perspective.ts` `quadMatrix`, corners from the new `scripts/cinematic/measure_screens.py`, both cuts). Pages 2–5 frame the devices in the upper middle with the words in a band below (`.panelWrap.water`), so no words sit on a screen (the laptop is framed higher on page 4 so its keyboard clears the words). Overlays on a film's first chapter no longer fade in from nothing (`CinemaFilm`: `fadeIn = 1` for index 0), which is why page 1's screens showed blank before.
- **Pricing**: the plan scale is three solid pills (current plan navy with brass bars, earlier plans brass, the next one white glass). Each plan has a price line under its name (`Plan.price` in `src/content/pricing.ts`): **the owner has not given the figures yet**, so nothing is shown; set them there (never from the brochure bands, O02). The no-currency unit test will need to allow them once set.
- **About**: two pages: the studio introduction, then the pavilion invitation ("One partner, from idea to launch and beyond", Contact us / How we work). The camera still walks studio → drafting room → pavilion; the drafting room is a wordless pause the page glides through. The craft sketch overlay, the four pavilion chapters and the reduced-motion sections are removed (`StudioFilm.module.css`, `about.module.css` deleted).
- **Solutions**: every room now reads number · name, one short headline, one line, one button (`Room.name/title/line` in `gallery.ts`). Owner's lines: Web Designing "From small to grand, let us make your website stand out." (**owner wrote "From island to grand let us make your website stand"; "small" is a guess, confirm**), Application Development "We build more than apps." / "We build digital experiences that drive growth, efficiency and innovation." The "… in detail" links are removed; intro and closing lines shortened.
- **Phones**: wall screens in the rooms are view-only on the portrait cut (`inert`): drawn too small to tap (axe target-size); the step chips under them pick a step.
- New QA: `node qa/review-shots.mjs [base] [--phone] [/routes]` (steps each page with its own Next button, one screenshot per stop).
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 33/33, Playwright 64 passed / 8 skipped / 0 failed; `qa/gestures.mjs` PASS (Home 9, How We Work 6, About 2 on desktop; How We Work 6, About 2 on a phone).
- **Waiting on the owner**: the three website plan prices; confirmation of the Web Designing line; (still) the WhatsApp number and an email-sending service.

### 2026-11-10 (session 7, part 2): website plan prices in pounds, a fourth plan
Owner: "the pricing should be in pounds: Basic 399, Standard 999, Premium 1999, Professional 4999; all these categories."
- `WEBSITE_PLANS` (`src/content/pricing.ts`) is now four plans with prices: Basic £399, Standard £999, Premium £1,999, **Professional £4,999** (new). FACT_REGISTER O08 (supersedes O02's "no explicit money" for these four plans only; other services stay quoted per project).
- **Pricing film**: a fourth chapter, Professional, resting on the finished campus (no new footage); each plan shows its price under its name; the plan scale is four pills with the price beside each name (sized to fit at 1280–1920 without clipping or touching the chapter buttons). "Website plan N of 4"; the intro says "four plans, from £399"; the "why are there no prices" FAQ is gone. Reduced-motion plan cards: four columns with prices.
- **Contact brief** "plan in mind": Basic · £399 … Professional · £4,999; **Website page**: "Four plans" with prices; search, page description and the service copy name all four plans.
- Tests: the no-currency unit test now allows only the owner's four pound prices (and still forbids any rupee figure); the Pricing e2e checks all four plans and prices. The Home e2e walk now holds a touch while each chapter loads (the page's one-gesture settle otherwise moves a jump that lands in a camera move on before the film has caught up; it raced under load).
- Tests: Vitest 32/32, Playwright 64 passed / 8 skipped / 0 failed.
- Still open: what each plan includes (the owner has given prices, not inclusions).

### 2026-11-10 (session 7, part 3): plans for Website only in the brief; fewer words everywhere
Owner (chat): "whatever service I click in Enquire us, the Basic/Standard/Premium prices show; don't want that; only Website has fixed prices, nothing else has a price"; "reduce the wordings, don't want much".
- **Brief**: the plan choice ("Website plan (optional)", with prices) appears only when Website is the chosen service; a plan picked earlier is dropped if the visitor switches service (`plans`/`plan` in `BriefStudio.tsx`), and the summary, review and email list a plan only for Website (`transport.ts`). New e2e test.
- **Fewer words** (`qa/word-count.mjs [base] [/routes]` counts every chapter's words): solution pages 5 chapters (room, live screen, "What we build" with six items, plans for Website, next step; situations, scope questions, FAQ, rules/AI and the marketing caveat removed) ~470 → ~100 words; Pricing ~530 → ~170 (one line per plan, the "eight things" chapter removed, the other services by name only, three short questions); Home chapters one short line each, the product-wall notes four words each, the night chapter without the stage list, service lists by name only; How We Work "How we work together" in three short lines; Contact intro, form hints and consent shortened (the consent still says the page and link are included); footer one line.
- Tests: Vitest 32/32, Playwright 66 passed / 8 skipped / 0 failed; `qa/gestures.mjs` Pricing 6, a solution page 5 (desktop).

### 2026-11-14 (session 8): WhatsApp contact and delivery; calm wheel scrolling
Owner: "Omniwebora +44 7387 653699, make this to contact through WhatsApp"; "on the homepage a few scrolls and it moves very fast"; "a submitted contact should reach the owner by Gmail or WhatsApp, whichever is easier".
- **WhatsApp (FACT_REGISTER O09)**: `site.whatsapp` = 447387653699 (shown as "+44 7387 653699"; `NEXT_PUBLIC_WHATSAPP_NUMBER` may override). `src/lib/whatsapp.ts` `whatsappLink(text?)`. `ContactLinks` (Contact intro + footer) lists WhatsApp first with the number, then the email. Contact lede: "Share your idea, or message us on WhatsApp."
- **Brief delivery**: the contact page reads `describeTransport()` at build time and passes `emailReady` to `BriefStudio`. No mailbox connected (the case today): the last button is **"Send on WhatsApp"**, a wa.me link with the whole brief prefilled (need, situation, timing, plan, description, name, company, email). It opens WhatsApp and the page goes to `/thank-you?via=whatsapp` ("Press send in WhatsApp."). The visitor presses send in WhatsApp, so the message comes from the visitor's own WhatsApp; nothing is sent without that tap. With a mailbox connected: "Send brief" emails it as before; if delivery fails, the error offers WhatsApp or email.
- **Gmail delivery (owner action, not done)**: the Resend connector in this Claude account belongs to another project (its only domain is another site's), so it was not used. To email briefs to the owner's Gmail: sign up at resend.com **with that Gmail address**, create an API key, then in Vercel set `RESEND_API_KEY`, `INQUIRY_FROM_EMAIL="Omniwebora <onboarding@resend.dev>"`, `INQUIRY_TO_EMAIL=<that Gmail>`, and redeploy. Resend's test sender only delivers to the account's own address; to send from @omniwebora.com instead, verify the domain in Resend.
- **Wheel pacing** (`ChapterNav.tsx`): on film pages the mouse wheel and trackpad no longer scroll natively. One gesture moves one chapter: a fast spin or a trackpad momentum tail (a fading stream of events) counts as one gesture, and a sharp new flick counts as a new one. A long steady spin advances again only after 3.1 s. Ctrl+wheel, horizontal wheel, the contact brief / forms and the area past the film keep native scrolling. Glides are slower: `1000 + 650 × screens` ms, at most 3 s (was 650 + 320 × screens, at most 1.9 s); about 2.1 s per Home chapter at 1440×900. Touch keeps native scrolling with the settle.
- QA: new `node qa/wheel-burst.mjs [base] [/path]`: one notch, a 12-notch spin, a trackpad flick and a 3.5 s momentum tail each move exactly one chapter; one notch up goes back one. **All pass on Home.** `qa/gestures.mjs` desktop: Home 9, Solutions 8, How We Work 6, Pricing 6, About 2, web-development 5, mobile-apps 4; phone Home 9: all PASS.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 32/32, Playwright **66 passed / 8 skipped / 0 failed** (the brief test now checks the prefilled WhatsApp link and the `/thank-you?via=whatsapp` page).
- Committed and deployed (see below).
- **Committed, pushed and deployed (2026-11-15)**: commit `6a7aad1` on `main` (pushed to origin); production deployment `omniwebora-a67mnwaaw` is live at https://omniwebora.vercel.app. Verified live: /, /contact, /solutions, /pricing and /thank-you?via=whatsapp return 200; the WhatsApp number and link are on Contact; the live brief is in WhatsApp mode (`emailReady:false`); `qa/wheel-burst.mjs` against the live URL: ALL PASS.

### 2026-11-15 (session 8, part 2): WhatsApp only; Contact Us goes to the form
Owner: "no Gmail delivery, only through WhatsApp"; "Contact Us should have the WhatsApp icon"; "clicking Contact Us should scroll (slightly fast) straight to the form"; "we reply not by email, WhatsApp only" (FACT_REGISTER O10).
- **Brief**: always "Send on WhatsApp" (WhatsApp icon), whatever env vars are set; the email path, the `emailReady` prop, the server error messages and the mailto fallback are removed from `BriefStudio`. The email field is now "Email (optional)" (`schema.ts`: empty or a valid address). The aside reads "We reply on WhatsApp." `/thank-you` is only the "Press send in WhatsApp." page. `/api/inquiry` and `transport.ts` still exist but the site no longer calls them.
- **No email shown**: `ContactLinks` (Contact intro, footer) lists WhatsApp only; the Organization JSON-LD carries the WhatsApp number as `telephone` instead of the email; the Contact lede is "Share your idea on WhatsApp. We reply there."; privacy draft wording updated.
- **Contact Us buttons**: header (desktop and phone menu), Home opening and closing, About, Solutions outro, footer, CtaBand and the Solutions "Next" step show the WhatsApp icon (`Icon name="whatsapp"`) in place of the arrow.
- **Arrival** (`ContactFilm.tsx`): arriving at the top of /contact, the page waits 450 ms, then glides to the brief in 1.1 s (eased). It does nothing with a hash, a restored scroll position, or once the visitor touches, scrolls or presses a key. Reduced motion jumps straight there.
- Tests: tsc ✓, eslint ✓, build ✓, Vitest 32/32, Playwright **67 passed / 9 skipped / 0 failed** (new: header Contact Us has the icon and lands on the brief). Checked in the browser at 1440×900: Pricing → Contact Us → the brief's first step is on screen.
- **Pushed and deployed (2026-11-15)**: commit `b9df83c` on `main`; production deployment `omniwebora-mdrd34eqn` live at https://omniwebora.vercel.app. Verified live: /, /contact, /pricing, /thank-you return 200; no email address on /contact; header Contact Us has the WhatsApp icon and lands on the brief (brief 92 px from the top after the glide).

## Session 8, part 3 (2026-11-15): email code removed; wheel pace quickened
- Owner: "remove the email sending code" and "scroll is made very very slow, have to scroll so much now".
- Removed all email delivery: `src/app/api/inquiry/route.ts`, `src/lib/inquiry/transport.ts` (Resend/webhook), `rateLimit.ts`, `sanitize.ts`, their unit and API tests, the unused `.mailto` style and `submit_inquiry`/`inquiry_*` analytics events, and the `RESEND_*`/`INQUIRY_*` variables from `.env.example` and README. The site has no server code now; every route is static. `schema.ts` and `options.ts` stay (the brief validates and builds the WhatsApp message with them).
- `ChapterNav` wheel: glides are 600 ms + 280 ms per screen, capped at 1.4 s (were 1 s + 650 ms per screen, capped at 3 s). Gestures are read from the deltas, not only timing (on the live site, events arrive 100–200 ms+ apart while the camera glides): a mouse notch repeats the same delta, and notches 200 ms+ apart each move on one chapter, even mid-glide, at most two ahead of the camera; a quicker run is one spin, which advances again only 0.7 s after its glide (was 3.1 s). A trackpad stream is one gesture until it pauses 400 ms or a strong push follows its dying momentum; momentum tails never advance.
- Verified: tsc, eslint, build (all static); Vitest 23/23; Playwright 65 passed / 9 skipped / 0 failed; `qa/wheel-burst.mjs` ALL PASS twice each on `/` and `/solutions/web-development` (new checks: three notches 400 ms apart = 2–3 chapters, two notches 250 ms apart = 2, five notches 150 ms apart = a spin, 1–2).
- The first deploy (4f57fe3) failed the wheel QA on the live site (a spin and a trackpad flick moved 2–3 chapters, because of the slower event timing there); it was fixed and redeployed the same day.
- Deployed b4aebdf to production (omniwebora-768y95d5t, aliased to https://omniwebora.vercel.app). Live check: all routes 200, `/api/inquiry` 404, no email on /contact, `qa/wheel-burst.mjs` ALL PASS against the live site on `/` and `/solutions/web-development`.

## Session 8, part 4 (2026-11-15): scroll pace restored
- Owner: "its ultra fast now; prev before i told u to slow itself was fine". `ChapterNav.tsx` and `qa/wheel-burst.mjs` restored exactly to c0bf6dc (one gesture = one chapter, glides 1 s + 650 ms per screen up to 3 s, 3.1 s beat in a continuing spin). The email removal stays.
- Then, owner: "make it 1.5": glide is now `min(2200, 700 + 470 ms per screen)`, about 1.5 s per chapter (was ~2.1 s).
- Verified locally on the production build: `qa/wheel-burst.mjs` ALL PASS on `/` and `/solutions/web-development` (glides 1.46–1.66 s).
- Deployed 60c46c5 to production (omniwebora-qyclpobae, aliased to https://omniwebora.vercel.app). Live check: all routes 200, `/api/inquiry` 404, `qa/wheel-burst.mjs` ALL PASS on `/` and `/solutions/web-development` against the live site (glides 1.46–1.60 s).
- Then, owner (screenshot of the Home product wall): "this alone is very fast". The self-playing steps of a chapter now rest 4.5 s on each screen (was 2.6 s) and move in 1.5 s (was 1.1 s): `STEP_PAUSE` / `STEP_GLIDE` in `ChapterNav.tsx`. This also paces the Solutions rooms. Measured on the production build: each wall screen holds ~4.7 s, moves ~1.3 s; `qa/wheel-burst.mjs` ALL PASS.
- Deployed 7733a54 to production (omniwebora-n7xg8iijq, aliased to https://omniwebora.vercel.app). Live check: routes 200; the product wall holds each screen ~4.6 s and moves in ~1.4 s; `qa/wheel-burst.mjs` ALL PASS on the live site.

## Session 9 (2026-11-16): the page never moves by itself
- Owner: "slow everything down; just one mouse scroll and chak chak chak it moves; solution page; every page; nice and slow but not frustrating; check yourself scrolling like a regular user".
- Diagnosis (real wheel input in the browser pane on the live Solutions page): one scroll moved the page once, then the page kept moving by itself every ~6 s (the self-playing steps of the product wall and the rooms). That self-movement was the "chak chak chak".
- `ChapterNav.tsx` now: no autoplay at all. Every resting place (each chapter and each screen of a chapter's interface) is reached by one visitor gesture: a wheel turn, a fast spin, a trackpad flick with its momentum, a touch swipe, or the Previous / Next buttons (aria labels now "Previous" / "Next"). A gesture during a move queues one more step, played after it, never faster; turning back reverses at once. Moves: `min(2400, 1050 + 480 ms per screen)`, about 1.2 s between a room's screens and 1.8–2.1 s for a camera move between chapters.
- Wheel gesture detection, hardened after testing every page: a pause under 450 ms belongs to the same gesture (events arrive late while the camera is busy); a new flick only counts after the momentum has almost died; a small delta that merely repeats (Chrome rounds them) is still fading; a steady wheel spin advances again only after 3.1 s.
- The chapter nav exposes `data-place` / `data-places` (current and total resting places) for QA. `qa/wheel-burst.mjs` now counts places and checks that resting 8 s moves nothing; `qa/gestures.mjs` checks the product wall stays put and waits for three still samples (frame stalls).
- Gotcha: in Git Bash, run QA scripts with `MSYS_NO_PATHCONV=1`, or `/solutions/...` arguments are rewritten to Windows paths and the scripts silently test `/` instead.
- Verified (production build): `qa/wheel-burst.mjs` ALL PASS twice on `/`, `/solutions`, all six solution pages, `/approach`, `/pricing` (About's film has only 2 places; Contact is free-scroll by design); `qa/gestures.mjs` desktop and phone PASS (Home 12 gestures to the end, Solutions 25, a solution page 7, How We Work 12, Pricing 6); `qa/chapter-nav.mjs` PASS; Vitest 23/23; Playwright 65 passed / 9 skipped / 0 failed.
- Committed and deployed (see below).
- Deployed 59057f2 to production (omniwebora-36v8y5olm, aliased to https://omniwebora.vercel.app). Live check: all routes 200; `qa/wheel-burst.mjs` ALL PASS on `/`, `/solutions`, `/solutions/web-development`, `/solutions/business-automation`, `/approach`, `/pricing`; `qa/gestures.mjs` desktop PASS on `/` and `/solutions/web-development` (product wall stays put while resting).

## Session 10 (2026-11-22): connecting omniwebora.com
- Owner: "connect the domain" (DNS is at GoDaddy, nameservers ns29/ns30.domaincontrol.com; email is Microsoft 365).
- Done: `omniwebora.com` and `www.omniwebora.com` added to the Vercel project `omniwebora`.
- GoDaddy DNS changed (via the owner's Chrome; the built-in browser is blocked by GoDaddy's bot check): A `@` 160.153.0.226 → `216.198.79.1`, added A `@` `64.29.17.1`, CNAME `www` → `c199c918ccbe9035.vercel-dns-017.com`. Every email record left as it was (MX still Microsoft 365).
- Vercel: both domains verified; certificate issued ~45 s after DNS; `www.omniwebora.com` redirects 308 to `omniwebora.com` (set through the API: `MSYS_NO_PATHCONV=1 vercel api /v9/projects/omniwebora/domains/www.omniwebora.com -X PATCH ...`). omniwebora.vercel.app still serves too.
- Production `NEXT_PUBLIC_SITE_URL` is now `https://omniwebora.com` (Preview still the vercel.app URL); redeployed (omniwebora-nzvwiswhy). Live check: all routes 200 on https://omniwebora.com; canonical, og:url and sitemap use omniwebora.com.
- Still noindex (`robots` noindex, robots.txt Disallow /) by design: `NEXT_PUBLIC_ALLOW_INDEXING=true` only after the owner approves `reports/CONTENT_APPROVAL_CHECKLIST.md`.
- Optional cleanup: the `_acme-challenge` CNAME to Cloudflare is a leftover from an earlier host; harmless.
