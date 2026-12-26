---
title: "Part 7: We Drew the Whole App Before Building It. What Penpot Taught Us"
date: 2026-12-26
permalink: /posts/2026/12/26/modern-software-for-small-businesses-and-nonprofits-part-7-what-penpot-taught-us
categories:
  - modern-software-small-businesses-nonprofits
series: modern-software-small-businesses-nonprofits
series_order: 7
tags: [penpot, wireframes, one-person software company, open source, self-hosting, ai-assisted development]
excerpt: "We used Penpot, a free and open-source design tool, to draw every screen of a business app before building it. What worked, what did not, and whether I would recommend it to a one-person software company."
image: /images/modern-software-part7-penpot.png
---

<p class="align-center">
  <img src="/images/modern-software-part7-penpot.png" alt="Cartoon: a small robot holding a pen beside a wall of numbered app-screen drawings joined by arrows, a person pointing at screen 14, and an empty building site with a sign that says Not built yet" style="max-width: 100%; height: auto;" />
</p>

This is Part 7 of the [Modern Software for Small Businesses and Nonprofits](https://feroshjacob.github.io/series/modern-software-small-businesses-nonprofits/) series.

AI made building an app fast. It did not make agreeing on the app fast. So before one recent project, we drew every screen first, in a tool called [Penpot](https://penpot.app/). The client and the project stay private. The lessons don't have to.

## The short version

Yes, I would recommend Penpot to a one-person software company. It is open source, you can run it on your own server, and a client can click through the whole app before you build it.

But the tool was not the biggest win. Reading the drawings against the requirements was.

## What is Penpot?

Penpot is a design tool that runs in the browser, similar to Figma. It is open source, and you can use it in two ways:

- **Hosted by Penpot.** There is a free plan, and the next one costs [$7 per editor per month](https://penpot.app/pricing).
- **On your own server.** Penpot publishes [a ready-made setup](https://help.penpot.app/technical-guide/getting-started/) for it.

We run our own. That fits what I wrote in [A Software Company in a Computer](/posts/2026/12/07/software-company-in-a-computer): own the things that are always on and private.

## What did we do with it?

AI agents drew every screen of the first version, dozens of them, through Penpot's [MCP server](https://help.penpot.app/mcp/), the connection that lets AI agents work inside Penpot. Ashik of EnkelPendel, Northvalley's fractional CTO, directed and reviewed the work. The first full set took about a day, and corrections took another. Then the buttons were linked, so it behaved like an app. A "start here" page listed nine short tours, one per job to be done.

The client can sign in with a code sent to their e-mail; we put our own sign-in page in front of Penpot. No design account and nothing to install.

Later we changed the whole look and added a dark version of every screen. That took about a day more, and it doubled the screen count. After the redraw, every click in the light version was tested again, and the dark version was spot-checked.

## What worked?

**It turned reading into clicking.** Nobody enjoys a long requirements document. Clicking through an app is easier to say yes to.

**Numbered screens let us ask for feedback by number.** "Screen 14, the second button" is a better comment than "that page with the list."

**It caught extra work before it cost anything.** We read the text of every screen next to the agreed scope. A drawing makes it easy to add something nobody asked for, and it looks good, which is the problem. In a drawing, taking it out is a small edit. In code, it is an awkward conversation.

**It caught what was missing too.** While clicking through, I noticed something every user would want that no document had asked for. It became a proposal, not a silent addition.

**It gave the real app a starting point.** The colors, effects and font went into the app's design tokens, the shared list of styles the code uses. Some colors were adjusted for contrast. The screens were a visual reference; we did not use the style code Penpot generates.

## What did not work so well?

**A drawing can look finished.** A clickable screen feels like a working app. You have to say, more than once, that nothing behind it works yet.

**Copies go stale.** We also kept a PDF of the screens. After the redesign, the PDF still showed the old look. Export it last, every time.

**A big change is messy in the middle.** While all the screens were being redrawn, some were in the old style and some links were missing. Next time we would redraw in a copy and swap it in when it is done.

**Placeholder names spread.** An invented company name was on the screens in dozens of places. Decide the names in the sample data before you draw.

**Agents need small steps.** Some text did not fit its box. Links were lost when a screen was redrawn. Large batches timed out and lost changes. Small batches with a check after each one worked.

**Large files get slow.** The viewer used more memory each time a big file was opened again, and once it hung our test machine. Smaller files, such as one per part of the app, are easier.

**Permissions need a look.** One older file was visible only to the admin account. Put everything in a shared team from the first day.

**Owning it means looking after it.** Setup took about a week, alongside other work, and most of that went into access and security around Penpot. Updates and backups are your job now, and the server needs plenty of memory. Ours runs beside other tools, so I have no separate cost to give you, and we have not measured the monthly upkeep. If you don't want that job, use the hosted version.

## Did it work a second time?

We used it again on a different app, for another question: which look? A few visual directions, the same handful of phone screens in each, with the same words and the same steps. When only the look changes, people talk about the look.

## Would I recommend it to other one-person software companies?

Yes, if you build for clients who need to see it before they agree to it.

Start with the hosted free plan. I have not used the hosted plan myself, but it costs nothing to find out if drawing first suits you. Move to your own server when you have more than one client in it, or when the drawings must stay private.

Skip it for a small change to an app that already exists. There, it is quicker to build the change and show it.

## What would I tell myself before the first project?

1. Number every screen.
2. Pick the sample names first.
3. Check the drawings against the scope in both directions: what is missing, and what is extra.
4. Agree the look on a few sample screens, and check the contrast, before drawing the rest.
5. Draw the dark version only for a few key screens.
6. Test the links every time a screen is redrawn.
7. Export the PDF last.

In [Part 5](https://feroshjacob.github.io/posts/2026/10/12/modern-software-for-small-businesses-and-nonprofits-part-5-scope-creep-during-the-ai-age) I wrote that AI makes it cheap to start things, and that I lose track of the details. Drawing first is the best answer I have found so far. It puts the whole app in front of two people before an agent writes the first line.
