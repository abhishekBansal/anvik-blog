---
# Draft for review: a page, not a post, so the home page, the feed and the sitemap leave it out.
# To publish: move it to _posts/YYYY-MM-DD-football-film-in-unreal.md and remove layout, permalink, date, sitemap and noindex.
layout: post
permalink: /football-film-in-unreal/
date: 2026-12-26
sitemap: false
noindex: true
title: "We made rendering fast. It wasn't what made our videos slow."
description: We moved a football film from Blender to Unreal Engine. Frames got fast, but the waiting moved to cloth, export and scene preparation, and to faults we found too late.
---

> **Draft for review.** This page is not listed on the blog yet. It still needs a cover picture and a final yes.

We've been building a small football film: 64.5 seconds, upright for Shorts and Reels, about Maradona's run against England in 1986. It has a full stadium at noon, simulated shirts, a generated commentator, a crowd and music. It's made on one workstation with an RTX 5070 Ti.

The work was done by AI agents. They wrote the code, staged the players and ran the renders. A person directed them, watched the results and made the decisions.

**The short version:** our first football scene took about 9 seconds a frame, so we spent our effort on rendering. That part worked. But the turnaround for a whole video has not really improved. The wait moved to cloth, export, import and scene preparation, and to finding faults after everything was already rendered.

<figure class="narrow">
  <img src="/assets/images/football-film/stadium.webp" width="540" height="960" alt="A full stadium at noon seen from high up, with small players around the centre circle and the title Mexico City, 1986.">
  <figcaption>The opening of the match, from the finished film.</figcaption>
</figure>

## Why we moved to Unreal

The scene started in Blender, with its high quality renderer, Cycles. One night shot of a goal took 9.35 seconds a frame at 1920x1080.

We have one rule for speedups: the picture must stay at least as good. Within that rule we got the shot down to 3.09 seconds, and it was slightly closer to our reference picture than before. The biggest gain came from no longer treating hundreds of glowing advertising panels as lamps. After that, almost all the time left was the actual tracing of light, with no single expensive part to remove.

Three seconds a frame is still slow if you want to make films regularly. Game engines draw scenes like this many times a second, so we kept Blender for building the scene and gave the drawing to Unreal Engine 5.9.

<div class="table" markdown="1">

| The same goal shot, 90 frames at 1920x1080 | Seconds a frame |
| :--- | ---: |
| Blender, first version | 9.35 |
| Blender, after our changes | about 3.1 |
| Unreal, our normal quality | 0.26 |

</div>

This is the same shot at the same size, but not the same picture. We matched the light to within about 12% in nearly every patch we measured. Skin is a little less warm, grass near the camera is clumpier, and the crowd casts no ray-traced shadow on itself. The person reviewing the film was happy with the picture, so we accepted that.

The finished film renders at 3 to 5 frames a second. The one exception is the shot through the net, at 1 frame a second, because thin moving cords need more samples. For the first complete version, all the shots together took about 28 minutes, including starting the engine for each one.

## What fast frames did not fix

Unreal only does one step. A change in movement goes through all of these:

1. Move the players
2. Simulate the cloth
3. Export from Blender
4. Import and build in Unreal
5. **Render**, the only step Unreal made fast
6. Add titles and sound
7. A person watches it. If there is a fault, start again at step 1

An earlier, 34 second version of the film shows the balance. Rendering all ten shots took 16 minutes. Exporting them took 15 minutes, or 32 when all the clothes had to be simulated again. Building the scenes in Unreal took another 1 to 5 minutes for each shot.

The last round of changes shows it more clearly. The first complete version was reviewed at 11:19 on December 26. The corrected film, with sound, was finished at 13:25.

<div class="table" markdown="1">

| Time | What happened |
| :--- | :--- |
| 11:19 | Review of version 1 arrives |
| 11:50 and 12:14 | Code for voice timing, poses and new movement is saved |
| 12:24 to 13:03 | Export files are written |
| 13:06 to 13:18 | Five shots are rendered |
| 13:25 | Version 2 is finished |

</div>

That's 2 hours and 6 minutes for five changed shots. The new frames themselves were written in just under 4 minutes, about 3% of the time.

The other two hours were not all waiting for the machine. They include finding the causes, planning new movement, writing checks and looking at test pictures. Exports, test pictures and final renders also share one queue, so they held each other up. But the result is the same: if Unreal had drawn those frames instantly, we'd have saved minutes.

We also have no timed run of a complete film in Blender, so we can't give a before and after for the whole job. What we can say is that a round of small corrections still takes hours, and that isn't the improvement we wanted.

So we timed one small change from start to finish. One player moves differently in one shot of 80 frames, in a film that is otherwise done:

<div class="table" markdown="1">

| Step | Time |
| :--- | ---: |
| Check the poses | 25 s |
| Simulate his clothes | 77 s |
| Export the players | 10 min |
| Pack and check the files | 84 s |
| Import and build in Unreal | 103 s |
| First test picture | 73 s |
| Render the shot | 93 s |
| Join, titles and sound | about 65 s |
| **Total** | **18.7 min** |

</div>

The export stands out. It wrote all 16 players again, although only one had changed, and the files of the other 15 came out identical. About 10 minutes of the 18.7 were wasted.

For a whole film of this size, built with nothing stored, we added up the measured and logged steps. It comes to about 1 hour and 55 minutes of machine time, possibly 2 hours and 20. Export and cloth take about half of that. Designing the movement comes on top.

## The faults came last

Version 1 had passed our automated tests, and the agents had checked many still pictures. Then a person watched the film and named five faults.

<div class="table" markdown="1">

| What was wrong | Cause |
| :--- | :--- |
| A player's open hands faced the wrong way | The twist of the forearm had the wrong sign |
| A hand seemed to grow out of a player's chest | It was his own forearm. The code had bent his elbow into his body |
| The voice counted beaten men before the picture showed it | Two events less than a second apart, and three sentences recorded in one breath |
| The goalkeeper dived away from the ball | We had used a recording of a high, flying save |
| A player's neck was bent at 90 degrees to his body | His head stayed level while his body bent flat |

</div>

None of these is subtle when you watch the film. The tests missed them because nobody had told them what a possible arm or neck looks like. The still pictures missed the timing because a still has no timing.

Each fault was small, and each one sent a shot back to the start of the chain. The fixes brought a new one too: a sleeve came off a player's arm, which we only saw in a test picture from Unreal.

We made a more basic mistake as well. The film was planned in landscape, and nobody had settled the format before the work was well under way. Then the request came for an upright film. A crop would have kept less than a third of the width, so every camera had to be framed again. From that request to the first upright version with sound took 2 hours and 53 minutes. One question at the start would have avoided most of that.

<figure class="narrow">
  <img src="/assets/images/football-film/number-ten.webp" width="1080" height="1180" alt="A player in a blue shirt with the number 10, seen from behind, runs across the pitch with the ball.">
  <figcaption>The run, from behind. Upright shots like this one needed new cameras.</figcaption>
</figure>

## Turning feedback into checks

The review asked for fixes that would hold for future videos as well. So most of the five faults became rules in the code:

- **Poses.** Every player is checked on every frame: neck, wrists, forearms, palms, and arms inside the body. The limits for neck and wrist come from 80 recorded human movements. A film that fails can't be exported unless someone writes down a reason.
- **Goalkeepers.** A dive has to say what it's aimed at, and the check compares the two.
- **Voice.** Lines are tied to events in the film, not to fixed seconds. "One man beaten" can no longer be spoken before he's beaten.
- **Clothes.** A sleeve that leaves its arm stops the export.

When we ran the pose check on the old film, it found the faults in the hands, the arm, the goalkeeper and the neck.

It has clear limits. It doesn't see fingers, skin showing through clothes, or a pose that is possible but stiff. It can't tell that a scene feels rushed. The agents look at frames and measurements, not at the film playing with sound, so that judgement still needs a person.

## Showing the film earlier

If a person has to watch the film to find the faults, they should see it before the expensive steps. So we built a rough preview. It has the real movement, cameras, cuts, voice, crowd, music and titles. It leaves out simulated clothes, spectators, blades of grass, blur and Unreal's light.

<figure>
  <img src="/assets/images/football-film/goal-preview-and-final.webp" width="1080" height="504" alt="The same moment twice: the ball in front of the net. On the left the stands are empty and the grass is flat. On the right there is a crowd, real grass and blur.">
  <figcaption>The same moment in the preview (left) and the finished film (right).</figcaption>
</figure>

The whole 64.5 second film took 4 minutes and 26 seconds as a preview, with the voice already recorded. Most of the five faults were about movement and timing, which is what the preview shows.

That's promising, but it isn't proof. We built the preview after this film was finished, and we haven't used it on a new one yet.

## What we still have not solved

- **Preparation is still slow.** We now know where the time goes, but we haven't fixed it. By our estimate, a small change could drop from about 19 minutes to 6. A whole new film would still take more than an hour.
- **We optimised before we measured the whole job.** We knew the time of every frame to a hundredth of a second long before we timed cloth, export and import.
- **We don't know the real turnaround for a new film.** Much of the work on this one was building tools that we can use again. The next film will show how much that saves.
- **Small faults remain.** One shirt rides up during a slide, and for a few frames a thigh cuts through a pair of shorts.

If you're about to speed up your own renders, time the whole job first, from the idea to the version someone approves. We made the most visible number better, and it wasn't the one that decided when the film was done.
