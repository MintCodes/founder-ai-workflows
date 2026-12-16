---
name: ui-design-review
description: Review landing or product UI design against reference sites section by section, with exact fix values and premium component choices. Use when the user asks for design feedback, a design review, to clone or match a reference layout, or says a page looks like AI slop.
license: MIT
---

# UI Design Review

## When to use
- Founder shares a page/prototype and wants design feedback, not copy feedback
- Building a page based on named references (clone vs inspired must be settled first)
- A page reads as generic AI slop and needs a craft pass: motion, spacing, components
- Do NOT use for copywriting, conversion strategy, or brand identity from scratch — say so
  and suggest the right scope; honour design-only scope when the user states it

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Page URL or screenshots, desktop and mobile, plus what is final vs placeholder copy
- Reference sites the user admires, and fidelity level: clone layout/style or inspired-by
- Brand assets that must stay: logo, profile photo, colours, type, banner identity
- Constraints: framework, component libraries allowed, performance budget, deadline

## Workflow
1. Study references section by section first: nav, hero composition, type scale, spacing
rhythm, card shapes, section order, footer. Fidelity to the reference is the test when cloning.
2. Audit the page against that: hierarchy, whitespace, alignment, contrast, one accent colour,
content column width on wide screens, overlap/clipping, mobile rendering. Screenshot evidence.
3. Call out slop signals plainly: generic dark neon, dot grids, component soup, marquee/
carousel filler with broken loops, initial-letter avatars where a real photo belongs.
4. Specify motion properly: smooth scrolling with easing, entrance/exit animations, staggered
reveals, animated accordion/FAQ, hover micro-interactions, reduced-motion respect.
5. Recommend real components from libraries the user uses (React Bits, 21st.dev patterns:
Blur Text, Gradient Text, Spotlight Card, Star Border, Animated Content), restrained,
light-theme aware, no component soup. Name component, placement, and why.
6. Rank fixes with exact values (widths, sizes, spacing, durations), not taste adjectives.
Separate must-fix bugs from taste upgrades; label mobile/unverified if not checked.

## Output format
- Verdict: does it read premium or slop, and the three biggest reasons, with evidence.
- Section-by-section findings vs reference, desktop and mobile separately.
- Ranked fix list: problem, exact change/value, component to use if any.
- Motion spec: scroll behaviour, entrances/exits, accordion, hover, reduced-motion fallback.
- Unverified list: viewports/flows not checked.

## Worked example
Synthetic example. Input: funnel page, dark neon, looping marquee, JV initials avatar.
Output excerpt: 'Fix 1 — marquee loop breaks and adds nothing; replace with interactive
skill demo terminal, auto-cycle with progress bar, pause on hover. Fix 2 — initials avatar
reads placeholder; use the real profile photo everywhere. Fix 3 — no smooth scroll or
entrance motion; add Lenis-style eased scrolling, Blur Text hero reveal, staggered card
reveals, height-animated FAQ. Base: light premium, one deep-teal accent.'

## Guardrails
- Confirm clone vs inspired before building; never present inspired-by as the clone asked for.
- No carousels/marquees as filler, no fake counts/testimonials/timers in design mockups.
- Use the person's real photo/assets where identity matters; no placeholder monograms.
- Respect stated scope: design-only means design, unreworked copy is not final.

## Quality checklist
- [ ] References studied section by section, fidelity level confirmed
- [ ] Desktop and mobile checked, overlap/clipping hunted
- [ ] Fixes carry exact values, not adjectives
- [ ] Motion spec covers scroll, entrance/exit, accordion, reduced-motion
- [ ] Components named from real libraries, restrained, no soup

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Page URL/screenshots, desktop + mobile? What copy is final?
2. Reference sites, and clone or inspired-by?
3. Brand assets that must stay (photo, logo, colours)?
4. Libraries/framework constraints, or free choice?

## Edge cases
- User loves a niche banner/asset you would replace: keep it, design around it, do not
  argue taste twice.
- Reference is dark but brand is light (or reverse): flag the inversion risk explicitly
  before building, it is the classic prototype failure.
- Animation library blocked by CDN/audit sandbox: ship a no-library fallback so content
  never breaks, and say motion was not visually verified there.

## Handoffs
- Design fixes that change claims/proof feed landing-audit re-check.
- Final visuals (banner, repo social, post image) should match the page style system.

## Detailed sub-steps

### Step 1 — Settle fidelity before judging anything
1. Confirm clone layout/style vs inspired-by, in writing, before review
   or build. Presenting inspired-by as the clone asked for is the
   classic prototype failure; do not repeat it.
2. List reference sites and study them section by section: nav, hero
   composition, type scale, spacing rhythm, card shapes, section
   order, proof treatment, FAQ, footer.
3. Note reference theme (light/dark) vs brand theme. An inversion
   (dark build from light references) must be flagged before building.
4. Record brand assets that must stay: real photo, logo, colours,
   banner identity the user loves. Design around them, do not argue
   taste twice.

### Step 2 — Audit structure and craft
1. Hierarchy: one clear focal point per section, headline size steps
   that read at a glance, body text large enough on wide screens.
2. Layout: content column width at 1440px+ (a narrow ~700px column
   with small type reads unfinished), alignment grid, whitespace rhythm.
3. Bugs first: overlap, clipping, broken marquee/carousel loops,
   horizontal scroll, sticky elements covering content.
4. Colour: one accent, consistent surfaces, contrast ratios that pass
   for body text in both light and dark themes where supported.
5. Identity: real profile photo where a person appears; initial-letter
   avatars and stock faces read as placeholder.
6. Mobile separately at 375px: tap targets, stacking order, hero fit,
   menu behaviour. Label mobile unverified if not actually checked.

### Step 3 — Call out slop, specify the premium pass
1. Slop signals: generic dark neon, dot grids, gradient soup, component
   pile-up, filler marquees/carousels, fake counts/timers/testimonials.
2. Replace filler with function: interactive demo, terminal, product
   visual, or a section that earns its place.
3. Components from libraries the user actually uses (React Bits,
   21st.dev patterns: Blur Text, Gradient Text, Spotlight Card, Star
   Border, Animated Content), named with placement and reason.
4. Restraint rule: one hero effect, one card treatment, one accent.
   Component soup is slop with better marketing.

### Step 4 — Motion specification
1. Smooth scrolling with easing (Lenis-style), never hijacked/janky.
2. Entrance reveals: staggered, short (300-600ms), once, not replaying
   on every scroll pass. Exit states where sections swap content.
3. Height-animated accordion/FAQ, hover micro-interactions on cards
   and buttons, pause-on-hover for anything auto-cycling.
4. Reduced-motion fallback and a no-library fallback so content never
   breaks if a CDN or animation script is blocked.
5. State plainly where motion was not visually verified.

### Decision table — fix priority
| Finding | Severity | Fix |
|---|---|---|
| Overlap/clipping/broken loop | P0 bug | Exact values, screenshot proof |
| Theme inverted vs reference | P0 direction | Rebuild to agreed fidelity |
| Narrow column, small type wide | P1 | Widen column, raise type scale |
| Placeholder avatar/initials | P1 | Real photo everywhere identity shows |
| Filler marquee/carousel | P1 | Replace with interactive demo/section |
| No motion / janky scroll | P2 | Motion spec with durations/easing |
| Component soup | P2 | Cut to one treatment per section |
| Minor spacing drift | P3 | Token values, one pass |

| Request | Do | Do not |
|---|---|---|
| "Clone this layout" | Section-by-section fidelity | House style substitution |
| Design-only scope | Design findings only | Rewriting unreworked copy |
| User loves a niche asset | Keep it, design around it | Replacing it unasked |
| Dark reference, light brand | Flag inversion risk first | Silent theme flip |

## Scoring rubric (weighted, 100 points)
| Area | Weight | Full marks | Zero |
|---|---:|---|---|
| Reference fidelity | 20 | Section order/composition matched | Inspired-by sold as clone |
| Hierarchy and layout | 20 | Clear focal points, right column | Narrow column, flat hierarchy |
| Craft and bug-freedom | 20 | No overlap/clipping/broken loops | Visible bugs in hero/sections |
| Identity and assets | 10 | Real photo/logo, one accent | Initials avatar, stock faces |
| Motion quality | 15 | Eased scroll, staggered reveals, fallback | None, or janky component soup |
| Mobile rendering | 10 | Checked at 375px, clean stacking | Unchecked or broken hero |
| Honesty in mockups | 5 | No fake counts/proof/timers | Invented testimonials in design |

Scoring rules:
- Any P0 bug or theme inversion caps the score at 59.
- 85+ premium, ship it; 70-84 fix P1s; under 70 rebuild structure
  before adding effects. Effects never rescue broken layout.
- Every deduction needs a section name and, where possible, a value.

## Output templates

### Short template (chat fix list)
```text
Verdict: premium / slop — [three biggest reasons]
Fix first:
1. [Section] [problem] -> [exact change/value/component]
2. [Section] [problem] -> [exact change/value/component]
3. [Section] [problem] -> [exact change/value/component]
Motion: [scroll, entrances, accordion, hover, reduced-motion]
Unverified: [viewports/flows not checked]
```

### Full template (review file)
```text
# UI design review — [page] — [date, widths checked]
## Fidelity agreement (clone vs inspired, references studied)
## Verdict with evidence
## Section-by-section findings (desktop, then mobile)
## Ranked fixes | Section | Problem | Exact value/change | Component |
## Motion specification (durations, easing, fallbacks)
## Component plan (name, placement, why, restraint notes)
## Unverified list
## Re-review checklist (pass/fail per fix, side-by-side vs reference)
```

## Second worked example (bad / edge case)
Synthetic example, labelled synthetic. Input: founder asked to clone a
light, product-visual reference layout; build shipped all-dark neon,
dot grid, looping marquee, initials avatar, narrow column.
Bad review: "Looks modern and premium, maybe add more animations."
Why it fails: it praises the inversion, misses every bug, adds soup.
Correct output excerpt: "P0 direction — reference is light with product
visuals; this inverts it. Rebuild light, one deep-teal accent, column
widened from ~700px, type scale up. Replace marquee with interactive
demo, initials with the real profile photo, add eased smooth scroll
and staggered reveals with reduced-motion fallback. Score capped at
59 until fidelity is restored; invite side-by-side verdict."

## Common failure modes and fixes
| Failure | Symptom | Fix |
|---|---|---|
| Inspired sold as clone | "Based on" when clone asked | Confirm fidelity first, match sections |
| Theme inversion | Dark build, light references | Flag before building, rebuild |
| Taste adjectives | "Make it pop" with no values | Widths, sizes, spacing, durations |
| Component soup | Every effect on one page | One treatment per section |
| Filler motion | Marquee/carousel loops broken | Functional demo or cut section |
| Placeholder identity | Initials avatar, stock faces | Real photo/assets everywhere |
| Desktop-only review | Mobile silently broken | Check 375px or label unverified |
| Scope creep | Copy rewritten in design review | Honour design-only scope |

## Copyable prompt snippets
```text
Review [URL/screenshots] for design only. References: [sites].
Fidelity: clone layout and light style / inspired-by [pick one].
Study references section by section, then audit hierarchy, column
width, overlap/clipping, contrast, identity assets, mobile at 375px.
Rank fixes with exact values and named components from [libraries].
Specify motion: smooth scroll, entrances/exits, accordion, hover,
reduced-motion fallback. No fake counts/testimonials in mockups.
Label anything unchecked as unverified.
```
```text
Re-review only these fixes side-by-side against [reference]:
[list]. Pass/fail each with the section and value you observed.
```

## Metrics to track
- Review score and P0/P1 count per dated review; fixes closed per pass.
- Fidelity checklist pass rate vs reference, section by section.
- Viewports checked (375/768/1440) recorded per review, no silent gaps.
- Motion verified visually Y/N per effect; fallback tested Y/N.
- Time from review to founder verdict; divergence notes they raise.
- Post-ship: real engagement on redesigned sections vs before, if
  analytics exist; never invent conversion lift.

## Tools and data sources
- Live page/prototype at desktop and mobile widths, screenshots dated.
- Reference sites studied section by section, same widths.
- Component libraries the user uses: React Bits, 21st.dev patterns.
- Brand assets: real profile photo, logo, colours, banner files.
- Contrast checker and reduced-motion emulation where available.
- Founder's stated scope, fidelity choice, and asset constraints.

## FAQ
**Clone or inspired — which?** Whichever the founder picks, confirmed
before building; never present one as the other.
**Dark or light?** Match the agreed reference/brand; flag any inversion
risk explicitly before a line is built.
**How many effects is premium?** Few and consistent: one hero reveal,
one card treatment, eased scroll. Soup reads as slop.
**Copy looks weak too — fix it here?** Only if scope includes copy;
design-only means design, unreworked copy is not final.
**Animation blocked in preview?** Ship a no-library fallback, say
motion was not visually verified there, verify where it can run.

## Install
Copy this folder to `~/.claude/skills/ui-design-review/` (Claude Code, all
projects) or `.claude/skills/ui-design-review/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.
