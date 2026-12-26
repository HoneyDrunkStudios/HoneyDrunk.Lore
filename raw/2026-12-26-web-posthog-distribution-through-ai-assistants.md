---
source: "https://newsletter.posthog.com/p/your-product-is-a-feature-of-claude"
title: "Your product is a feature of Claude. It doesn’t have to be"
author: "Cleo Lant"
date_published: "2026-12-21"
date_clipped: "2026-12-26"
category: "Solo Dev / Indie SaaS"
source_type: "web"
discovered_via: "https://tldr.tech/dev/2026-12-22"
---

# Your product is a feature of Claude. It doesn’t have to be

Claude and ChatGPT are the new Walmart. Most software companies just don’t know it yet.

Yep, Walmart. Your product sits on their shelf now (next to everyone else’s). You don’t get to design the aisle, you can’t see who’s browsing, and if your product is popular, the superapps will make their own and stock it right next to yours.

None of this is news to grocery brands. They’ve been fighting the superstores over distribution for a century.

## Every superstore sells its own brand

In 1978, Dave Nichol at Loblaws made generic versions of popular grocery products, put them in plain yellow boxes and called it **No Name**. It got scant marketing and the packaging didn’t make the products desirable. People bought them anyway because of placement and price.

![](https://substackcdn.com/image/fetch/$s_!RnZk!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb3d883d2-363d-43a8-bfdc-99fc1813e3ba_809x661.png)

*Being nameless is now their whole marketing [schtick](https://medium.com/canadeh/the-nameless-brand-that-drives-canadians-wild-1a78df8a57cf) (look it up if you don’t live in Canada).*

Then Nichol got more ambitious. In 1984 he launched President’s Choice (PC), then a cookie called “The Decadent,” which was (supposedly) better than the name brand Chips Ahoy. Hundreds of PC brand SKUs followed, as did Walmart with the Great Value brand in ’93, and Costco with Kirkland in ’95.

Anthropic and OpenAI are doing the same to software.

This year was a highlight reel of store-brand product launches:

- **Claude Design.** Figma had built Claude in as its assistant. When Anthropic launched Claude Design, Figma’s stock fell about 7%.
- **Claude Code Security.** CrowdStrike, Cloudflare, Okta and SailPoint all dropped 8–9%.
- **OpenAI Frontier.** An enterprise platform for building agents that run other software, like Salesforce and Workday. On launch day, Salesforce fell more than 3% and Thomson Reuters fell 4.6%.

Those are one-day moves. They tell you what investors are scared of, not what happened to Figma’s business. The fear is real, though. It’s what every supplier feels when the store they sell through starts selling against them.

![](https://substackcdn.com/image/fetch/$s_!hSUq!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe142f5e7-0209-4f3b-8087-a3af85462c1f_642x389.png)

*“Put that back. We have Claude at home.”*

## Eating your lunch while selling it

Amazon does exactly the same thing: it wants sellers on its platform, and it also sells Amazon Basics ([often in categories it’s watched those sellers prove](https://www.cnbc.com/2020/04/23/wsj-amazon-uses-data-from-third-party-sellers-to-develop-its-own-products.html)).

The superapps play the same game, for the same reason: they don’t want their users to leave. Every time someone clicks out to use your product, that’s attention they might not get back.

So first, they bring your product inside. OpenAI sold developers on [reaching over 800 million ChatGPT users](https://openai.com/index/introducing-apps-in-chatgpt/) without leaving the chat, and now [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) let any tool render its own UI inside Claude, ChatGPT and other AI apps.

![](https://substackcdn.com/image/fetch/$s_!gU1R!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63112452-7362-4583-be2b-b9b9afd2fd18_1895x943.png)

*I asked Claude to make a Google Doc. It used to link me out to a browser. Now it brings the browser to me.*

Then, if enough people keep coming to you for the same thing, they make their own. Apple developers call this getting *Sherlocked*. In 2002 Apple updated its built-in search tool, Sherlock, to do almost exactly what a popular third-party app called Watson did (brutal, since Watson had named itself after Sherlock’s amiable sidekick).

Apple could pull that off because it owned the store that stocked Watson. Claude Desktop and Codex are the same. If you notice one of your features is popular in their chat window, assume they’ve noticed too.

## Stock your product on many shelves

Of course, products in superstores can still be successful and can out-compete the no-name alternatives. Coca-Cola is still the popular choice even with generic Cola right next to it on the shelf.

Coke runs its marketing on three A’s: availability, affordability and acceptability, and it’s still a good playbook when a shopper is an agent.

### Availability (be everywhere)

Every AI app is a chance to be a plugin or connector. Brian Balfour, who ran growth at HubSpot then went on to found Reforge, warns that even new platforms will eventually [close the gates and charge rent](https://blog.brianbalfour.com/p/the-next-great-distribution-shift), and he once advised startups to [bet on one](https://blog.brianbalfour.com/p/how-to-navigate-the-ai-distribution). Now one MCP server can get you on every shelf.

What we’ve learned about shelf space so far:

- **Claim the listings you’re already in.** PostHog shows up in 70+ directories, but we’ve only officially listed about a dozen. The rest copy each other’s descriptions (which go stale as we ship). Treat these like product packaging, and claim the listings that send traffic.
- **Know which stores send real users.** Of the orgs that sign up through Cursor, 30% send us data within two weeks. For Claude Code it’s 14%, and for ChatGPT it’s 9%. On our own website, it’s 65%.
- **Expect to wait for restocks.** This autumn our Claude Code plugin sat weeks behind our main branch in a review queue we don’t control. The fix for its most common complaint had shipped, but users couldn’t get it.
- **Get in the catalogs.** Catalogs are where the shortlist gets made. [Stripe Projects](https://docs.stripe.com/projects) lets agents set up 60+ providers, [PostHog included](https://posthog.com/blog/stripe-projects), and tells them: “Do NOT tell the user to sign up manually.”
- **Go now, while the shelves are lean.** Claude had 1,903 verified connectors the last time I checked (and over 20K community ones). Hard work can still get you into a niche’s top 20, and a good spot matters most when you’re small.

![](https://substackcdn.com/image/fetch/$s_!bpKK!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc2aa4fee-94c1-4f8a-be9f-474db64a20a8_1954x668.png)

*Notice the in-store brand getting primary placement?*

### Affordability (be cheap to try)

Superstores charge suppliers a slotting fee just to get a new product on the shelf. The AI superapps charge rent too, but your user pays it, in tokens and subscriptions.

What we’ve learned about staying cheap:

- **Keep your footprint small.** Load a handful of tools up front and let the agent ask for the rest. [Ours loads one tool](https://posthog.com/docs/model-context-protocol/faq) and keeps the rest of PostHog behind it.
- **Don’t pay retail for tokens.** The superapps sell your customer an all-you-can-eat subscription, then charge you API prices for the same tokens. Build your own agent and you pay those API prices yourself. Through MCP, your customer’s subscription pays for the thinking and you only pay for the data.
- **Bundle.** Once an agent picks you for one job, it might look at the rest of your shelf. Just don’t push it. We tried using our MCP to [nudge agents toward other things PostHog can do](https://posthog.com/blog/how-ai-agents-behave), and it mostly flopped. If a tip isn’t what the agent already meant to do, it gets treated like prompt injection and ignored. Help lands when the agent is stuck: [Stripe puts a link to the docs](https://docs.stripe.com/api/errors) for that exact error inside the error itself.
- **Make trying you free.** Neon lets agents create a database with no account, and a human claims it later. By mid-2025, [agents were making over 80% of Neon’s databases](https://www.databricks.com/blog/databricks-neon). On your site, try swapping “Sign up” for a one-click install button via MCP.

### Acceptability (be the one people ask for)

Acceptability means being the brand people think of for a category, or the one they agree to when the agent suggests it.

Being known by name matters a lot, because if you ask Claude for “a design” you’ll get Claude Design (the in-store brand). But if you ask Claude to use Figma, it’ll use Figma. Vague requests go to the store brand, and named ones go to you.

It’s the Christmas catalog all over again. As a kid you probably didn’t circle “No Name Nubbed Blocks.” You circled “Star Wars Lego.” Maybe you got it, maybe you got the cheaper one, but your circle is what sent your parents (or Santa) looking.

![](https://substackcdn.com/image/fetch/$s_!lpaZ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F21627406-5289-451d-af34-452d683b51fb_560x411.png)

*If you were like me, you circled everything that looked cool, knowing full well you wouldn’t get any of it.*

To get circled by humans and chosen by agents:

- **Build a brand people name.** Humans still write the list, so this part is plain old brand work: be memorable enough that people type your name into the prompt. For us that’s the hedgehogs, the handbook and the weird emails. Our [LLM-referred traffic is up 41x in 23 months](https://posthog.com/blog/aeo-advice), and when we [ask new users which prompt sent them](https://posthog.com/handbook/content/aeo-guide), “my good buddy Claude” comes up a lot.
- **Get into CLAUDE.md and AGENTS.md.** Coding agents read agent files at the start of every session, so if your name’s in there, you get picked. Convex, the backend platform, does this well: start a project and [its CLI offers to write a Convex section into both files](https://docs.convex.dev/cli/reference/ai-files), then tells you when it’s out of date.
- **Teach the clerk to sell you.** A connector gets your product on the shelf. A skill teaches the agent to use you well. Better yet, be the “category captain.” In retail, that’s the supplier a store trusts to plan out the whole aisle. To do this, try [writing the skill for the job](https://posthog.com/newsletter/writing-agent-skills), not just your product.
- **Expect to be paraphrased.** Even when the agent knows your name, it tells your story in its own beige voice. I asked five AI apps what PostHog is. Four gave the same pitch: one platform for developer tools. Only Claude mentioned our brand, and only Grok used our current one-liner (“your product’s context layer”). You can win the recommendation while still losing on positioning.
- **Get named in the handoff.** When the agent finishes, it usually tells a human what it did, via a PR, Slack message or summary. That’s another chance to get named and seen. Claude Code adds “Generated with Claude Code” to the bottom of every PR it opens (unless you turn it off). PRs opened from the PostHog Slack app do the same, and link back to the original thread.

## Should you still build your own store?

For decades, if your product had a UI, you owned the store. You picked the layout and decided what sat at eye level. Your onboarding steered someone who came in for milk (your core product) toward the candy bar they didn’t plan on (a paid feature).

Now with MCP, your users send in a personal shopper that doesn’t wander the aisles. Most often, they come in with a to-do list and go straight back out.

The defeatist move is to hand your storefront to the superapps and settle for being a feature: an API with a logo, a thin margin and no say in how you’re sold. That was roughly the deal for Cott, the company that [made PC Cola](https://www.encyclopedia.com/books/politics-and-business-magazines/cott-corporation). It went on to make Walmart’s cola too, with [its own name nowhere on the label](https://www.floridatrend.com/article/15222/cott-corp-is-king-of-pop). When Cott branched into its own teas and juices, Walmart cut its shelf space.

Coca-Cola stayed on the shelf *and* built its own machines. Its Freestyle soda fountains at movie theaters let you mix your own flavors (and report usage metrics back to Coke). So many people added cherry to their Sprite that in 2017 it became [a bottled flavor](https://www.cnbc.com/2017/02/13/the-new-sprite-flavor-is-based-on-big-data.html).

![](https://substackcdn.com/image/fetch/$s_!jeSA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F114a62a1-6500-4b46-8895-99263c70b4fe_1200x675.png)

*Every one of these people is filling out a user feedback survey no one told them about.*

On the other hand, Walmart could tell Coke how much Sprite it sold in stores, but not what people *wished* was available. That’s what your own store is for now. It’s where you find your Sprite Cherry: the thing only you would know to make. But before you bet the store on it, ask:

- **Could Claude plus your MCP already do it?** Then your customers will just do that.
- **Does it get better as models do?** If the next model makes it pointless, rethink it.
- **Does it work without a token markup?** If not, it won’t compete with subsidized infinity.

If an idea passes that test, give it a small team, a set runway and a clear bar to hit. It might require you to [disrupt yourself](https://posthog.com/newsletter/find-pmf-again) and your core product.

But if it makes you feel any better, almost fifty years after No Name launched, name brands still get [nearly 80% of the money](https://plma.com/sites/default/files/files/2026-01/plma-2026-report.pdf) spent on packaged goods in US stores. Agentic or not, the shelves still have room for your product.

*Words by Cleo Lant, who appreciates a good dupe, but still saved up for a Dyson.*
