# Founder AI Workflows

Free agent skills I actually use to run my startup. No fluff, no
"10,000 prompts" dump — five workflows that do real work:

| Skill | What it does |
|---|---|
| [landing-audit](skills/landing-audit/SKILL.md) | Audits your landing page like a sceptical first customer: clarity, trust, CTA, contradictions |
| [cold-outreach](skills/cold-outreach/SKILL.md) | Founder-to-peer cold emails that don't read like spam |
| [competitor-research](skills/competitor-research/SKILL.md) | Maps competitors, pricing, positioning gaps |
| [lookalike-check](skills/lookalike-check/SKILL.md) | Finds phishing lookalike domains impersonating your brand |
| [ui-design-review](skills/ui-design-review/SKILL.md) | Design review against reference sites, section by section |

## Install

Each skill is a folder with a plain `SKILL.md` in Agent Skills format
(frontmatter trigger description, workflow, output template, worked
example, guardrails, checklist). No API keys, no scripts, nothing
runs automatically.

```bash
git clone https://github.com/MintCodes/founder-ai-workflows
cp -r founder-ai-workflows/skills/* ~/.claude/skills/   # Claude Code, all projects
# or per project: cp -r founder-ai-workflows/skills/* .claude/skills/
```

Or paste any `SKILL.md` into Cursor rules or any AI chat (Claude,
GPT, DeepSeek, local models) as instructions — it's structured
text, no lock-in. A human approves anything customer-facing before
it is used.

## Why free?

I build [Impostro](https://impostro.com) — lookalike-domain
monitoring for crypto, fintech and SaaS teams. The lookalike-check
skill shows you the problem; the
[free checker](https://impostro.com/lookalike-domain-checker) runs
it in seconds, and Impostro watches it continuously with evidence
packs for registrar takedowns.

New skills and products land in my newsletter first — subscribe on
the funnel page / impostro.com.

## Rules these skills follow

- Verify live, label unverified, never invent customers, counts or proof
- Short, direct, founder-to-peer tone
- Every claim checkable by the reader

MIT licence. Built by Justas Vaitkus, Vilnius.
