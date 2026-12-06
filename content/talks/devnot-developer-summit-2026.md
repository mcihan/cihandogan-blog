---
title: "Devnot Developer Summit: Spec-Driven Development, Lessons from £Billions in Payments"
date: 2026-10-17
description: "Delivered in Turkish to the largest room of the three, at the 10th Devnot Developer Summit. This version leaned into the hard part: where AI broke down on a large payment codebase, and what we changed to get the pipeline back."
image: "/images/talks/devnot-istanbul-2026.jpg"
images:
  - "/images/talks/devnot-istanbul-2026.jpg"
  - "/images/talks/devnot-istanbul-2026-2.jpg"
  - "/images/talks/devnot-istanbul-2026-3.jpg"
event: "Devnot Developer Summit 2026"
company: "Bally's Intralot"
location: "Elite World Asia Hotel, Istanbul"
tags:
  - spec-driven-development
  - ai-tools
  - payment-systems
  - developer-productivity
---

## Event Details

| | |
|---|---|
| **Event** | Devnot Developer Summit 2026, 10th edition |
| **Date** | Saturday, 17 October 2026 |
| **Session** | 12:15, Salon 3 |
| **Venue** | Elite World Asia Hotel, Istanbul |
| **Language** | Turkish |
| **Speaker** | Cihan Doğan, Senior Software Engineer, Bally's Intralot |

[Event page](https://summit.devnot.com)

![Devnot Developer Summit speaker card](/images/talks/devnot-istanbul-2026-card.jpg)

Devnot is one of the longest-running developer conferences in Turkey and this was its tenth year. It was also the biggest room I have given this talk in, and the only one where I gave it in Turkish.

A conference audience will sit politely through a success story, so I rebalanced this version. Roughly half the session went to the problems: the places where spec-driven development made things slower before it made them faster, and the fixes that were not obvious at the time.

## What I Covered

**Where the AI struggled.** On a payment codebase of real size, four things went wrong repeatedly: the context window ran out, there was no long-term memory between sessions, the architecture was too interconnected to summarise, and debugging was where it fell apart fastest. Hallucinations, missing context and incomplete flows were symptoms, not causes.

**The workspace was the problem, not the model.** Our development workspace carried about twenty times more files than the production codebase. The AI does not need `/target`, `/node_modules` or `/tests` to understand a payment flow. Taking them out helped, but it was not enough on its own.

**Repomix.** One command, one file. It packs the repository into a single structured document: fewer tokens, faster responses, fewer hallucinations, and a size you can predict before you spend anything. This was the single change with the largest effect on output quality.

**Then review became the bottleneck.** The code got fast. Review did not. The AI would produce a change in minutes and the pull request would sit in a queue. We did not remove review, we made it smaller:

1. **AI checks before the PR**, covering PCI scope, code quality and conformance to the spec
2. **Big bang replaced by small PRs**, one change at a time, because the spec is agreed before any code is written
3. **Developers merge their own PRs** when the change is not in a critical component or the payment flow

**Tests were next.** The AI wrote tests quickly but with no shared standard, and the pipeline went from 8 minutes to 27. Three times slower. Getting that back took a deliberate pass over what the generated tests were actually asserting.

## The Point

Every bottleneck we removed moved somewhere else. That is the part worth carrying away: AI made coding faster, not the whole process. Each time we sped up one stage, the constraint reappeared one step downstream, and the work was in noticing it early rather than in the tooling.
