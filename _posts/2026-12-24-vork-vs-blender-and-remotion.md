---
title: "We tested a Blender killer. It replaced Remotion instead."
description: We ran vork, a new GPU renderer, against Blender and Remotion on our own videos. It lost at 3D and cut our 2D render time from 16.5 minutes to under 3.
image: /assets/images/vork/cover.png
---

We make a lot of short videos for our apps: wallpaper demos, chess lessons, science explainers. Rendering them is the slow part, so when a string of "Blender killers" turned up on X recently, we gave them a look.

Most turned out to be fast modelling tools. [vork](https://github.com/voyager-so/vork) was the one that is really a renderer, so that's the one we tested. It's open source, it runs on the graphics card, and scenes are written as JSON files. There is no editor to click around in.

**The short version:** it didn't replace Blender for us. It did replace Remotion for most of our 2D videos, and it's now our default for new ones.

## How we tested

We used our own videos rather than demo scenes, on one workstation with an RTX 5070 Ti and a Ryzen 5 9600X. Everything was rendered at 1080x1920 and 30 frames a second with vork 0.9.5, Blender 5.2.3 and Remotion 4.0.547.

We have one rule for speedups: the picture must stay at least as good. So every timing below comes with a picture check.

## Round one: 3D against Blender

The test was a five second shot from a chemistry video, with water molecules floating in front of a studio backdrop. We normally render it with Cycles, Blender's high quality renderer. We moved the same models, lights, materials and camera into vork.

<div class="table" markdown="1">

| Renderer | Whole shot | Picture |
|---|---|---|
| Blender Cycles (what we use) | 61 s | Our reference |
| vork, best quality mode | 71 s | Practically identical |
| vork, fast mode | 22 s | Right light and colour, rough edges |
| Blender EEVEE, six at once | 18 to 20 s | Smooth edges, different light |

</div>

<figure>
  <div class="cols" style="--n:4"><span>Cycles</span><span>vork best</span><span>vork fast</span><span>EEVEE</span></div>
  <img src="/assets/images/vork/edges.webp" width="1956" height="510" alt="Close-ups of the same white and red ball from four renderers. The first two look the same, the third has jagged edges, and the fourth is darker with a visible seam across the white ball.">
  <figcaption>The same spot in each render, enlarged three times. Look at the outline of the white ball in vork's fast mode.</figcaption>
</figure>

vork's best mode surprised us. It matched Cycles down to the small reflections, but it took longer to do it. The fast mode was almost three times quicker than Cycles, and that's where the edges went rough. Raising its quality setting didn't rescue it: by the time it was slower than Cycles, the edges still measured worse.

We also tried a glass flask with blue liquid inside. This one ran on a different machine without a graphics card, so we only compared the pictures.

<figure>
  <div class="cols" style="--n:3"><span>Cycles</span><span>vork best</span><span>vork fast</span></div>
  <img src="/assets/images/vork/flask.webp" width="1644" height="730" loading="lazy" alt="A glass flask of blue liquid beside a molecule, rendered three ways. In the third picture most of the blue liquid is missing.">
  <figcaption>In fast mode most of the liquid went missing. vork did print a warning about it.</figcaption>
</figure>

So for 3D we're staying with Blender.

## Round two: 2D against Remotion

[Remotion](https://www.remotion.dev) builds videos from React components. It opens the page in Chrome, captures each frame and encodes the result. We like it, but a lot of the time goes into taking pictures of a web page.

We rebuilt one of our [FluxWall](https://fluxwall.anvik.studio) templates in vork: phone footage with titles, badges, spring animations, frosted glass and a phone tilting in 3D. Then we rendered the same video both ways.

<figure class="narrow">
  <div class="cols" style="--n:2"><span>Remotion</span><span>vork</span></div>
  <video src="/assets/images/vork/side.mp4" poster="/assets/images/vork/side.webp" width="960" height="854" controls muted loop playsinline preload="none"></video>
  <figcaption>The first 12 seconds of the same FluxWall short.</figcaption>
</figure>

This time it wasn't close. After that first result we moved over all of our FluxWall templates and our chess lessons, and timed everything again.

<div class="table" markdown="1">

| Job | Remotion | vork |
|---|---|---|
| One 23.5 second short | 19.6 s | 7.7 s |
| All 41 FluxWall videos | 16 min 29 s | 2 min 48 s |
| One 60 second chess lesson, with sound | 53 s | 23 s |

</div>

<figure>
  <img src="/assets/images/vork/flat.webp" width="1440" height="1280" loading="lazy" alt="Four FluxWall video frames rendered by Remotion in the top row and by vork in the bottom row. The rows look the same.">
  <figcaption>Remotion on top, vork below.</figcaption>
</figure>

All 41 videos came out at exactly the same length. We compared more than 5,000 frames, and the largest average brightness difference in any frame was about 2 steps out of 255. Text can sit a pixel or two away from where Chrome puts it.

## What it cost us

- **Every template is a rewrite.** vork can't run React, so we wrote a small Python kit that does what the browser did for free: measuring text, wrapping lines, springs, shadows and frosted glass.
- **Small mistakes are easy to make.** Ours included a fade that let the previous scene show through at the edges, a long line that ran into a button, and music that was 3 dB too quiet against the voice. We only caught them by comparing against the Remotion version, so keep yours until you've done that.
- **There's no quality setting for MP4.** vork writes at a fixed 12 Mbit/s. We have it write images and encode those ourselves, which gives smaller files. If you're happy with its own encoder, the 23.5 second short takes 3.4 seconds instead of 7.7.
- **It's young.** We've pinned the exact version and will compare our templates again before moving to a newer one.

## Should you try it?

- **If you render a lot of 2D video on an NVIDIA card,** yes. That's where it gave us real time back.
- **If you render a few videos a month in Remotion,** probably not yet. The rewrite will cost more than you save, and Remotion's live preview is hard to give up.
- **If you're hoping to leave Blender,** not for this kind of work. It's worth checking again in a few months.

## The small print

These are our scenes on one machine, so your numbers will differ. The 3D result rests on a single shot. The flask was a separate, smaller render in Blender 5.3.1. The batch of 41 ran three videos at once, and Remotion had four Chrome tabs for each. For FluxWall we capture lossless PNG frames in Remotion, and JPEG would be quicker. Chrome was drawing on the processor's built-in graphics; moving it to the NVIDIA card made an earlier edit about 7% faster. The Remotion time for the single short uses eight tabs, the quickest setting we found. We have no connection to the vork, Blender or Remotion teams.

Happy to answer questions at [hello@anvik.studio](mailto:hello@anvik.studio).
