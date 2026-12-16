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

## Install
Copy this folder to `~/.claude/skills/landing-audit/` (Claude Code, all
projects) or `.claude/skills/landing-audit/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.
