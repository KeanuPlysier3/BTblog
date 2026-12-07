---
title: "Step 11: Sprite sheet"
description: "Sprite sheet for the game assets."
category: DESIGN
author: Pham
date: 2026-12-07T15:10:40.456Z
---

## Overall
1. Since our game assets are 2d, we needed to create sprite sheets for the characters to keep them lively.
2. This is was new for me, I've never worked on a sprite sheet before, so I was kind of nervous. 

## Dragon
To make the movement more natural, I decided to separate the body of the dragon into smaller piece and change them accordingly each frame.
This was our original sprite sheet for the dragon.

![screenshot 2026 12 07 at 15 01 43](../../assets/blog/20261207145352-screenshot-2026-12-07-at-15-01-43.webp)

Keanu helped me tested this out. He said the result looked funny because the wing movement was too little while the frame rate was fast, the dragon ended up moving like a fly. 

Therefore, we decided to make the movement bigger.

![screenshot 2026 12 07 at 15 56 19](../../assets/blog/20261207145634-screenshot-2026-12-07-at-15-56-19.webp)

Since the movement is bigger now, I had to use a line to guide the y position of the dragon. However, with such big movement and few frames, the dragon movement seems laggy. 

As a result, I had to add more frames to the sprite sheet.

![screenshot 2026 12 07 at 15 02 22](../../assets/blog/20261207145815-screenshot-2026-12-07-at-15-02-22.webp)

The more movement and frames there were, the more guidelines I needed. Therefore, I had to use more guidelines for both the dragon's head and its wings.

**More natural and concise:**

The more movement and frames there were, the more guidelines I needed to add, especially for the dragon's head and wings.

## Character

![screenshot 2026 12 07 at 15 02 38](../../assets/blog/20261207150656-screenshot-2026-12-07-at-15-02-38.webp)

For the wanted movement, I tried using a new Figma effect called **3D Transformation**. It was helpful because I didn't have to export the images and edit them in Photoshop.

![screenshot 2026 12 07 at 16 07 49](../../assets/blog/20261207150836-screenshot-2026-12-07-at-16-07-49.webp)
