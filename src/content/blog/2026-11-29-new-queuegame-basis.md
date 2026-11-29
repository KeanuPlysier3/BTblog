---
title: "New QueueGame basis"
description: "This blog goes through how i build the new QueueGame"
category: DEVELOPMENT
author: Keanu
date: 2026-11-29T11:00:07.875Z
---

![image 132](../../assets/blog/20261129110006-image-132.webp)

I made a new game for our website: books fall down the screen, each one carrying a symbol, and you save a book by drawing that symbol with your finger. It started as an AI-generated snippet in plain JavaScript that could recognise drawn shapes. This post covers how I went from that snippet to a game in Vue.

## Understanding the snippet first

I didn't want to build on code I couldn't explain, so I first went through it and added comments. It knows five symbols: a vertical line, a horizontal line, a caret (^), a V and a lightning bolt.

It starts by collecting the points your finger passes. A stroke shorter than 20 pixels counts as a tap and is ignored. After that, it recognises the shape in two ways.

**1. Direction codes.** It walks along the stroke and writes down up, down, left or right for each step. Then it removes small wobbles and repeats, so a long list of steps becomes something short like `DRD` (down, right, down). That code is compared with the code of each symbol.

**2. Point by point (the "$1" method).** People draw fast or slow, big or small. So the stroke is first redrawn as 64 evenly spaced points, scaled to a fixed size and centred. Then it is compared with each symbol, point by point:

```js
const normalise = (points) => centre(scale(resample(points, N)));
```

Both methods give a score from 0 to 1, and below 0.8 the shape is not recognised. The game uses the second method to decide which book you saved. The first is only shown next to it, so I can compare them.

## Converting it to Vue

The recogniser stayed a plain JavaScript file, `recognizer.js`, because it only does maths. The screen became a Vue component, `QueueGame.vue`:

- **Template refs** give me the two canvases: one for the falling books and one to draw on.
- **`ref`** holds what the screen shows, such as the score, the hearts and the feedback text.
- **`onMounted`** adds the event listeners and starts the game.
- **`onUnmounted`** stops the game loop and removes the listeners on `window` and `document`. Without this, they keep running after you leave the page.

## Building the game

**Falling books.** A game loop with `requestAnimationFrame` moves the books down. The movement is based on the time between frames, so the speed is the same on a fast and a slow phone. There are at most three books on screen.

**Getting harder.** Every point makes the books fall a bit faster, up to a maximum:

```js
const speed = Math.min(BASE_SPEED + score.value * SPEED_STEP, MAX_SPEED);
```

**Saving a book.** When you draw a symbol, every book with that symbol is saved. You get one point, however many books matched.

```js
onScreenBooks = onScreenBooks.filter((book) => book.name !== name);
```

**Losing hearts.** You have three hearts. A book that reaches the drawing pad costs you one. The heart is its own small component, which gets the number of hearts as a prop.

**Feedback.** At first a saved book just disappeared, which felt abrupt. Now it grows, glows gold and fades out. The wizard breathes gently and bounces when you save a book, all in CSS.

## What I learned

- A canvas needs its own pixel size. Without correcting for the screen's pixel ratio, lines look blurry on a phone.
- On a phone, dragging a finger scrolls the page. The game has to block that while you draw.
- The game loop lives outside Vue. The books are a plain array that I redraw every frame, and only what the interface shows is a `ref`.

## How I used AI

The recogniser started as an AI-generated snippet, which I then read through and commented. I also used Claude while building the game: for questions about the conversion to Vue, and for the styling, 

## What's next

- The other screens of the game are still being designed so waiting and implementing those.
-Building the automatic queue system
