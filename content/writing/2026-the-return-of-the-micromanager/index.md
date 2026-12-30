---
title: The Return of the Micromanager
date: 2026-12-29T12:59:17+01:00
tags: ["management", "ai"]
slug: the-return-of-the-micromanager
---

_Photo by Igor Omilaev on [Unsplash](https://unsplash.com/it/foto/una-stanza-piena-di-scrivanie-e-computer-_VOotpSw5nc)_

There were several times in software engineering when we all agreed, as a whole industry, that micromanagement was not ok. It still happened, but at least we knew that our managers feared that kind of feedback in particular, and we also knew that bringing it up in a skip-level 1:1 meeting had consequences. Unfortunately, that taboo is fading away under the cover of "AI-enablement" and "automated workflows". Let's see how.

## What is micromanagement
We developers use the term "micromanagement" with different meanings and many nuances, but it usually refers to the expectation of our direct managers to know exactly what we do and when, and ultimately have a say about it. 

This behavior often originates from good intentions. If we want to succeed as an organization (and we like our payslips, don't we?) we need to track performance so we can surface problems, adapt and optimize whenever possible. This requires measuring and controlling the work environment, which is not something inherently bad. For example, there are practices that should not be considered micromanagement, at least up to a reasonable degree:
- using numbers and metrics to measure results
- planning work with a high level of detail
- closely following engineers for coaching purposes

However, good intentions are often lost at the implementation level. Watch for the red flags:
- flipping through calendars, commits, or tickets without shared context to question who we meet and why
- creating internal deadlines that only exist to force compliance, not to protect a real commitment
- demanding granular proof of what we do, hiding the criteria used to judge it

Engineers reporting to micromanagers either leave or go quiet. Those who leave are replaced by people more likely to put up with it. Either way, engineering quality goes down.

## Context, not control
Over the years, the software engineering industry pushed back on micromanagement practices multiple times. As more and more teams adopted Agile methodologies and DevOps practices, with some high-trust organizations listing them in their playbooks (Netflix’s “Context, not control” being a good example), the ideal of management shifted a bit. 

Small, self-organized teams operating with a high degree of autonomy created a work environment where it was hard to implement total control. On top of that, a certain leadership culture started developing to better support individuals in those environments, promoting delegation, psychological safety and personal agency.

Plenty of organizations didn't follow the trend, still relying on rigid structures, return-to-office policies and a top-down approach. But at that point micromanagement looked old-school and it became hard to scale it quietly. Micromanagers were still there, but their ability to monitor and control was considerably reduced.

## Turns out it's not just for coding
At the end of 2025, generative AI was already part of the manager's toolkit. ChatGPT, Claude and Gemini were already good at writing "bureaucratese" and were extensively used to summarize and generate large portions of text, like internal memos, roadmaps, performance reviews. That didn't fundamentally change the way managers were "managing"; it was more about making mundane routines less painful. But then two things happened: companies started pushing aggressively for AI adoption, and tools like Claude Code became good at much more than generating code. 

All of a sudden, employees weren't just allowed to burn through their massive token allowance. They were strongly encouraged (if you know what I mean) to burn through it in order to multiply their throughput. Managers got their own "10x" expectation, challenged to carry 12 reports or more under the assumption AI would make it easy.

Many engineering leads put together AI workflows in good faith, but the difference between a diagnostic tool shared with the team and a unilateral surveillance system started to blur. Once you wire up automated summaries across calendar events, commits, messages, and tickets, monitoring doesn't require deliberate effort anymore.

Those signals are neutral in isolation, and healthy teams can agree on using them to improve certain aspects of their work. But using them at scale with little scrutiny and near-zero effort becomes problematic. For example, consider evaluating a low-performing engineer. Manually going through six months of their contributions is a process that takes time and requires strong focus; there are plenty of opportunities to think about the broader picture, responsibilities outside of the team, even our own biases. Making it a one-click task and looking only at the output feels like a huge shortcut around judgment.

## A gloomy future
Thanks to the reckless push to AI from clueless executives, the second half of 2026 has witnessed the slow normalization of controlling and monitoring practices that a year ago required formal decisions to roll out. Employee monitoring isn’t new, but these days a personal bot can join a meeting or Slack channel in one click. Procurement usually covers the tool, not how it's used. It takes one senior person to join one Zoom call with a transcriber plugin to make it normal. The next meeting, you see three people transcribing what we say. Eventually, we see the damn plugin showing up in 1:1s. No clear answer on who owns the transcript, how long it lives, how it's used.

One natural reaction to this, something I've personally observed, is self-censorship. When people see a meeting is being recorded and indexed by individuals' own bots (rather than through a governed company tool that can be at least held accountable), candor is lost. Ideas stay unsaid, disagreements move off-channel to WhatsApp, and engineers start performing "alignment".

From there, the failure modes multiply. Without hard guardrails (something like consent before recording, clear rules for ownership and retention, and an audit trail of human verification for AI-generated performance reviews), it's easy to imagine worst-case scenarios: an agent pulling an out-of-context quote from a transcript eight months later, word counts treated as a proxy metric for engagement, some workflow running sentiment analysis on Slack messages. Those systems don't even need to be in place for the [Panopticon](https://en.wikipedia.org/wiki/Panopticon) effect to kick in: uncertainty alone changes how we speak and what we say. We're drifting into decentralized workplace surveillance, and the irony is this wasn't even the plan. It just happened because enterprises stopped training their managers and gave them an AI mandate instead.

I strongly believe the organizations with the lowest turnover and the best outcomes are not those who adopted AI more, or faster. Those are the organizations that guard their culture jealously and repeatedly question the use of these new tools. But we can't rely on culture and good intentions alone. In the long run, we need to talk about what's acceptable, clearly state what's not, write it down and mean it. Let's make micromanagement embarrassing again.
