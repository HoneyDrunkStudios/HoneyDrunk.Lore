---
source: "https://dev.to/xleonmoon/3-people-signed-up-for-my-unity-tool-and-never-used-it-my-free-tier-was-broken-30a5"
title: "3 people signed up for my Unity tool and never used it — my free tier was broken"
author: "xleonmoon-eng"
date_published: "2026-12-27"
date_clipped: "2026-12-28"
category: "Solo Dev / Indie SaaS"
source_type: "rss"
---

# 3 people signed up for my Unity tool and never used it — my free tier was broken

I'm a solo indie dev building [Unity Text Extractor](https://unitytextextractor.tech/), a Windows tool that scans a Unity project folder — C# scripts, prefabs, scenes, .asset files — and exports every hardcoded/UI string into one CSV with file and line number, ready for Unity Localization, I2, or a human translator.

Three people registered. None of them ever exported anything. Their free credits sat untouched for weeks.

Last night I finally emailed them and asked why. One replied within hours, in full:

> Actually, the free credits are too few.

He's right, and it's my design mistake. Here's how my pricing works: scanning and preview are free, you get 10,000 free export characters, and exports are all-or-nothing — if your project has 40,000 characters of text and you have 10,000 credits, the export is rejected entirely. No partial CSV, no "here's the first 10,000 characters."

From my side, that logic felt clean. From the user's side, the free tier is a locked door: you can't finish a single real export, so you never see the actual output, so you never pay $3.99 for 150,000 characters. The free tier was supposed to prove the tool works. Instead it proves nothing.

What I'm weighing now:

1. **Raise the free tier** to 50,000 characters — enough for a small game's complete export, so people actually experience the result.
2. **Partial export** — let people export up to their balance, so 10,000 credits always produces a real (if incomplete) CSV.
3. Both.

The risk with a generous free tier is obvious: a small game might never need to pay. But a free tier nobody can use converts at exactly 0%, which is where I am now. Zero paying users, three silent registrations, one honest email.

If you've shipped a tool with a credit-based free tier: what felt fair to your users? Did partial results help, or did people just take the free output and leave?

The tool is at [unitytextextractor.tech](https://unitytextextractor.tech/) if you want to see what 10,000 characters of free tier currently gets you. Feedback welcome — especially the blunt kind.
