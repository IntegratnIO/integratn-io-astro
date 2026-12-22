---
title: "Where Coding Agents Run, and Who Checks Their Work"
pubDate: 2026-12-22T19:00:00.000Z
tags: [ai, ai-agent, agentic-development, specmarshal, engineering-leadership]
categories: [workflow]
heroImage: /og/blog/2026-12-22-where-coding-agents-run-and-who-checks-the-work.png
card: /og/blog/2026-12-22-where-coding-agents-run-and-who-checks-the-work.png
description: "I went through the coding agents teams are buying to see where each one runs, whose model it ties you to, how much it does without you, and who checks the work before it merges."
---

If you're picking a coding agent for your team, you've probably sat through a pile of demos by now. Every vendor has one, and in every demo the agent finishes the ticket. What the demo never shows you is where your code went while it worked, which model you just signed up for, and who checked the result before it landed on main.

I went through the field this month, partly to see where [Specmarshal](/go/specmarshal) actually sits and partly because the market moved a lot this year and I wanted it written down somewhere. Everything below comes from each vendor's own pages, so it's how they describe themselves, not a bake-off. I won't cover every tool out there, only the ones that kept showing up.

## Four questions that sort the whole market

Once you strip the demos away, nearly every difference comes down to four questions:

1. **Where does it run?** In the vendor's cloud, with your repo copied into their sandbox, or on infrastructure you own.
2. **Whose model does it use?** The vendor's inference, or any model you point it at with your own key.
3. **How much runs without you?** A developer at the keyboard, one issue turned into one pull request, or a whole feature planned, built, tested and reviewed while nobody watches.
4. **Who checks the work?** This is the one the demos skip, and it's the one that decides whether you can leave it running overnight.

The first and third questions put everyone on a map.

<figure class="shot">
  <img class="shot-dark" src="/blog/2026-12-22-where-coding-agents-run-and-who-checks-the-work/market-map-dark.webp" alt="A two by two map. Across: runs in the vendor's cloud to runs on your infrastructure. Up: a developer at the keyboard to a whole feature unattended. Devin, Copilot coding agent, Claude Code cloud and Codex sit in hosted task agents. Grok Build and Kiro sit in hosted assistants. OpenHands and Coder Agents sit in self-hosted agents, with Specmarshal above them. Tabnine, now owned by Tricentis, sits in self-hosted assistants, and Factory sits on the line between hosted and self-hosted." width="1400" height="866" loading="lazy">
  <img class="shot-light" src="/blog/2026-12-22-where-coding-agents-run-and-who-checks-the-work/market-map-light.webp" alt="" width="1400" height="866" loading="lazy">
  <figcaption>Placed from each product's own description, not measured.</figcaption>
</figure>

## Hosted task agents

[Devin](https://devin.ai), the [Copilot coding agent](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises), [Claude Code's cloud sessions](https://claude.com/product/claude-code/enterprise) and [Codex](https://openai.com/index/codex-flexible-pricing-for-teams/) all work the same way at heart: you hand one an issue and a pull request comes back. They run in the vendor's cloud, and the model comes with the tool.

If your code already lives on GitHub and nobody minds it running through somebody else's sandbox, these are the easiest place to start, since there's nothing to install. Copilot's agent is already sitting in the repo you're looking at.

The catch is the fourth question. The pull request is where the checking starts, and the checking is yours. The agent says it's done, CI runs whatever CI runs, and a person reads the diff. That's fine for one issue at a time, and it doesn't scale to fifty.

## Assistants at the keyboard

Grok Build and [Kiro](https://kiro.dev/blog/understanding-kiro-pricing-specs-vibes-usage-tracking/) live where a developer is already typing. Kiro is the interesting one for me, because it works from a spec: it writes the requirements, a design and a task list, then builds the tasks. That's the right idea, though it still runs while somebody sits there and watches it.

Grok Build is the tool you used to know as Cursor. [SpaceX bought Cursor in August and folded it into Grok Build on December 1](https://thenewstack.io/spacex-cursor-grok-build/), and whether OpenAI's models stay available afterwards is still unclear. I don't bring it up to pick on Cursor. It's what happens when a model maker owns your editor: you're buying their roadmap along with the tool.

## Self-hosted agents and assistants

If your security team said no to everything above, this is where you end up.

- [OpenHands](https://openhands.dev/pricing) is open source under MIT, with a commercial self-hosted edition that adds RBAC, SSO and budgets. You bring your own model key.
- [Coder Agents](https://coder.com/blog/introducing-coder-agents), in beta since May, runs agents in isolated workspaces on infrastructure you control, against Anthropic, OpenAI, Google, Bedrock or your own OpenAI-compatible server.
- Tabnine used to sit here, running on-prem or fully air-gapped, but [Tricentis bought it in July](https://www.tricentis.com/news/tricentis-acquires-tabnine) to feed its testing agents, and tabnine.com now sends you to Tricentis. Whether it stays a coding tool you can buy on its own is unclear, which is the same lesson as Cursor: check who owns your tool before you build on it.
- [Factory](https://docs.factory.com/enterprise.md) sits on the line. Most of its plans run in Factory's cloud, but the enterprise plan can run on your own machines, CI runners or Kubernetes.

These give you somewhere safe to run an agent, which is a real thing to have, and it's the first thing a regulated company asks about. They leave the fourth question mostly where they found it, though. You get one task, one session, and a person reading the diff afterwards.

## Where Specmarshal fits

Specmarshal is up in the top right corner, and it's the only thing I found there. It runs as a service on your Kubernetes cluster, and the unit of work is a **spec**: one feature written down with the scenarios that say what working looks like, not a single issue.

An agent plans the spec into small tickets with the order they have to be built in, and a person marks it ready. Each ticket then gets a fresh agent in its own pod, which writes the code and is thrown away. Your project's own gate runs after the agent is gone, on a clean checkout, and a separate reviewer reads the diff against the ticket's criteria. A red gate gets a repair, and a ticket that keeps falling short parks and waits for a person. When the tickets are done, the whole spec is reviewed against its scenarios, the docs get a pass, and you get one pull request to merge or not.

You pick the model, whether that's Anthropic, OpenAI or your own server behind an OpenAI-compatible endpoint, and your keys, code and run records stay on your cluster.

That's my answer to the fourth question: the agent writes the code, and everything that decides whether the code is done belongs to something other than the agent. I wrote a whole post on [why that matters](/blog/2026-10-12-a-software-factory-you-dont-have-to-trust) if you want the long version.

Last week, on our own repositories, it delivered 99 specs, 335 tickets and 101 pull requests. That's our code, measured by us, so read it as what's possible and not as what you'll get.

## What I'd ask any vendor

Whoever you end up talking to, these are the questions that matter more than the demo:

1. Where does my code go while the agent works, and what leaves my network?
2. Which models can I use, and what happens to me if the vendor's deal with a model maker ends?
3. When the agent says it's done, who checked, and was it the agent?
4. Does the test run happen after the agent is gone, or can the agent touch it?
5. What stops it, and what happens to the work in progress when it does?
6. Can I see what it did without reading every log line?

## Sources

What each vendor says about itself, read on December 22, 2026:

- [Cognition: Devin plans and enterprise budgets](https://www.usagepricing.com/blueprint/activity/cognition-2026-10-30-enterprise-acu-budgets)
- [GitHub: Copilot billing for organizations and enterprises](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises)
- [Anthropic: Claude Code for Enterprise](https://claude.com/product/claude-code/enterprise)
- [OpenAI: Codex for teams](https://openai.com/index/codex-flexible-pricing-for-teams/)
- [Kiro: specs, vibes and usage](https://kiro.dev/blog/understanding-kiro-pricing-specs-vibes-usage-tracking/)
- [The New Stack: SpaceX folds Cursor into Grok Build](https://thenewstack.io/spacex-cursor-grok-build/)
- [OpenHands: plans](https://openhands.dev/pricing) and [Enterprise vs open source](https://docs.openhands.dev/enterprise/enterprise-vs-oss)
- [Coder: Introducing Coder Agents](https://coder.com/blog/introducing-coder-agents)
- [Tricentis: Tricentis acquires Tabnine](https://www.tricentis.com/news/tricentis-acquires-tabnine)
- [Factory: Enterprise](https://docs.factory.com/enterprise.md)

## TLDR

- Hosted task agents (Devin, Copilot, Claude Code, Codex) take one issue to one pull request in the vendor's cloud, and the checking is yours.
- Assistants (Grok Build, Kiro) help a developer who's watching. Kiro plans from a spec, which is the right idea.
- Self-hosted agents (OpenHands, Coder, Factory's enterprise plan) give you a safe place to run one, and the checking is still yours.
- Specmarshal takes a whole spec through planning, building, your own tests, a separate review and the docs, on your cluster, with your model.
- Ask every vendor who checks the work, and whether it's the agent.

Well, thats about it for now. Next time somebody demos an agent to you, ask who checked the work.
