---
title: "apidays London: AI - Spec-Driven Development, Lessons from £Billions in Payments"
date: 2026-09-30
description: "First public outing of this talk, at OpenAPI Spec Day during apidays London. A year of running spec-driven development inside a payment team: two production projects, the tooling we settled on, and what the DORA numbers did."
image: "/images/talks/apidays-london-2026.jpg"
images:
  - "/images/talks/apidays-london-2026.jpg"
  - "/images/talks/apidays-london-2026-2.jpg"
  - "/images/talks/apidays-london-2026-3.jpg"
event: "apidays London / OpenAPI Spec Day"
company: "Bally's Intralot"
location: "Convene Sancroft, St. Paul's, London"
tags:
  - spec-driven-development
  - ai-tools
  - payment-systems
  - api-design
---

## Event Details

| | |
|---|---|
| **Event** | apidays London 2026, part of FOST (Future of Software Technologies) |
| **Dates** | 30 September to 1 October 2026 |
| **Track** | OpenAPI Spec Day |
| **Venue** | Convene Sancroft, St. Paul's, London |
| **Speaker** | Cihan Dogan, Senior Software Engineer, Bally's Intralot |

[Event page](https://lnkd.in/g2F8Kbaj)

![apidays London speaker card](/images/talks/apidays-london-2026-card.jpg)

This was the first time I presented this material publicly. The session sat on OpenAPI Spec Day, which suited it: the audience already thinks in contracts, so the idea that a written specification comes before any code needed no defending. The harder question from that room was not whether to write the spec, but who owns it once an AI model is the one turning it into code.

I work in the payment team at Bally's Intralot, across 39+ countries and jurisdictions. Payments is an unforgiving place to experiment, which is the reason this talk exists: everything in it ran in production with real money behind it.

## What I Covered

**The method.** Spec first, code later. A `spec.md` that carries the requirements, the edge cases, and the acceptance criteria, agreed before anyone writes a line. The comparison I used was building a house: nobody pours concrete until everyone can point at the same drawing.

**Seven projects in about a year.** I took two of them in depth.

**Project 1, a secondary provider for Apple Pay and Google Pay.** Built with GitHub Spec Kit. 80% of the implementation landed on the first run from the spec. The remaining 20% took one more round. It went to production and worked as expected, with no live incident.

**Project 2, Bizum for the Spanish market.** The requirement arrived in early May 2026 with a hard deadline: the World Cup started on 11 June. Built with Superpowers, a skills framework that asks questions first, breaks the work into a plan, then executes it with subagents and TDD. Live in five weeks.

**The tools we actually used.** BMAD, GSD, GitHub Spec Kit, Superpowers and Repomix. I covered where each one fits rather than recommending one.

## The Numbers

Compared with the same period a year earlier, every DORA metric moved in the right direction:

| Metric | Change |
|---|---|
| Deployment frequency | 34.5% more deployments |
| Lead time for changes | 17.6% faster |
| Change failure rate | 2.27% down to 0.67% |

More deployments, and fewer of them failed. That combination is the part I find most worth defending, because speed on its own is easy to buy and usually paid for later.
