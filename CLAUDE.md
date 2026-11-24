# Quokka Labs content engine — working rules

Read `engine.config.json` at the start of any content task: it holds the brand, author, pillars, audience, voice and cadence.

- Scope: 5 pillars only — Product-led growth · Pricing & packaging · Sales & GTM · Marketing & demand · Retention & expansion. Never: Consumer app news; Crypto and trading.
- Audience: SaaS founders, product managers, growth, marketing and sales leaders. Write in English.
- Propose the topic first and wait for approval before writing; one topic at a time, covered across formats.
- Build from current, dated sources: the newest digest in `scanner/sources/digests/`, and check `analytics/opportunities.json` / `analytics/reports/latest.md` before proposing topics — the site's own Search Console and GA4 data come first.
- Check `seo-audit/reports/latest.md` before publishing advice: fix critical site issues before writing more content.
- Never invent numbers. Every figure needs a dated source; site numbers need their date window.
- Write as Meenakshi Mehta: Practical, clear and direct, proof-led; a practitioner explaining to a smart peer. Never use: In today's fast-paced world, delve, leverage, navigate the landscape, game-changer, unlock, unleash, revolutionize, seamless, it's important to note, In conclusion, let's dive in.
- Skills live in `.claude/skills/`; docs in `docs/`. Don't publish, schedule or send anything without an explicit go-ahead.
