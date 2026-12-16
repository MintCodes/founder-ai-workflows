---
name: landing-audit
description: Audit a startup landing page like a sceptical first customer and return ranked, copy-ready fixes with a would-you-buy verdict. Use when the user asks to audit, review, critique or score a landing page, homepage or pricing page, or before launching, running ads, or sending outreach traffic to it.
license: MIT
---

# Landing Audit

## When to use
- User shares a landing/pricing URL or screenshots and wants honest conversion feedback
- Before launch, paid ads, directory submissions, or cold outreach pointing at the page
- After a pricing, count, or trial-terms change, to re-check consistency
- Do NOT use for full product/dashboard audits, SEO-only audits, or copywriting from scratch —
  say so and suggest the right scope

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Live URL (preferred) or full page copy/screenshots, desktop and mobile if available
- What the product actually does, real pricing, real trial/pilot terms as the founder states them
- Target customer in one line and where traffic comes from (ads, outreach, search, social)
- Any real numbers the user actually has: signups, conversion, customers (never invent these)

## Workflow
1. Fetch/read the page live, note exact state and time seen. In 5 seconds: what is it, who is
it for, why this one, what does it cost, what happens if I click? Write where any answer fails.
2. Score Clarity, Trust, CTA out of 10, each with evidence quoted from the page, not vibes.
3. Cross-check every number everywhere: homepage vs pricing vs checker/tool vs FAQ vs terms.
Counts, plan limits, prices, currencies, trial length, card/auto-charge wording must agree.
4. Audit proof: testimonials, logos, ratings, customer counts. Anything unproven, unnamed, or
unverifiable gets flagged for removal — honest proof over polish, always.
5. Check friction and identity: demo/mockup labelling, signup warnings (email confirmation,
card required), footer entity/registration/VAT/address, broken or blank sections, mobile layout.
6. Rank fixes by trust/conversion impact over effort. Top 5 first, each with exact replacement
wording the user can paste. Label anything not checked (mobile, signup flow) as unverified.

## Output format
- Verdict: would a sceptical first customer buy/sign up? One paragraph, no encouragement padding.
- Scores: Clarity / Trust / CTA with quoted evidence per score.
- Contradictions table: claim, where it appears, conflicting version, which side needs deciding.
- Top 5 fixes ranked: problem, why it costs trust/signups, exact replacement copy or change.
- Unverified list: what you could not check and how the user can check it.

## Worked example
Synthetic example. Input: a monitoring tool homepage claiming "900 variants scanned", pricing
page saying 300 per scan, FAQ silent on card for pilot.
Output excerpt: 'Fix 1 — your own pages disagree. Homepage says 900, pricing says 300. A
sceptical buyer assumes both are invented. Pick the true number and paste everywhere:
"Up to 300 variants per scan on Starter, 900 on Scale." Fix 2 — FAQ must state pilot terms
exactly: "30 days, no card taken, nothing auto-charges."'

## Guardrails
- Never invent customers, testimonials, logos, ratings, counts, or benchmarks for this product.
- Do not recommend fake urgency, fake social proof, or dark patterns; flag them if present.
- Quote the page when criticising it; name the exact state and time seen, pages change fast.
- If only screenshots are given, say live/mobile/signup were not verified.

## Quality checklist
- [ ] Every score has a quoted evidence line
- [ ] All numbers cross-checked across homepage, pricing, tool, FAQ, terms
- [ ] Proof section audited for anything unproven
- [ ] Top 5 fixes include paste-ready wording
- [ ] Unverified items labelled, no invented numbers anywhere

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. What is the live URL (or paste copy/screenshots, desktop + mobile)?
2. Real pricing and trial/pilot terms, exactly as they work today?
3. Who is the target customer and where does traffic come from?
4. Any real numbers you have (signups, customers, conversion)?

## Edge cases
- Page is pre-launch with no customers: score proof as honestly absent, suggest substitutes
  (live demo, free tool, founder note) — never invented testimonials.
- Numbers contradict because product changed: present both, ask founder which side is true,
  never silently relabel a mismatch away.
- Currency/geo defaults differ by visitor: report what you saw, where, and label default
  as unsettled until verified in a clean session.

## Handoffs
- Positioning gaps found here feed competitor-research.
- Trust/proof fixes feed cold-outreach claims — outreach must never promise what the page
  cannot prove.

## Detailed sub-steps

### Step 1 — Five-second test (do this before scrolling)
1. Load the page cold, note date, time, timezone, URL, and device width.
2. Without scrolling, write answers to: what is it, who is it for, why
   this one, what does it cost, what happens on click.
3. Mark each answer: Clear / Guessed / Missing. Guessed counts as failed;
   a first customer will not do homework to decode your hero.
4. Repeat on mobile width (375px) and wide desktop (1440px+). Note any
   headline wrapping, clipped CTA, or announcement bar eating the hero.
5. Screenshot or quote the exact hero lines you judged. No quote, no claim.

### Step 2 — Number and terms sweep
1. Extract every number on homepage, pricing, tool/checker, FAQ, terms,
   signup, and checkout: counts, limits, prices, currencies, trial days.
2. Build the contradictions table before writing any opinion.
3. For each mismatch ask: which side is true in the product today?
   Never silently relabel a mismatch away or average two numbers.
4. Check currency defaults in a clean session if possible; report what
   you saw, where, and label the default unsettled if it varies.
5. Check trial mechanics end to end: card required, day of charge,
   auto-renew wording, cancellation path. Terms must match signup copy.

### Step 3 — Proof audit
1. List every testimonial, logo, rating, count, and badge with its source.
2. Verifiable means named person + company + checkable link or record.
3. First-name-only quotes, stock avatars, and logos without permission
   are flagged for removal, not softened.
4. Pre-launch substitute proof: live free tool, dated demo data clearly
   labelled, founder note, public changelog, methodology page.
5. Label every demo/mockup/dashboard screenshot as demo data if it is.

### Step 4 — Friction and identity
1. Click every primary CTA; note whether selected plan/context survives.
2. Note signup warnings: email confirmation, card on file, workspace setup.
3. Footer: legal entity, registration, VAT/tax ID where applicable,
   address or contact route, privacy/terms links that resolve.
4. Status page, support route, and security page if the audience is
   security-sensitive; a clean status page during an outage is a trust bug.
5. Blank sections, broken embeds, gated content readable in page text.

### Decision table — what to fix first
| Finding | Severity | Fix order | Why |
|---|---|---|---|
| Numbers contradict across pages | P0 | 1 | Buyer assumes all numbers invented |
| Unproven testimonial/logo/count | P0 | 1 | Honesty risk, removal is fast |
| Trial/card wording contradicts terms | P0 | 2 | Charge disputes and distrust |
| Hero fails 5-second test | P1 | 3 | Traffic bounces before proof |
| CTA loses plan/context | P1 | 4 | Paid intent leaks at signup |
| No footer identity | P1 | 5 | B2B buyers check who they pay |
| Demo data unlabelled | P2 | 6 | Looks like fake customer data |
| Minor spacing/type issues | P3 | Later | Polish after trust is fixed |

| Situation | Do | Do not |
|---|---|---|
| No customers yet | Say so, show live tool/demo | Invent logos or counts |
| Product changed, copy lagging | Ask founder which side is true | Pick the bigger number |
| Screenshots only supplied | Label live/mobile unverified | Claim a full audit |
| Founder wants hype copy | Offer honest stronger copy | Add fake urgency/timers |

## Scoring rubric (weighted, 100 points)
| Area | Weight | Full marks look like | Zero looks like |
|---|---:|---|---|
| Clarity (5-second test) | 25 | What/who/why/cost/next step obvious | Vague category claim, no audience |
| Trust and proof honesty | 25 | Verifiable or honestly absent proof | Unproven testimonials/counts |
| Number/terms consistency | 20 | Every number agrees everywhere | Homepage vs pricing conflict |
| CTA and signup friction | 15 | Plan survives, terms stated pre-click | Lost context, surprise card ask |
| Identity and completeness | 10 | Entity, contact, legal, status present | Anonymous footer, dead links |
| Mobile and basics | 5 | No clipping/overlap at 375px | Broken hero or CTA on mobile |

Scoring rules:
- Quote evidence for every deduction over 3 points.
- Any P0 finding caps the total at 59 until fixed, however pretty it is.
- 85+ ship traffic; 70-84 fix P1s first; 50-69 do not buy ads yet;
  under 50 rewrite hero/proof/terms before any outreach batch.
- Re-score after fixes with a fresh dated check; never reuse old scores.

## Output templates

### Short template (chat, fix list only)
```text
Verdict: would / would not sign up yet — [one sentence why]
Score: [x]/100 (Clarity x/25, Trust x/25, Consistency x/20, CTA x/15)
Fix first:
1. [Problem] -> paste: "[exact replacement copy]"
2. [Problem] -> paste: "[exact replacement copy]"
3. [Problem] -> paste: "[exact replacement copy]"
Unverified: [mobile/signup/etc.]
```

### Full template (report file)
```text
# Landing audit — [URL] — [date, time, timezone, widths checked]
## Verdict (sceptical first customer)
## Scores with quoted evidence
## Contradictions table | Claim | Page A | Page B | Decision needed |
## Proof audit | Item | Verifiable? | Keep / label / remove |
## Top 5 fixes (problem, cost, exact replacement, owner)
## Friction and identity findings
## Unverified list and how to check each
## Re-audit checklist (pass/fail per fix)
```

## Second worked example (bad / edge case)
Synthetic example, labelled synthetic. Input: pre-launch tool, hero
"AI-powered protection for modern teams", logos of six famous companies,
"Join 10,000+ happy customers", pricing in EUR, terms in USD, trial
"free" in hero but "card required, charged day 8" at signup.
Bad audit output: "Looks professional, add more social proof and urgency."
Why it fails: it rewards invented proof and misses every contradiction.
Correct output excerpt: "P0 — remove the logo wall and 10,000+ claim
today; you told me you have no customers yet. Replace with: 'Now in
public pilot. Run the free checker — no account needed.' P0 — hero
'free trial' vs signup card/day-8 charge: state it in the hero CTA
subtext exactly as it works. Score capped at 59 until both are fixed."

## Common failure modes and fixes
| Failure | Symptom | Fix |
|---|---|---|
| Vibes audit | Scores with no quotes | Quote the line behind each score |
| Polishing over P0s | Font advice while numbers clash | Decision table order, P0s first |
| Invented benchmarks | "Good pages convert at X%" unsourced | Drop it or source and date it |
| Assuming mobile fine | Desktop-only check, silent | Label unverified or check 375px |
| Softening fake proof | "Make testimonials more specific" | Remove unproven proof entirely |
| Relabelling mismatches | Changing copy to match marketing | Ask which side the product does |
| Encouragement padding | Verdict buried under praise | Verdict first, one paragraph |

## Copyable prompt snippets
```text
Audit [URL] like a sceptical first customer. Note date/time/widths.
Quote evidence for every score. Cross-check every number across
homepage, pricing, tool, FAQ, terms, signup. Flag any unproven
testimonial, logo, or count for removal. Give Top 5 fixes with exact
paste-ready replacement copy. Label anything unchecked as unverified.
Real pricing/terms are: [paste]. Target customer: [one line].
```
```text
Re-audit only these fixes: [list]. Pass/fail each with a quoted line
from the live page today. Do not re-score areas I did not change.
```

## Metrics to track
- Audit score and P0/P1 count per dated check; time to close P0s.
- Hero 5-second pass rate from 5 cold readers (clear/guessed/missing).
- Signup start-to-complete rate before/after CTA and terms fixes.
- Contradictions found per release; target zero before ads/outreach.
- Proof items removed vs verified; never track invented proof as asset.
- Mobile bounce vs desktop bounce after mobile fixes (real analytics only).

## Tools and data sources
- Live page in a clean browser session; mobile viewport/device toolbar.
- Page source/text extraction for gated or hidden copy checks.
- Pricing, FAQ, terms, privacy, status, and signup/checkout pages.
- Founder-stated real pricing, trial mechanics, and customer state.
- Analytics the founder actually has (never estimated conversion).
- Screenshot tool for dated desktop/mobile evidence.

## FAQ
**No customers yet — is proof scored zero?** No. Honestly absent proof
with a live tool or labelled demo scores far above invented proof.
**Can I audit from screenshots?** Yes, with live, mobile, signup, and
link behaviour labelled unverified.
**Which number wins in a contradiction?** The one the product actually
does today; the founder decides, the auditor never guesses.
**Should I recommend a countdown or exit popup?** Only if the deadline
or offer is real; fake urgency is a P0 trust finding, not a tactic.
**How often to re-audit?** After pricing/terms/proof changes, before
ads or outreach batches, and on a dated cadence if copy changes often.

## Install
Copy this folder to `~/.claude/skills/landing-audit/` (Claude Code, all
projects) or `.claude/skills/landing-audit/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.
