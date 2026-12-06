---
title: "apidays Paris: AI - Spec-Driven Development, Lessons from £Billions in Payments"
date: 2026-12-01
description: "The most recent version of the talk, after London and Istanbul. Two sections grew: why staging could not prove what we needed, and the cognitive cost of reviewing code you did not write."
image: "/images/talks/apidays-paris-2026.jpg"
images:
  - "/images/talks/apidays-paris-2026.jpg"
  - "/images/talks/apidays-paris-2026-2.jpg"
  - "/images/talks/apidays-paris-2026-3.jpg"
event: "apidays Paris"
company: "Bally's Intralot"
location: "CNIT Forest, Paris"
tags:
  - spec-driven-development
  - ai-tools
  - payment-systems
  - testing-in-production
---

## Event Details

| | |
|---|---|
| **Event** | apidays Paris 2026, part of FOST (Future of Software Technologies) |
| **Dates** | 1 to 3 December 2026 |
| **Venue** | CNIT Forest, Paris |
| **Speaker** | Cihan Dogan, Senior Software Engineer, Bally's Intralot |

[Event page](https://lnkd.in/e8TPBFRn)

![apidays Paris speaker card](/images/talks/apidays-paris-2026-card.jpg)

This was the third and most refined version, given two months after Istanbul. Questions from the first two audiences kept landing on the same two places, so those are the sections that grew.

## What I Covered

### How much can staging actually prove?

The honest answer, in payments, is about one fifth of it.

| | Staging | Production |
|---|---|---|
| The code | yes | yes |
| The real provider | no | yes |
| The merchant account | no | yes |
| The bank configuration | no | yes |
| Real money | no | yes |

Green on staging does not mean ready. We learned this with Bizum: the code was complete in two weeks, but it took five to go live. The gap was not our software. It was provider configuration and bank setup, both outside our control, and no amount of staging would have surfaced it earlier.

So we test in production, deliberately and in stages:

1. Happy path ready, edge cases covered on staging
2. Ship to production with the flag **off**, nobody sees it
3. Flag **on** for one or two test users
4. One brand, real traffic
5. Everyone, full rollout

This is not something we invented. Martin Fowler describes the same pattern as a [Champagne Brunch](https://martinfowler.com/articles/feature-toggles.html). What is ours is the discipline of treating production as the first environment where the answer is trustworthy, rather than the last one where you find out.

### The cost nobody puts on a slide

The pros are easy to list: development speed, edge cases caught early, documentation that survives the chat window, past work that is readable months later, and genuine parallel work.

The cons took longer to admit:

- Spec files are overwhelming to read, and they grow faster than anyone's appetite for them
- Spec clarity sometimes arrives only after the code exists, which is the opposite of the promise
- **Cognitive impact.** The generation effect means you remember what you produced yourself far better than what you approved. The ownership effect follows it: reviewing is not implementing, and a codebase everyone has reviewed but nobody has written is a quieter kind of risk
- It became harder to follow each other's work

## Key Takeaways

- Best for medium and large features. Skip it for trivial, one file tweaks
- Repomix improves efficiency. Structured context beats raw browsing
- Start with a solid spec. It is only as good as what you feed in
- The bottleneck moves to review and testing. Expect it and plan for it
- AI accelerates delivery, but ownership stays with the developers
