---
source: "https://developers.googleblog.com/using-decision-models-with-a2ui/"
title: "Using decision models with A2UI"
author: "Greg Spencer, Vishal Motwani"
date_published: "2026-12-21"
date_clipped: "2026-12-30"
category: "AI / LLM Research & Tooling"
source_type: "rss"
---

# Using decision models with A2UI

[A2UI](https://a2ui.org/) is an open protocol that lets an AI agent show a user interface instead of only text. The agent describes a screen, such as a form or a card, and the app draws it with its own native components. The A2UI Agent SDK helps an agent write that description. With an LLM, the description is usually written in A2UI Express, a compact format that the SDK turns into A2UI messages.

`a2ui-agent-experimental`, now on [PyPI](https://pypi.org/project/a2ui-agent-experimental/), extends the Agent SDK so that a decision model makes the choices behind a screen and the LLM writes only the content. The clip below is the Typeahead sample from A2UI Labs, the project’s samples repository: a meeting card forms while the request is still being typed.

The Typeahead sample, recorded with gemini-decision-2. A small extraction model pulls the values out of the sentence, and decision calls choose the card, place each value in its slot and switch optional parts on.

## Behind the scenes of generating UI

When an LLM writes a UI in A2UI Express, the Agent SDK streams the updated A2UI JSON to the client each time an expression is complete, so the screen fills in while the LLM is still writing. Even so, the screen cannot fill in faster than the LLM generates tokens. Before the LLM generates its first token, it also has to read the full component catalog. In our tests on 16 structured screens, such as forms, catalogs, receipts and dashboards, that came to about 5,500 input tokens per generation.

While writing a screen, the LLM makes five implicit decisions in one generation:

1. Whether the turn needs a screen
2. Which components to use
3. How to lay them out
4. Which optional components to include
5. What value goes in each slot.

Each is a choice and many times it is only among the components and templates the developer has already defined, yet the LLM writes every one of them out, token by token.

## What does a decision model change?

`a2ui-agent-experimental` is an extension package for the A2UI Agent SDK in Python. It lets a decision model explicitly make the decisions which were previously handled implicitly by the LLM. This makes screens faster, cheaper and more predictable. Letting a decision model make a screen’s choices was highlighted in [October’s post](https://developers.googleblog.com/fast-reliable-a2ui/), [Fast, reliable A2UI with swappable inference formats](https://developers.googleblog.com/fast-reliable-a2ui/), which pointed to [jev2ui](https://github.com/dglazkov/jev2ui), as an example of how it could be approached. This extension turns that idea into reusable patterns in the SDK, so an existing agent keeps its catalog, its LLM, and can still fall back to A2UI Express when needed.

A decision model is ideal for choices. The SDK sends it a `DecisionBatch` of typed questions: a boolean such as `gate:needs_ui`, a choice such as `route:template`, or a score. The model answers the questions in a batch in parallel and returns a probability with each answer. It can only pick from the options a question lists, so it cannot produce a component that isn’t in the catalog. Batches also chain: once `route:template` picks the meeting template, a small extraction model pulls the values out of the request, and the next batch asks which slot each value belongs in.

[The same three questions, written out by an LLM and answered in parallel by a decision model.](https://a2ui.org/guides/decision-models/)

Answering batches of decisions in parallel is what makes screens appear sooner. In the Typeahead sample’s benchmark of 30 batches, a batch of about five questions took 113 ms at the median on [Jev](https://docs.typesafe.ai/), a decision model from TypeSafe, and 317 ms on [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) (`gemini-decision-2`), which Google released on December 15. Jev is faster on this benchmark for simple workloads. For larger catalogs and requests that include media, `gemini-decision-2` is preferred because it accepts up to 262k tokens per request, compared to 64k for Jev, and also supports images, audio, video and PDFs.

Screens respond this quickly when they are built entirely from decision-model answers, with limited LLM processing in the loop. In our tests on 16 structured screens, such as forms, receipts and dashboards, `DecisionFormat` passed as many runs as A2UI Express (93.8%), with 12x fewer input tokens, which lowers cost along with latency. And because the decision model can only pick one of the developer’s registered templates or macros (a macro is a composite component defined on the server), the same kind of request always gets the same layout, so the screen stays predictable and users build muscle memory for it.

## How does it all fit together and what if the decision model isn’t sure?

Every response from a decision model includes the probability of the options, and the SDK uses an answer only when that probability clears a threshold. When it doesn’t, the turn takes the path the agent already had: the LLM writes the screen in A2UI Express, or the reply stays text. The following strategies could be leveraged independently and/or in conjunction to generate the screen with decision models.

- `DecisionCascadeRouter` is executed before the LLM is called. It decides whether the request needs a screen and which template fits, with a default threshold of 0.7 for a template match. A request that is not covered by an existing template, such as a new form that needs a date picker and delivery address; the request goes to A2UI Express with only the components it needs.
- `DecisionFormat` fills a registered template with optional components when needed and then binds it with data based on the content the LLM wrote. When the decision model is not confident of optional components or data binding, the LLM writes the layout and binds data leveraging A2UI Express as a fallback.
- `ProseSurfaceUpgrader` adds a card next to a plain-text reply. A reply with no record, a missing field or no obvious card; then the response stays as text.
- A decision predicate checks a form field on the server. The check passes when the check has a probability of at least 0.5. This drives the component update message

The animation below shows how the decisions could be composed using `DecisionCascadeRouter` and `DecisionFormat` and what happens when the decision model is not sure.

[Each step hands one more decision from the LLM to the decision model. The guide has an interactive version and a flow chart of what happens when the decision model is not sure.](https://a2ui.org/guides/decision-models/#decisions-you-can-delegate)

In summary, a decision models handle the screens a developer can describe in advance, and the LLM handles the rest. Each decision is a separate question with its own probability, so each one can be logged, tested and tuned on its own. The turns that fall back to A2UI Express show which screens to turn into templates or macros next.

## What can it be used for?

The cases below are examples, not a full list. Any screen that builders and designers can describe in advance becomes faster, more reliable and cheaper to produce. Decisions this fast also make new kinds of experiences possible.

### Screens that keep up with typing

A batch is fast enough to run on every pause in typing. In the Typeahead clip, “schedule a meeting” brings up a meeting card before the sentence ends, and “with Priya”, “Tuesday at 3” and “on video” fill their slots as they are typed. No LLM runs while a template fits, because the request itself holds the values. The sample does the same with partial voice transcripts.

### Form validation for fuzzy rules

Some form rules are fuzzy. A regular expression can check that a date is valid, but not whether an agenda is about the launch. A decision predicate checks a rule like that and returns yes or no with a probability, so the field passes or fails the way any other validation does. For a launch review meeting, the agenda field asks one boolean question through a function built with build_predicate_agent_functions. An agenda of “Q3 budget review” turns the field red and disables the button, and “Launch review: timeline, owners, go or no-go” passes. The client sends only the text, so the rule never reaches the browser.

The question stays on the server. The renderer sends only the text, and a rate limiter caps the calls per session.

### Cards for agents that answer in text

Many agents in production answer only in text, and their prompts are already tuned. ProseSurfaceUpgrader runs after the reply is written. One batch decides whether the reply holds a record worth a card and which card fits, and the fields are copied out of the reply. A reply with no record, or with a missing field, stays text, and the agent’s prompt does not change.

[The Card Dealer sample, recorded on gemini-decision-2.](https://github.com/a2ui-project/labs/tree/main/samples/card-dealer)

## How to try it

The [Decision Models Quickstart](https://a2ui.org/quickstart/decision-models/) starts with Card Dealer, a simple example that adds cards to a chat agent that answers only in text, and then moves on to Typeahead, the sample behind the clip at the top of this post.

[How to use decision models with A2UI](https://a2ui.org/guides/decision-models/) then shows how to add each strategy to an existing agent.

We want to learn from what builders and designers make with decision models: the use cases, the catalog designs, and the screens that still fall back to A2UI Express. [GitHub Discussions](https://github.com/a2ui-project/a2ui/discussions) is the place to share them. Teams that package the templates, macros and checks for their own industry or domain can follow [How to Extend the A2UI Agent SDK](https://a2ui.org/guides/extending-the-agent-sdk/) and list the package on [Agent SDK Extensions](https://a2ui.org/ecosystem/extensions/).
