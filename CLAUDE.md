# Quokka Labs content engine — working rules

Read `engine.config.json` at the start of any content task: it holds the brand, author, pillars, audience, voice and cadence.

- Scope: 3 pillars only (sub-pages per pillar in `engine.config.json`; link posts to the matching service page) — Artificial Intelligence · Product Engineering · Security & Governance. Never: Consumer app news; Crypto and trading; Blockchain, NFT and Web3; AR/VR; IoT.
- Audience: CEOs, CTOs, Founders and VP Engineering at enterprises; Founders, CPOs and CTOs at Series A to C companies, mostly in the USA (primary) and India (secondary). Write in English; use US spelling and US examples first.
- Propose the topic first and wait for approval before writing; one topic at a time, covered across formats.
- Build from current, dated sources: the newest digest in `scanner/sources/digests/`, and check `analytics/opportunities.json` / `analytics/reports/latest.md` before proposing topics — the site's own Search Console and GA4 data come first. Site data is shared manually by Meenakshi (`analytics/manual/` or in chat); never pull it yourself.
- Rank every topic by ICP fit with the rubric in `engine.config.json` → `icp`; developer-only stories don't make the list.
- Check `seo-audit/reports/latest.md` before publishing advice: fix critical site issues before writing more content.
- Never invent numbers. Every figure needs a dated source; site numbers need their date window.
- Voice: The Architect: warm in tone, cold in claims; solution-first; practical, clear and proof-led. Blog, Indie Hackers, Medium, Reddit, newsletter, Instagram and YouTube Shorts in the Quokka Labs brand voice; LinkedIn posts in Meenakshi Mehta's own voice. Full guide: brand/tone-guide.md. Never use: In today's fast-paced world, delve, leverage, navigate the landscape, game-changer, unlock, unleash, revolutionize, seamless, it's important to note, In conclusion, let's dive in, end-to-end, cheaper, cost-effective, affordable, value for money, robust, cutting-edge, next-generation, game-changing, revolutionary, best-in-class, world-class, supercharge, empower, disrupt, synergy, journey, magic, effortless, 10x, one-stop shop, we do it all, no hype, beyond development, not a menu, share your requirements, as per your requirements, we can build anything, our developers, manpower, man-hours, resource augmentation, we operate your workflows, managed operations.
- Rule: Never name competitor companies in any content
- Rule: Never use price or cost language (cheaper, cost-effective, affordable, value for money)
- Brand tone: follow `brand/tone-guide.md` for every piece. Where it conflicts with this file, this file wins: say "AI-native engineering and solutions company" (no "end-to-end"); CTA is "Book an AI-Native Assessment" (not "Book a Free Architecture Review"); never use em dashes; the guide's competitor research (Part 2) is internal reference only and competitor names never appear in content; don't use "From problem statement to scale" as a tagline until it is confirmed.
- Cadence: 1 deep post, 3 decode posts and 5 LinkedIn posts a week; 1 Instagram post a day; 1 LinkedIn newsletter a week.
- Industries to focus examples and topics on: Healthtech, Fintech, Edtech, Event management, SaaS, Lifestyle, Real estate.
- CTA: end of blog, decode, newsletter and QL posts = "Book an AI-Native Assessment"; mid-post = a related Quokka Labs service page or case study; Meenakshi's personal LinkedIn posts = "Subscribe to the AI-native engineering newsletter".
- Skills live in `.claude/skills/`; docs in `docs/`. Don't publish, schedule or send anything without an explicit go-ahead.
