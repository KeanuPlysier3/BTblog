---
title: "Bug fixes, clean up, and a lot of UI updates"
description: "Bug fixes, clean up, and a lot of UI updates"
category: DEVELOPMENT
author: Keanu
date: 2026-12-12T23:06:00.339Z
---

Our installation worked when we played it the way we meant it to be played. A book fair does not work like that. Wi-Fi drops, batteries die, and families do things in an order nobody planned. So before adding anything new, I cleaned up the code and then went looking for ways to break it. I did this with an AI coding assistant (Claude Code): it searched, tested and helped with solving the issues, I questioned its ideas and decided what went in. 

## First, tidying up

The code had grown feature by feature, with long comments and mixed naming. Every file now follows the same order, JavaScript and Vue use camelCase, and the CSS uses BEM. It sounds dull, but it paid off right away, because I could follow the code again while fixing it.

We also dropped the silhouettes. The riddles now show the comic character itself, and we renamed our little heroes to "wizards", so "character" only means a figure from a book or comic.

## The bugs

**A booth that stayed locked.** After sending an answer, the iPad locks until the next riddle arrives. If the connection dropped at the wrong moment, that riddle never came. Now the server sends the current riddle again when a booth reconnects.

**A spare iPad that was not allowed in.** The server counted every booth number ever used, so a replacement iPad was told all booths were full. A number is now only taken while an iPad is connected on it.

**Walk-ins locked out.** A family could walk up and join while nobody was queuing. If someone else then took a number on their phone, the walk-ins suddenly got a password screen. The server now waits until the booths are free, and the waiting team keeps its turn.

**Two team numbers.** Your phone said team 16, the big screen said team 1. The screen counted rounds, the queue counted tickets. They now match.

**Smaller ones.** A team skipped while playing the minigame was told to wait "-5 minutes". And the round length was still set to a testing value, so a round would never have ended.

## What I learned

Fixing a bug often took less code than understanding it. Several first proposals added new variables or counters. Asking "why do we need that?" usually led to something smaller. I also had to ask for explanations of code I had written myself, which showed me how quickly I lose the overview of the queue logic. The project has become so big that i have started losing track of the code i zrote.
