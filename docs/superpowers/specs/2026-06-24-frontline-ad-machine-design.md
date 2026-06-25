# Frontline Ad Machine — Design Spec

**Date:** 2026-06-24
**Owner:** Tanner Mosher / Frontline Web Designs
**Status:** Approved design, pre-implementation

---

## 1. Purpose

A chat-driven machine, operated through Claude with the Facebook Ads MCP, that turns a
photo or a one-line request into a complete, **paused** Meta ad campaign — creative,
copy, audience, and structure — ready for Tanner to review and flip live. After launch it
finds winners and spins controlled iterations off them.

It is built on the Andromeda-era media-buying model:

> **Avatar** = the specific person an ad is for (a Maui food-truck owner losing walk-ups
> because they're invisible online — not "small businesses").
> **Concept = Avatar + Template** — a repeatable ad structure with one avatar dropped in.
> **Iteration** = a controlled variation of a *winning* concept, changing exactly one layer
> (hook, headline, message, mechanism, features, or avatar).
> **Workflow:** identify avatars → define problems → define mechanisms → create concepts →
> launch → find winners → iterate on winners.

## 2. Locked decisions

| Decision | Choice |
|----------|--------|
| Scope | Frontline only (single brand; generalize to clients later) |
| Operation | Chat-driven through Claude + the Ads MCP; no separate app to host |
| Publish mode | Always build **PAUSED**; Tanner flips live himself. No auto-spend. |
| Starting avatars | (1) Maui tradesperson, (2) food truck / restaurant, (3) realtor / property manager |
| Image strategy | **Generic reusable template images**; the avatar lives in the caption, not baked into the image |
| Renderer | HTML/CSS template rendered headless to PNG (matches approved mockups; not AI image-gen) |
| Campaign structure | One persistent campaign; concepts = ad sets; iterations = new ads in the winning ad set |
| Home | `C:\dev\frontline-ad-machine` (outside OneDrive, per standing git rule) |

## 3. Templates (the constants)

Three reusable brand templates. The firefighter list is the **trust mechanism**; the
punchline and CTA are fixed. Only the avatar layer (caption + headline + audience) changes
per concept.

- **A — The Person:** photo on top → ember separator → firefighter list → punchline →
  FRONTLINE. wordmark + URL footer. Needs a photo.
- **B — Hard Truth:** no photo, left ember bar, hook question → firefighter list → punchline
  → "Free website sample →" CTA pill → footer. Hook stays universal; avatar lives in caption.
- **C — Client Win:** client site screenshot → ember separator → gold stars + proof stats →
  punchline → footer. Needs a screenshot + stat lines.

Fixed brand elements:
- **Firefighter list (verbatim):** Fires. / Floods. / Ocean rescues. / Mountain rescues. /
  Active shooter response. / Lift assists.
- **Punchline (verbatim):** "Between shifts," (white) / "I build websites." (ember)
- **CTA:** "Free website sample →" → https://frontlinewebdesign.tech/free-sample.html
- **Colors:** INK #0B1A23, EMBER #FF5630, WHITE #FFFFFF, DIM #C8C8C8, LGREY #646464, GOLD #D4AF64
- **Fonts:** Fraunces (headlines/list/punchline), Hanken Grotesk (body/footer/CTA)
- **Formats:** 1:1 1080×1080, 4:5 1080×1350, 9:16 1080×1920, 16:9 1920×1080

## 4. Starting concept lineup

| # | Avatar | Template | Problem (emotional driver) | What it achieves |
|---|--------|----------|----------------------------|------------------|
| 1 | Maui tradesperson (landscaper, contractor, handyman) | B — Hard Truth | Invisible online; customer hires the competitor they *could* find | Agitates the cost of no site; cheapest to test (no photo) → control |
| 2 | Food truck / restaurant | A — The Person | Customers can't find today's location, menu, or hours | Trust via the firefighter face; warm, story-led |
| 3 | Realtor / property manager | C — Client Win | Wants proof before paying | Tightest match — a real-estate win (realestateonmolokai.com) shown to real-estate people |

## 5. Architecture — the 5 parts

### 5.1 Brand Pack (config)
Single source of truth. A structured config (`brand.json` or equivalent) plus the render
template and an assets folder. Holds: colors, fonts, the 3 templates, firefighter list,
punchline, CTA, free-sample URL, headline bank, audience descriptions, avatar roster, and
Meta IDs — **ad account act_267215405285818, page 1131338323403419, pixel 1231807428404160.**
Nothing is hardcoded elsewhere.

### 5.2 Creative Renderer
Turns a template + inputs into the 4 PNG formats.
- **Inputs:** template id (A/B/C); for A a photo; for B a hook string; for C a screenshot +
  stat lines.
- **Process:** HTML/CSS template rendered headless at exact pixel dimensions → PNG. HEIC
  auto-converts to JPG via `pillow-heif` (confirmed working on this machine).
- **Output:** 4 PNGs per concept to an output folder, clearly named.
- **Why HTML, not AI image-gen:** the editorial layout needs exact type and pixel-precise
  composition; this route reproduces the approved mockups exactly.

### 5.3 Copy Engine (Claude-native)
Per avatar, writes:
- **Primary text:** firefighter contrast open → that avatar's specific problem → free sample
  offer. 3–5 short paragraphs. No em dashes.
- **Headline:** up to 5 from the bank, matched to the template, for Meta to rotate.
- **Description:** one proof/offer line.
- **Audience description:** from the locked descriptions, tuned to the avatar.

### 5.4 Deployer (Meta via MCP)
Builds the tree, all **PAUSED**:
1. Ensure/create the persistent "Frontline – Free Sample" campaign (objective: Leads, ABO).
2. Per concept: create ad set ($10/day, website destination = free-sample URL, broad
   Maui/Hawaii targeting + audience description, optimization goal per §7).
3. Upload the template image.
4. Create creative (image + caption + headline + description + "Free website sample →" CTA +
   link + page + pixel).
5. Create the ad. Status PAUSED.
Returns real Meta ad previews (`ads_get_ad_preview`) and a summary table.

### 5.5 Iteration Manager
After data: pulls cost-per-result per ad set via the MCP insights tools, names the winner,
and generates 3–5 controlled iterations (change exactly one layer) as new **paused** ads in
the winning ad set. Recommends killing losers and scaling winners.

## 6. Data flow (one run)

```
Tanner: "build the trades ad"  (or uploads a photo)
   → Copy Engine writes caption + headline + description + audience
   → Renderer produces 4 PNGs (HEIC auto-converted if needed)
   → Deployer uploads image, builds PAUSED campaign/ad set/creative/ad
   → Returns Meta previews + summary table
   → Tanner reviews in Ads Manager, flips live
   → (later) "find winners" → Iteration Manager builds paused iterations → repeat
```

## 7. Build-time decisions to verify (not blockers)

- **Objective/optimization:** start with campaign objective **Leads**, optimizing for
  **landing-page views** (correct until the pixel has enough sample-request events), then
  switch to a custom conversion once the free-sample page fires one. Verify the pixel's
  actual events at build time via the MCP before choosing the optimization goal.
- **Custom conversion:** check whether a "sample request" event/custom conversion exists on
  pixel 1231807428404160; if not, note it for later setup.

## 8. Error handling & safety rails

- **Always PAUSED**, never auto-activated — no surprise spend.
- **Confirm real values** (URL, client stats, prices) before deploying — no placeholders
  going live (standing rule).
- **Missing photo → fall back to Template B** automatically.
- **Render failure → report and stop**; never deploy a half-built creative.
- **MCP error (page perms, objective not allowed, etc.) → surface the error + relevant help
  article and stop before building anything partial.**
- **Leadgen note:** the page has not accepted Leadgen TOS — use website destination, never
  native lead forms.

## 9. Verification / testing

- **Dry run:** render the 4 PNGs and show them before any MCP write.
- **Meta preview:** use `ads_get_ad_preview` to render the real in-feed preview before flip.
- **Tree check:** confirm campaign/ad set/ad created and PAUSED via `ads_get_ad_entities`.
- **No-spend guarantee:** verify every entity's status is PAUSED before handing back.

## 10. Deliverables

- `brand.json` (or `brand-pack.md`) — locked config
- `templates.html` + render script (`render.py` or `render.mjs`)
- Refined **Project Instructions** — upgrade of the existing Ad Maker Prompt to encode the
  avatar → concept → iteration workflow, the generic-image/caption-avatar rule, and the
  PAUSED rule
- **Deployment playbook** — the exact MCP call sequence
- `assets/` — Tanner's photos (A1/A2/A3) + client screenshots

## 11. Out of scope (for now)

- Multi-client / multi-brand support (single brand only; revisit later)
- Auto-launching live campaigns (always paused by design)
- Native Meta lead forms (blocked by TOS; website destination only)
- A standalone hosted app UI (chat-driven by design)
