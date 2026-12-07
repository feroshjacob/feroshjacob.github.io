---
title: "A Software Company in a Computer: What a One-Person Company Can Now Own"
date: 2026-12-07
permalink: /posts/2026/12/07/software-company-in-a-computer
categories:
  - software-scarcity
series: software-scarcity
series_order: 7
tags:
  - one-person-software-company
  - micro-software-company
  - self-hosting
  - ai-agents
  - software-scarcity
image: /images/software-company-in-a-computer.png
excerpt: "What a one-person software company needs (code, builds, deploys, client mail, decisions, jobs, monitoring) and which to rent in the cloud or own on one computer run by AI agents."
---

![A one-person software company drawn as a cut-away computer with rooms for code, builds, deploys, client mail, decisions and scheduled jobs, small agents working in each room](/images/software-company-in-a-computer.png)

*Part 7 of [The End of Software Scarcity](/series/software-scarcity/). Previously: [The Developer's Job in Five Years: Conductor, Not Coder](/posts/2026/09/26/developer-as-conductor-five-year-outlook)*

This series has argued one thing from the start: software is no longer scarce. In [Part 1](/posts/2026/05/29/the-end-of-software-scarcity) the claim was that software can now adapt to the business, instead of the business adapting to the software. [Rosa's story](/posts/2026/06/01/the-end-of-software-scarcity-part-2-rosas-story) tested it on a cleaning business.

This part turns the lens on my own company. If software can be built around a customer's work, it can be built around mine too. A one-person software company can now own software that did not exist before: its own way of running the business, in software, shaped to how it actually works.

## The Short Version

A micro software company needs the same basics as any software company, such as a code repository, builds, deploys, client communication, a record of decisions, scheduled jobs and monitoring.

Each can be rented in the cloud and paid for by use. Some are worth owning on one small computer that you control, with AI agents doing the routine work.

Which ones depends on how you want the company to grow.

## What does a one-person software company need?

In the beginning, free was enough, whether it was Vercel, Supabase or 2,000 GitHub Actions minutes a month. Slowly, as projects started going to production and new clients started believing in me, the free numbers were not as high as I thought. Then I started thinking about options that are not free.

The options from the pre-agentic age were sometimes not affordable for my clients, or not very up to date or "agentic". We even used some cost-optimization approaches, like asking clients to create accounts to get their own quota. But a software company cannot compromise on infrastructure and compute.

We continue to make the build, rent or buy decision like any of our bigger counterparts. The list, with two ways to get each:

| Essential | Rent it (pay per use) | Own it (one computer) |
|---|---|---|
| Code repository | a hosted Git service | a Git server you run |
| Builds, tests and build files | hosted CI and a package registry | a build runner and file store on your machine |
| Deploys | the host deploys on every merge | scripts that deploy from your machine |
| Client communications | a mail service and a CRM | a mail record you own; you still press Send |
| Records of decisions | a project-tool subscription | plain files in a repository |
| Scheduled jobs | cloud functions on a timer | a scheduler next to the data |
| Monitoring | an uptime service | a heartbeat check that writes to your inbox |

Agents change the right-hand column.

Not long ago, "own it" meant "maintain it yourself," and for one person that ended the conversation. Now an agent can read the log, rerun the job, draft the client reply and write down what was decided.

The person's job is the one from [Part 6](/posts/2026/09/26/developer-as-conductor-five-year-outlook): define the work and check what comes back.

## When is owning it economical, and when does renting win?

Renting wins when use is small, spiky or public.

Owning wins when something runs all day, or when the data must stay yours. Think of a job that checks for new client mail every few minutes, a board that holds every client conversation, or the record of why each decision was made. These are always on, private and specific to how you work; bending them to fit someone else's product is the old scarcity bargain again.

Owning costs time more than money. Somebody has to patch the machine, back it up and notice when it is down.

Done properly, owning looks like this (the checklist comes from Ashik's self-hosting service): code hosting and CI runners on your own server, DNS and certificates renewed automatically, internal tools reachable only over a private network, encrypted off-site backups proven by a real restore, all of it set up as code on accounts in your name. His test for whoever runs it for you is the right one: "If you stop paying us, nothing breaks."

The trade-off: services like Cloudflare absorb traffic floods and attacks for free. On your own server you give that up, so a busy public site may keep that kind of protective layer (a CDN) in front of it.

## How is Northvalley doing it?

Northvalley Intelligence is my one-person company, and today that software lives on my laptop.

Every piece of work is a stream of plain files: what the client asked, what we decided, what an agent did, and the commit that followed. A small local web app, the board, shows it all. A coordinator agent plans and checks; worker agents write the code.

GitHub holds the repositories, and client sites go live only from a GitHub workflow after the checks pass. Sites and small services run on Cloudflare.

The board outgrew the laptop. When the lid closes, mail and message polling stops, scheduled jobs stop, and so do the checks that turn silence into an inbox line. Only one person can use it, and when the laptop is closed, the company stops.

So the board and its jobs are moving to a private server that stays on. We own that server and all the infrastructure in it. Not everything moves: some work stays on the laptop on purpose.

That is software that did not exist before. I could not find anyone selling "a board for one consultant, a team of agents and their clients." Building it is now cheap enough to be worth it.

A warm thank-you to [Ashik Mathew](https://www.linkedin.com/in/ashik-mathew-kizhakkepallathu-7a19a0a/). Ashik is not just an engineer; he is a computer scientist. I have known him since about 2000 (yes, 26 years), and he has been building and maintaining infrastructure for as long as I have known him. We are lucky to have him behind ours. If you want the same for your company, his [self-hosting service](https://rebase.nu/self-hosting) sets it up on accounts in your name.

## What's next?

Part 1 asked whether software could adapt to the business. This is the same claim, pointed at my own company: the infrastructure can adapt too.

The move is under way. More in [the series](/series/software-scarcity/).
