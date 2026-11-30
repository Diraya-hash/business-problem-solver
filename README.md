# Business Problem Solver

> *We don't just answer business questions. We help you solve business problems.*

**Product identity:** Business Problem Solver · **User experience:** AI Management Consultant · **Core intelligence:** Business Framework Intelligence

A bilingual (Arabic RTL / English LTR) web application. Describe a business challenge, structure it through a guided intake,
review a diagnosis that separates verified facts, unverified claims and assumptions, receive explainable framework
recommendations (including "we need more information first" and "no good fit" when that is the honest answer), work the
problem through interactive frameworks with live consultant-style review, and export a professional report.

## Status: Milestone 1 (deterministic; no AI calls, no server, no database)

| Area | Included |
|---|---|
| Design system | Deep green, emerald, ivory/beige, quiet gold; light, dark and system themes; WCAG AA contrast audited in both themes |
| Languages | Arabic (RTL) and English (LTR) at full parity, enforced by tests |
| Guided intake | 6 steps; need and business area suggested from the description (Arabic and English); out-of-scope check |
| Diagnosis | Problem statement, completeness, evidence balance, statements by role with truth status, consultant checks |
| Recommendation engine | Business Framework Intelligence (rules v0.3b), reasons for every recommended and set-aside framework, missing-information and no-good-fit handling |
| Interactive builders | SWOT, 5 Whys (branching), cause-and-effect (fishbone, mirrored for RTL), impact/effort matrix, action plan; each with live critic feedback |
| Projects | Local-first storage: autosave, version history (save, compare, restore with undo), hourly automatic backup, recovery of unreadable data, JSON import/export |
| Exports | Report (print / save as PDF), PNG diagrams, action-plan CSV, project JSON |

Projects are stored only in the user's browser. There is no account, cloud sync or multi-device access in this milestone.

## Requirements

Node.js 18.18 or later (22 recommended, see `.nvmrc`) and npm.

## Run

```bash
npm ci
npm run dev        # http://localhost:3000 → redirects to /en or /ar
npm run verify     # typecheck, unit tests, contrast audit, production build
```

`npm run build` produces a fully static site in `out/`.

End-to-end tests (optional, needs Playwright with Chromium):

```bash
npm install --no-save playwright && npx playwright install chromium
npm run build && npm run e2e      # or: npm run verify:full
```

## Deploy (Vercel)

Import this repository as a Vercel project with Framework Preset **Other** and Root Directory `./` (the repository root).
`vercel.json` sets the install command (`npm ci`), build command (`npm run build`), output directory (`out`) and the
security headers (Content-Security-Policy and others).

## Architecture

```
app/[locale]/…      routes (en | ar); html lang/dir per locale; static export
components/views/   one view per page; no engine logic in components
components/frameworks/  the five interactive builders and shared builder UI
engine/             pure TypeScript: catalogue and recommender, intake → slots, diagnosis, explanations,
                    builders (models + critic checks), project model, version diff
content/            bilingual taxonomy and framework descriptions (original text)
i18n/               typed dictionaries; Arabic must match English's shape (tests/i18n.test.ts)
store/              local-first workspace store with backup and recovery
styles/             design tokens (light and dark) and fonts
tests/              engine parity, guided-intake scenarios, builder scenarios, i18n parity
scripts/            contrast audit; end-to-end checks with production CSP and axe accessibility
```

**Engine provenance.** The recommendation engine is a TypeScript port of the Phase 0 research engine. `tests/fixtures/engine-reference.json`
holds that engine's reference outputs (87 cases); `tests/parity.test.ts` requires the port to reproduce them exactly. The fixture
is fixed and must not be regenerated.

**Next milestones.** M2: remaining frameworks and editable PowerPoint export. M3: AI Management Consultant features (Claude API),
enabled only after the held-out evaluation gate passes. M4: accounts, cloud storage, sharing and billing.
