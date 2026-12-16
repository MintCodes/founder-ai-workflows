---
name: cold-outreach
description: Write founder-to-peer cold emails and LinkedIn invites that read like a human wrote them, each with a dated company-specific hook. Use when the user asks for cold email, cold outreach, pilot outreach, leader outreach, partnership emails, or follow-up bumps.
license: MIT
---

# Cold Outreach

## When to use
- Founder wants first-touch emails/invites to named leaders, pilots, or partners
- A new leader joined a target company, or a dated trigger happened (launch, incident, hire)
- Writing a day-4 bump or acceptance follow-up that does not sound automated
- Do NOT use for mass mail-merge, bought lists, or bulk automated DMs — say so; volume
  without per-company hooks burns domains and accounts

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Target company + named person, with role verified current (check date, people move)
- One dated, verifiable fact about THEIR company: flag, launch, hire, incident, post
- What the sender honestly offers today, real proof only (no invented customers/counts)
- Channel and limits: email, LinkedIn invite (200 chars), InMail; sending identity

## Workflow
1. Verify identity first: right company (not a namesake), right person, current role. If the
person left or role is unverified, stop and say so — never pitch a stale title.
2. Verify the hook on the sending day. Dated flags stay dated; never call anything "live"
without a same-day check. Drop stale hooks rather than stretching them.
3. Open with their fact, not your product. One specific sentence a peer would write.
4. Bridge in one line: what you built and why it matters to that fact. No feature list.
5. Close with a soft, natural question a human would ask. No reply-YES bait (it reads as
spam and gets marked), no calendar link in email 1, no pilot/pricing terms before a reply.
6. Different angle per company, under 110 words for email. Read it aloud: if it sounds like
a template, rewrite. One person, one sequence, stop on any reply.

## Output format
- Per target: recipient + verified role + hook with date/source, subject line options (2),
  message body ready to send, word/character count.
- Bump message (day 4) that adds one new fact, never "just bumping this".
- Flags: anything unverified, stale, or needing a sending-day re-check, listed plainly.
- Nothing is sent by this skill — human approves exact text and recipient first.

## Worked example
Synthetic example. Input: security lead at a wallet company, lookalike domain flagged 2 Dec.
Output excerpt: 'Subject: tr3zor-style domains / Saw a homograph of your domain flagged on
2 Dec — still resolving when I checked this morning. I build lookalike monitoring for
crypto/fintech teams and put together the evidence pack for that one. Worth me sending
it over?' Note: dated flag, soft question, no terms, no reply-YES.

## Guardrails
- Never invent customers, testimonials, counts, scan results, emails, or contact roles.
- Never guess email patterns; only verified published addresses or platform invites.
- No reply-YES CTA, no "hope you're well", no fake familiarity, no mass identical bodies.
- Respect platform limits and warnings; stop immediately on any restriction signal.

## Quality checklist
- [ ] Recipient identity and current role verified, with date
- [ ] Hook dated, sourced, re-checked for sending day
- [ ] Under 110 words, soft question close, no terms before reply
- [ ] Reads founder-to-peer out loud, different angle per company
- [ ] Human approval required before anything sends

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Which companies/people, and are their roles verified current?
2. What dated fact do we have per company, or should I research hooks first?
3. What can we honestly claim today (real proof only)?
4. Channel: email, LinkedIn invite, or both? Any daily caps?

## Edge cases
- No verified email for a leader: use LinkedIn invite, do not pitch support/scam-report/
  law-enforcement mailboxes.
- Hook domain no longer resolves: say "flagged on [date]", never "live phishing now".
- Person's profile says no outreach: honour it, remove from list, note do-not-contact.

## Handoffs
- Evidence hooks come from lookalike-check; positioning angles from competitor-research.
- Landing page must prove whatever outreach implies — run landing-audit before a big batch.

## Install
Copy this folder to `~/.claude/skills/cold-outreach/` (Claude Code, all
projects) or `.claude/skills/cold-outreach/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.
