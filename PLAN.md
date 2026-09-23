# Data Standards Cheat Sheet — PLAN

**Tier:** 4 (lead-gen / reference artifact)
**Status:** Shipped, maintenance mode — lailarallc.com/standards · All phases complete · June 11, 2026
**Last touch:** 2026-07-31 — review sweep (/improve → ce codereview → ui review); fixed unbranded in-prose links (base a{} navy) + dead-CSS/metadata cleanups; added review.yaml; deployed styles.css to source parity (also shipped undeployed London-95 + ll-body-max-width commits) + re-rendered PDF; verified live

---

## Current Focus

Maintenance — see Recurring maintenance section

---

## Tasks

### Phase 1 — Scaffold ✓
- [x] Brief written
- [x] Project scaffold (README, state files, HTML/CSS skeleton)
- [x] Lailara DS tokens and typography in styles.css

### Phase 2 — Content & Verification (the expensive part)

**Verify against primary sources before writing any fact:**

- [x] GS1 GenSpecs — GTIN anatomy, indicator digit table, check digit algorithm ✓
- [x] GS1 Sunrise 2027 — current status, exact requirements, enforcement date ✓
- [x] GDSN attribute list, provider comparison, publication states ✓ — verified June 11, 2026 (see verification_log.md § Part 2)
- [x] NMFC tariff — freight class density breakpoints (Docket 2025-1, July 2025) ✓
- [x] DIM weight divisors — standard (139) and carrier-specific variants ✓ — verified June 11, 2026
- [x] FSMA 204 — enforcement date July 20, 2028 (extended from Jan 2026 by Congressional directive) ✓
- [x] Retailer vendor guides — all verified, Part 3 closed June 2026 ✓
  - [x] Walmart — Supplier One (replaced Item 360 Sept 2024), hierarchy, gotcha [confirmed via search-result text]
  - [x] Costco — Vendor Hub (hub.costco.com); meta-gotcha [corroborated secondary]
  - [x] Whole Foods / UNFI — WFM: VIP + Amazon Grocery Central (US login-gated; no gotcha); UNFI: SVHarbor + GLN gotcha [primary]
  - [x] KeHE — CONNECT®, GTIN-14 hierarchy [corroborated secondary — full 18-page PDF is show-order workflow]
  - [x] Kroger — KIA (Syndigo/Salsify/1WorldSync); Our Brands + Harris Teeter = Syndigo only [primary]
  - [x] Verification log written → verification_log.md

**Write content (after verification):**

- [x] Part 1 — Identification ✓
- [x] Part 2 — Syndication ✓ — closed June 11, 2026
- [x] Part 3 — Retailer Quick-Reference table ✓ — closed June 10, 2026
- [x] Part 4 — Compliance Horizon (Sunrise 2027 + FSMA 204) ✓
- [x] Part 5 — Logistics Numbers ✓ — closed June 11, 2026
- [x] GTIN anatomy SVG diagram ✓ — June 11, 2026 (diagrams/gtin-anatomy.svg; two rows: indicator-1 case GTIN 10614140000010, padded GTIN-12 00614140000099; check digits verified via seed_config.py algorithm)
- [x] GDSN flow SVG diagram ✓ — June 11, 2026 (diagrams/gdsn-flow.svg; CIC states match §2.4 exactly)
- [x] Cross-links to portfolio tools in each section ✓ — June 11, 2026 (gtin.lailarallc.com, preflight.lailarallc.com, dimensions.lailarallc.com)

### Phase 3 — Polish & Publish

- [x] Print CSS review ✓ — June 11, 2026 (merged @page blocks, added img/break-inside rules, SVGs confirmed rendering)
- [x] Mobile layout pass ✓ — June 11, 2026 (body 15px, h3 16px, table 13px at 375px; SVGs 343px wide)
- [x] Date-stamp: "Verified June 2026" in page header ✓ (already present)
- [x] PDF generation ✓ — June 11, 2026
  - Renderer: playwright-core + system Chrome 149 (no separate browser download)
  - Command: `npm run pdf` → `dist/lailara-data-standards-cheat-sheet.pdf`
  - File size: 643 KB (0.63 MB) — email-safe
  - Text diff: 3 tokens hidden (TOC, verified-stamp); tool links visible in print with URL reveal — no unintentional content loss
- [x] Deploy to lailarallc.com/standards ✓ — June 11, 2026
  - Path deploy (not subdomain) per standing subdomain policy
  - Files live at site/public/standards/ in lailara-website repo
  - Update path: re-copy index.html, styles.css, diagrams/, and dist PDF (as data-standards-cheat-sheet.pdf) on any source change
- [x] Added to /work page — done in website repo (commit e0f4118), card under 'Compliance Guides'. NOTE: PLAN said 'Free Tools'; card landed under 'Compliance Guides' — placement TBD, separate website edit if it moves.
- [x] Update project-health tracker ✓ — June 11, 2026 (dep audit: 0 vulnerabilities; next due 2026-08-10)
- Launch post: write in chat against the live URL. Global rule: LinkedIn posts are never CC work.

---

## Possible future expansion (not planned)

These items were considered during build-out and decided ship-and-hold. Revisit only if the sheet expands.

- **Part 4 — Date-label conventions** — decided ship-and-hold, not building. Revisit only if the sheet expands.
- **EDI document-type section** — decided ship-and-hold. Include here or keep in separate toolkit pieces is moot unless the sheet expands.
- **Refresh cadence commitment** — no quarterly cadence commitment. Maintenance is event-driven (carrier rate changes, regulation updates) per the Recurring maintenance section.

## Project health — N/A items

Tests and `/ce:code-review` are N/A for this project — static HTML/CSS/SVG content page with no application logic to test. `/improve` ran 2026-07-27 (review + a11y/content fixes; see HANDOFF).

---

## Recurring maintenance

- [ ] **DIM divisor re-verification** — annually each January (carriers publish rate updates Dec–Jan)
  - Re-fetch: ups.com DIM weight page, fedex.com rate guides, pe.usps.com/text/dmm300/Notice123.htm
  - Also re-verify: USPS Ground Advantage DIM weight status (sources conflicted June 2026 — unresolved)
  - Update HTML freshness footnote and verification_log.md Part 5 DIM section

---

## Follow-up edits (cross-repo — cannot execute in this project session)

- [x] **Reverse link: rejection article → Part 2** — done in website repo (commit e0f4118, June 11 2026). Sentence added before Lailara CTA in "Find the mismatches before the pool does." URL used: `/standards#syndication` (path-based, not the stale subdomain listed above).

---

## Open Questions

- [x] Subdomain vs path — RESOLVED: lailarallc.com/standards (path deploy, June 11 2026)
- [x] Gate PDF or fully open — RESOLVED: fully open, plain download link; email gate deferred until Buttondown is wired (see DECISIONS.md)
- [x] EDI document-type section — RESOLVED: ship-and-hold, moved to future expansion (June 13, 2026)
- [x] Refresh cadence commitment — RESOLVED: no quarterly commitment, event-driven maintenance (June 13, 2026)

---

## Improvement History

### 2026-09-23 — Audit (health check only)
- **Findings:** 1 critical, 5 important, 5 nice-to-have
- **Top concerns:** Live lailarallc.com/standards lags origin/main — the e60c22e content fixes (Jul 31) were never deployed, so the live page still shows the wrong TiHi example (14x5=70 vs 12x6=72 called "identical"), FSMA 204 credited to "Congressional directive" with the FR doc number labeled as the docket, and the unverified "over 60 major retailers" claim (confirmed via curl). Content issues on HEAD: GLN row says to "register GLNs via GEPIR" (a lookup service, not registration); KeHE row says the each needs its own GTIN-14 (ITF-14), contradicting Part 1; Whole Foods "13-digit barcode" claim has no verification_log entry; FSMA 204 CTE list omits transformation. Workflow files stale (HANDOFF header 2026-06-13, dep audit overdue since 2026-08-10). Manual security/code/content pass replaced the automated /security-review, /ce:review and data-science-reviewer.
- **Action taken:** Audit only — no fixes this session
- **Next review:** 2026-12-22
