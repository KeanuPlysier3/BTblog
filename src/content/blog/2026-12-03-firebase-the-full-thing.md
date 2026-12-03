---
title: "Firebase the full thing"
description: "implementing a moving line, and a timer for teams not showing up."
category: DEVELOPMENT
author: Keanu
date: 2026-12-03T11:56:04.768Z
---

## How it works
You scan a QR code at the stand and you get a number. On your phone you see which number is being called and how many groups are ahead of you.

The tricky part: what if two phones ask for a number at the exact same moment? If the phone picks its own number, both could end up with number 12. So the phone isn't allowed to pick. It only writes "I want a number" into a `requests` collection. Our server on the laptop picks up those requests one by one, in order, and gives out the next number inside a Firestore **transaction**. A transaction reads and writes in one go.

Everything else is in one document, `queue/status`:
- `lastNumber`: the last number that was handed out
- `nowServing`: the number that's being called now
- `skipAt`: the moment the called group runs out of time

Every phone listens to that document live (`onSnapshot`), so when we call the next group, all phones update straight away.

## The 3-minute countdown
If a group doesn't show up, the line shouldn't get stuck. At first I wanted every phone to start its own timer, but then every phone shows a different time, depending on when it loaded. So now the server writes one fixed end moment (`skipAt`) to Firebase, and every phone counts down to that. If nobody shows up, the server skips the number.

## On or off
The game also has to work without the queue (The queue is an optional system). So there's one setting, `queueUsed`. When it's off, the server doesn't even load the Firebase code.

## AI
I built this with a lot of help from Claude Code. It explained transactions and helped me write the queue logic in `server/queue.js`. It also made mistakes: it once gave a wrong example of which group gets called when, and I had to fix how I'd turned the queue off myself because it broke other functions. In case I let claude write by itself everything was discussed before hand. I asked for snippets to see what would change, so I stay aware of changes in my code.
