---
title: "fireBase and fireStore as queueSystem"
description: "The start of the queueing system phones now join the line, but the line does not move yet."
category: DEVELOPMENT
author: Keanu
date: 2026-11-30T21:41:44.129Z
---

Nobody enjoys standing in line, least of all kids at a book fair. Today I started on a digital queue for our dragon game: families take a number on their own phone and play a mini-game until it's their turn.


![screenshot 2026 11 30 224052](../../assets/blog/20261130214141-screenshot-2026-11-30-224052.webp)

## Why phones and server never talk directly

In our game, the server decides everything. I wanted to keep it that way for the queue, but there's a problem: **a family's phone can't reach our server.**

The server runs on a laptop that sits behind **two routers**: ours, and the one from the fair, which ours gets its internet from.

```
phone (4G or fair Wi-Fi)  →  internet  →  fair's router  →  our router  →  laptop
                                               ✗               ✗
```

A router lets devices inside call out, but it doesn't let strangers call in. To get through, both routers would have to forward that traffic to our laptop. We can set that up on ours, but the fair's router isn't ours to change. It would also put our game server on the open internet.

Calling **out** does work. So the phone and the server both call the same place, **Firestore**, an online database that pushes changes live:

```
phone  ──►  Firestore  ◄──  server
```

They communicate **indirectly**, through a mailbox. The server opens the line itself and keeps it open, so nothing ever has to connect into our network. If our internet drops, the queue pauses, but the game doesn't need Firestore to keep running.

## The phone asks, the server decides

The first idea was to let the phone take its own number from Firestore. I didn't like that: the phone would be changing our queue, with nothing of ours in between. So I drew a different plan:

```
phone                 Firestore              our server
"a ticket, please" →  requests/{userId}  →   picks the next number
"you are number 14" ← tickets/{userId}   ←   writes the ticket
```

Firestore only passes things on. **The server still handles everything**: it picks the number, writes the ticket and keeps the count. A phone may leave a request, and read the queue and its own ticket. The security rules refuse everything else.

## Starting small

I had never used Firebase before. I set up a project, a database and the rules, and began with one test: when a round ends, our server adds 1 to a number in Firestore. A page on our website shows that number and updates without a refresh. With that working, I had the route from server to phone, and could build the queue on top of it.

## What I learned

- **Firestore has no auto-increment.** We keep the last number ourselves and raise it in a **transaction**: the ticket is saved, the counter goes up and the request disappears, all together or not at all.
- **Anonymous sign-in** gives every phone a hidden ID without a login. That's how a phone finds its own ticket again after a refresh.
- **Deleting a request matters.** Otherwise a family could never queue a second time.
- **A Vue composable** is like a custom React hook. All the queue logic on the phone is in one, separate from the mini-game.

## Working with AI, and checking it

I used Claude for a large part of this. It guided me through the Firebase setup, wrote most of the queue code and added a setup guide to our README. I decided how the system works.

I didn't just accept the code. I went through it line by line and kept asking what each part did. That showed me what we didn't need, and what would be hard for my team to understand later.

### Things we could leave out

- **The average game time in the database.** It's only used to estimate the waiting time, so the server never needs it. A number on the website is enough.
- **Group names.** Moving a line only takes a number. If we add names later, they can stay on the phone.
- **Extra components.** The AI split our queue page into several new files. I had it put everything back into one component with a `queueGameStep`.
- **A check that was hardly needed.** Before giving a ticket, the server checks whether the request still exists. I asked when it could ever be gone, and the answer was: almost never. It's still in there, but now I know it can go.

### Things I had rewritten

Requests are handled one by one, so whoever asks first gets the lowest number. This line did that, but I couldn't see where anything was waiting:

```js
line = line.then(() => giveTicket(doc)).catch(err => console.error('ticket failed:', err.message));
```

Now the waiting is written out:

```js
const handleInOrder = async (request, previous) => {
  await previous; // wait until the previous ticket is done
  try {
    await giveTicket(request);
  } catch (error) {
    console.error('ticket failed:', error.message);
  }
};
```

I also had a condition turned around, because I expected "exists" to mean "continue":

```js
if (!requestSnap.exists) return; // before
if (requestSnap.exists) { … }    // after
```

And many names didn't say what they did. `takeTicket` doesn't give you a ticket, for example. It only asks for one:

| Before | After |
|---|---|
| `takeTicket` | `requestTicket` |
| `start` | `connectToQueue` |
| `asked` | `waitingForNumber` |
| `stops` | `stopListeners` |
| `queue, old, pending` | `queueSnap, ticketSnap, requestSnap` |

## What's next

Joining the line is built, but I still have to test it with real phones. The line doesn't move by itself yet either yet.
