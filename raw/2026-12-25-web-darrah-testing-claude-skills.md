---
source: "https://akdarrah.com/posts/my-skills-were-getting-in-the-way"
title: "My skills were getting in the way"
author: "Adam Darrah"
date_published: "2026-12-23"
date_clipped: "2026-12-25"
category: "AI / LLM Research & Tooling"
source_type: "web"
additional_categories: ["Developer Tooling & AI Coding"]
discovered_via: "https://tldr.tech/tech/2026-12-24"
---

# My skills were getting in the way

This is the best-looking video I've ever made, and I made it by giving Claude less.

It's called "Permission to Ask Permission." It's a dance song about AI agents who can't list the files in a folder without filing the paperwork first.

I also wanted to test something with it. I've built up a lot of skills and rules for Claude over the last year, and most of them were written for older models. Are they still helping, or are they getting in the way?

I think they're getting in the way.

## What the skill told it to do

In October I wrote a [skill for making lyric videos](https://akdarrah.com/posts/how-i-make-ai-birthday-videos). It's about 3,400 words of instructions, and I needed them. Without them the words drifted off the music and every scene looked like a slide.

But look at one of the rules in there:

> Images: inline SVG only (no external files).

That was a technical rule. It kept the renders from breaking. It was also an art direction, and I didn't notice. If all you can use is shapes drawn in code, you get flat shapes with outlines. That line got copied into film after film, and I kept wondering why my videos all looked like cartoons.

This is from [October](https://akdarrah.com/posts/the-good-ship-kubernetes), with the skill:

![October, with the skill. A sea shanty about Kubernetes.](https://akdarrah.com/rails/active_storage/representations/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM4LCJwdXIiOiJibG9iX2lkIn19--7322b057249b50c4ec810a58ca7d5dcfb88af87e/eyJfcmFpbHMiOnsiZGF0YSI6eyJmb3JtYXQiOiJ3ZWJwIiwicmVzaXplX3RvX2xpbWl0IjpbMTYwMCxudWxsXSwic2F2ZXIiOnsicXVhbGl0eSI6ODV9fSwicHVyIjoidmFyaWF0aW9uIn19--b77541e9bbbacdbfc5748b8da06c1046a4052b41/kubernetes-october.jpg)

fig.2 October, with the skill. A sea shanty about Kubernetes.

And this is from last night, without it:

![December, without it.](https://akdarrah.com/rails/active_storage/representations/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTM5LCJwdXIiOiJibG9iX2lkIn19--9f92808a63e3b77c369d3e5533b72f8081c515f0/eyJfcmFpbHMiOnsiZGF0YSI6eyJmb3JtYXQiOiJ3ZWJwIiwicmVzaXplX3RvX2xpbWl0IjpbMTYwMCxudWxsXSwic2F2ZXIiOnsicXVhbGl0eSI6ODV9fSwicHVyIjoidmFyaWF0aW9uIn19--b77541e9bbbacdbfc5748b8da06c1046a4052b41/permission-december.jpg)

fig.3 December, without it.

I never told it to use Blender. My skill would have told it not to.

# subscribe

Get the next note like this by email.

about one a week · no spam · one-click out · or [rss](https://akdarrah.com/feed.xml)

## What I said instead

Here's most of what I typed about how the video should look:

> I want to make a music video for this song that really blows me away [...] Make the target demographic be a 30-year-old man. So I don't want this to look childish. [...] I want any lyrics that appear to be incorporated into the video and not just plain captions.

I also asked for the words to be tightly synced to the singing. Claude came back with an 18-second sample. I said "build the full video in this look" and went to bed. It rendered all night, 6,048 frames, and the video was done in the morning.

## It's not a clean test

The model changed and the rules changed at the same time, so I can't say how much of this is Opus 5.6 and how much is me getting out of the way.

There's also a video that doesn't fit my theory. The day before, I made [another one](https://akdarrah.com/posts/i-gave-opus-5-6-a-music-video-and-went-to-bed) with the same model, and I told it not to use the skill for anything creative there either. I called that one childish.

The biggest difference I can see is what I asked for. This time I said who it was for and what I didn't want it to look like. I never said how to do it.

So maybe it isn't less input. It's less *how*. The goal still has to come from me.

## I think this is true for code too

This is the part I keep thinking about. Everyone I know who uses these tools has a pile of guidance by now: a CLAUDE.md, skills, hooks, checklists. Mine tells Claude when to plan, when to use subagents and how to check its own work.

Every one of those rules was a fix for something a model got wrong once. The model got replaced. The rule didn't.

And nothing tells you when a rule stops helping. It doesn't throw an error. You just get the same kind of result you've always gotten, and you assume that's the limit of the model. I thought cartoons were the limit.

I don't think the answer is to delete everything. Some of it is still worth keeping:

- **Things it can't know.** Who the video is for, how we deploy, what we decided last month and why.
- **Things it shouldn't do without asking.** A better model still shouldn't delete my files.

What I'm suspicious of is everything else, the rules that tell it how to do the work. Those were written for a model that needed the help.

So at what point do the rules get in the way? I don't know exactly. But I think a new model coming out is a good time to check. Turn a skill off, ask for the same thing, and compare. If you can't tell the difference, you don't need the rule. If it comes out better without it, you were the problem.

I was the problem for about two months of cartoons.
