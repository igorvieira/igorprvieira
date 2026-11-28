---
title: "Why I built looktme: reliable LinkedIn and X scheduling, not another tool with 30 slop features"
pubDate: "Nov 20 2026"
description: "Building is not enough. Distribution matters. Why I'm building looktme as a small, reliable tool for X and LinkedIn instead of another platform with 30 features."
heroImage: "/articles/why-i-built-looktme.jpg"
category: "saas, distribution, ai"
summary: "Developers can build great products and still have nobody use them, because nobody knows they exist. This post explains why I started looktme, a scheduler for X and LinkedIn focused on reliability over features, the stack behind it, how its API and MCP server let AI agents draft and schedule content, and why I think distribution compounds across every product you build."
---

I’m a developer. I love building things, solving problems and shipping products, but there’s something I’ve learned while building my own products

## Building is not enough. Distribution matters.

You can spend months building something incredible, with clean code, good architecture and a beautiful interface, and still end up with nobody using it

Not because your product is bad, but because nobody knows it exists

That’s one of the hardest lessons I’ve learned as a developer, and one of the reasons I started building looktme

## The problem isn’t creating content

I see developers building incredible things every single day, shipping features, fixing bugs, launching products and sharing their progress

But most of them struggle with the same thing: distribution

You finish building something and now you need to write about it on X, create another version for LinkedIn, schedule everything, track what happened and repeat the process tomorrow

It sounds simple, but when you’re a solo founder, every hour you spend doing this is an hour you’re not spending building your product, talking with customers or improving something that actually matters

And here’s something I strongly believe

Your personal brand is one of the most valuable assets you can build

Your current product might fail, your next one might fail too, but the audience you build, the relationships you create and the trust you earn can stay with you

That’s distribution, and that’s exactly what I want to help people build

## I’m not interested in building 30 features

Everyone is building everything right now

Another AI tool, another content generator, another platform promising to automate your entire life

30 features, 20 integrations and an incredible landing page, but how many of those features actually work consistently?

That’s what bothers me

I don’t want to build something that looks incredible in a demo but fails when someone actually needs it

I want to build solid infrastructure, something people can trust

Because at the end of the day, I’m not selling features, I’m selling trust

That’s the philosophy behind looktme

Start with a few things, make them work extremely well and improve them based on what customers actually need, not what looks good on a roadmap

## What looktme actually does

The idea is simple

You create one idea, adapt it for different networks, schedule your content and track everything from one place

Right now, the focus is X and LinkedIn

You can create a post, write a different version for each platform, schedule publication and see what happened afterward

But making something simple for users doesn’t mean the infrastructure behind it is simple

A scheduler that publishes the same post twice isn’t reliable, and a scheduler that silently fails isn’t reliable either

That’s why I’ve spent so much time working on the boring parts: transactional outbox, background workers, retries, checkpoints and handling ambiguous publishing states

If a network times out and we can’t confirm whether something was published, we don’t blindly retry and risk duplicating your content

We make that uncertainty visible

You should be able to close your laptop and trust that your content will be handled correctly

That’s the product experience I’m trying to build

## The infrastructure behind it

For the developers reading this, here’s the stack:

- Next.js 15 and React 19 on Vercel
- Fastify and TypeScript for the API
- Drizzle ORM and PostgreSQL
- BullMQ and Redis for background jobs
- Railway for the API, workers and databases
- Official X and LinkedIn APIs

Nothing revolutionary, and that’s intentional

I don’t need exotic technology to solve this problem, I need infrastructure that works consistently, handles failures and doesn’t require someone watching it all day

As developers, sometimes we get obsessed with technology, but customers don’t buy your architecture

They buy the outcome

And the architecture is my responsibility, not theirs

## Your AI agent should work with your content, not replace you

This is one of my favorite parts of looktme

We have a public API and an MCP server, which means you can connect tools like Claude Code, Codex or other compatible AI agents and interact with your content directly

Your agent can access connected accounts, create drafts for different networks and schedule content

Imagine finishing a feature and asking your agent to prepare the announcement

Instead of opening multiple platforms and starting from zero, you get a draft ready to review

But here’s something important

I don’t believe AI should replace your voice

Your ideas, experiences and opinions are the reason people follow you

AI should help you express those ideas and remove repetitive work, not turn your personal brand into another collection of generic AI posts

That’s also why we’re working on making looktme understand how you write, using your previous content to help create drafts that sound more like you

The goal isn’t to make everyone sound perfect, it’s to help people sound like themselves

And when it comes to publishing through agents, control matters

LinkedIn drafts require approval, and publishing to X through agents requires explicit account-level authorization and confirmation

Your agent can help, but you remain in control

## Why I believe distribution changes everything

Here’s something I’ve been thinking about a lot

Imagine you build a product today and it fails

You spend six months building another one, and that fails too

But during those twelve months, you’ve also been sharing what you’re learning, talking with people and building relationships

Now you have an audience

When you launch your third product, you’re not starting from zero anymore because you already have people who know you, trust your work and want to see what you’re building

That’s a completely different starting point

And that’s why I believe personal branding and distribution are so important, especially for independent developers

People don’t just buy products, they buy from people and companies they trust

Build your brand, build your audience and own your distribution

Your products will change, but your distribution can keep growing

## What’s next for looktme

I have no interest in turning looktme into a platform with hundreds of features just because we can build them

My focus is improving reliability, removing friction and making the experience better for the people actually using it

We’re working on content personalization, helping people adapt drafts to their own writing style

Analytics is another important direction because publishing content is only part of the process, you also need to understand what resonates with your audience

But I want to be careful about how we build these things

I’d rather ship fewer features that work consistently than promise everything and deliver something unreliable

That’s a decision I’m willing to stand behind

## I’m building this for the long term

looktme is not just another project on my list, it’s part of something bigger I want to build

I want to create products, grow an audience, build distribution and use that distribution to launch even more products

And I want to help other builders do the same

I’m still learning, talking with people, shipping improvements and making mistakes along the way, that’s part of building a real business

But there’s one thing I don’t want to compromise

Reliability

Because features bring attention, but trust is what makes people stay

If you’re building products, creating content or trying to grow your personal brand, I’d love for you to try looktme

Until Dec 11, code BUILD5 gets you looktme Creator for $5/month for your first 6 months, then $12/month. If you’d rather go annual, ANNUAL10 takes 10% off your first year ($103.50, then $115/year)

[https://www.looktme.com/?utm_source=blog&utm_medium=article&utm_campaign=builders-offer&utm_content=why-i-built-looktme](https://www.looktme.com/?utm_source=blog&utm_medium=article&utm_campaign=builders-offer&utm_content=why-i-built-looktme)

And if you try it, tell me what works and what doesn’t

I’m building this for people who actually want to use it, not for another impressive demo

---

*Originally published on [X](https://x.com/igorprvieira/status/2123927823832219925).*
