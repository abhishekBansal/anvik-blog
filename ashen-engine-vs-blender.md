---
# Draft for review: a page, not a post, so the home page, the feed and the sitemap leave it out.
# To publish: move it to _posts/YYYY-MM-DD-ashen-engine-vs-blender.md and remove layout, permalink, date, sitemap and noindex.
layout: post
permalink: /ashen-engine-vs-blender/
date: 2026-12-28
sitemap: false
noindex: true
title: "Ashen was five times faster than our Blender render. We're still using Blender."
description: We rebuilt our most complex chemistry shot in Ashen, a film engine made for AI agents. It came close to the picture we wanted, but most of that look had to be written by hand.
image: /assets/images/ashen/cover.png
---

> **Draft for review.** This page is not listed on the blog yet. It still needs a final yes.

[Ashen](https://github.com/embwl0x/ashen-engine) is an open source film engine made for AI agents. You describe a film, and your agent writes the scene as code and renders it on your own computer. Our videos are already made by agents writing code, so we wanted to see if it could take over some of the work we give to Blender.

**The short version:** it was more than five times faster than our best Blender setting and about half as fast as our quick one. It got close to the look of the best setting, but only after we wrote the gloss, the reflections and the shading for this one shot ourselves. We're staying with Blender for chemistry.

## The shot

We picked the most complex shot from our chemistry videos. It's from "Why does ice float?": 48 water molecules tumble as a liquid, then lock into the open six-sided rings of ice. It lasts six seconds, at 1080x1920 and 30 frames a second.

To keep the test fair, we took the position of every molecule, every bond and the camera from Blender and gave the same numbers to Ashen. So the movement is identical, and only the drawing differs.

As usual, the work was done by AI agents. One wrote the first version for Ashen, and a second corrected it and measured everything.

<figure class="narrow">
  <div class="cols" style="--n:2"><span>Blender</span><span>Ashen</span></div>
  <video src="/assets/images/ashen/side.mp4" poster="/assets/images/ashen/side.webp" width="1200" height="666" controls muted loop playsinline preload="none"></video>
  <figcaption>The whole shot: Blender's best setting on the left, Ashen on the right.</figcaption>
</figure>

## The speed

We ran everything on one workstation with an RTX 5070 Ti, with nothing else using the graphics card. In Blender we have two settings: Cycles, which traces light and gives us the final picture, and EEVEE, which is quicker and simpler.

<div class="table" markdown="1">

| Renderer | Whole shot | Seconds a frame | Extra video memory |
| :--- | ---: | ---: | ---: |
| Blender Cycles (what we use) | 197 s | 1.10 | 1.9 GB |
| Blender EEVEE | 17 s | 0.10 | 0.8 GB |
| Blender EEVEE, split in four | 11 s | 0.06 | 6.1 GB |
| Ashen, film quality | 35 to 39&nbsp;s | 0.20 to 0.22 | 11.6 GB |
| Ashen, high quality | 35 to 37&nbsp;s | 0.20 to 0.21 | 12.0 GB |

</div>

Ashen's time includes making the finished video file. Blender's doesn't, but that adds only a second or so.

The memory surprised us more than the time. Ashen started five helper processes by itself and used about 12 GB of a 16 GB card, for a scene made of little more than 144 balls.

## The picture

Position, timing and backdrop matched early. The atoms took longer.

<figure>
  <div class="cols" style="--n:4"><span>Cycles</span><span>EEVEE</span><span>Ashen, first version</span><span>Ashen, final</span></div>
  <img src="/assets/images/ashen/closeup.webp" width="1920" height="640" loading="lazy" alt="Close-ups of the same red and white balls from four renders. The first has small sharp highlights and deep red shadows. The third has large soft highlights and pale shadows. The fourth is closer to the first, but a little flatter.">
  <figcaption>The first frame, up close. Look at the highlights and at the dark gaps between the balls.</figcaption>
</figure>

In Cycles, the balls look like glazed ceramic because light really bounces between them and they reflect a photo of a studio. Ashen can trace reflections on a Mac. The Linux version we used can only reflect what is already on the screen, and it has no glaze. In the first version, the highlights were wide and soft and the gaps between the balls looked milky.

So we wrote the missing parts as extra code for this shot:

- **Highlights.** We measured where three small reflections sit on each ball in Blender and drew them in the same places.
- **Shadows.** For every ball, we work out how much its neighbours cover it, and darken it towards deep red.
- **Side and back light.** We replaced two of Ashen's lamps with simple maths, because they left grain in the shadows.

That took seven rounds in total. The result is close at a small size. Side by side, Ashen's atoms are still a little darker and flatter, and the bright rims are missing.

We also compared the pixels in three frames. On average, Ashen's film quality was 5.6 steps out of 255 away from Cycles, and EEVEE was 8.9. That isn't a win over EEVEE, though: we adjusted Ashen to match this exact picture, and we left our EEVEE setting as it was.

## Why we're staying with Blender

- **The look doesn't carry over.** Those highlights are painted at fixed spots. They work because this camera always looks straight ahead. If it turned, they'd be wrong. In Blender, we'd just move the camera.
- **It's more code.** This scene is 16 lines in Blender, on top of about 640 lines that all our chemistry scenes share. In Ashen it's 238 lines, and it still borrows its movement from Blender. Some of that could be shared too if we made more scenes.
- **We already have a faster option.** When we need speed more than looks, EEVEE takes half the time or less.

## What we didn't test

This was one shot, on Linux, with one version of Ashen from December 28. We didn't try glass, water or solid ice, and our chemistry videos use a lot of those. We didn't try it on a Mac, where it can trace reflections. And we didn't touch what Ashen is really built for: cities, landscapes, people, weather and sound.

Two things did work well. Setup took about half a minute and stayed inside one folder, and we had the first side-by-side video about 20 minutes after downloading the engine. If your agent is starting a film from nothing and you don't have a look to match, it's worth trying. These are our own scenes on one machine, so your numbers will differ.
