---
title: Dev Log #71: Owain's new guard footwork
date: 2026-12-09
---

Owain's guard and run movement now comes from purchased sword and shield motion capture. Seventeen clips were replaced, cleaned up and put back in Unreal on 9 December. A first sound library was also sorted for combat and the world scenes.

## At a glance

![Movement speeds before and after, clip fix results and sound library tiers](assets/img/gallery/devlog71_guard_footwork_1209.png)

## Guard and run from motion capture

- A sword and shield motion capture set was added to the project. It comes from the same studio as the brigand's motion capture, so both fighters move in one style.
- The first group replaces Owain's guard idle, eight guard walk directions and eight run directions.
- His casual walk and idle stay as they are.
- Clips with no match in the set keep the hand-built versions from the audit: the severing set, finishers, takedowns, grapples, the downed escape, the spike wall death, the bandage and the campfire rest.
- Each group is reviewed as a video before it goes into Unreal.

## Fixing the shield

The first review found the shield passing through Owain's head in some clips and the sword passing through the shield in others.

- The cause was the hand that holds the shield. In the raw clips the shield face tilted up 22 to 47 degrees. Owain's approved guard tilts it 15 degrees, and the shield sat too close to his face.
- Only the shield hand was changed. For every frame, a search tried small moves and turns of the hand, picked the smoothest path through the clip, and the arm followed.
- Every frame was then checked against the body, head, hair and clothes, and the sword blade against the shield.
- Result: no shield or sword clipping on any frame of the 17 clips. The fixed set was approved.

## Speed that matches the feet

- The game speed now follows the clip, so the feet do not slide.
- Guard walk goes from 0.70 to 2.09 m/s. Run goes from 3.20 to 3.73 m/s. The casual walk stays at 1.55 m/s.
- This applies to Owain's sword and shield set only. Other weapon sets and bodies keep their own speeds.
- A second slide showed up in testing. The blend that joins the end of each loop back to its start moved planted feet by up to 20 cm. A foot lock now holds each planted foot in place, on the legs only. The upper body and shield are untouched.
- After the fix, a planted foot drifts 0.5 to 1.5 cm per step. Tested in game, the median speed of a planted foot is zero in every direction.
- The clips match between Blender and Unreal to within 0.01 mm.

## A first sound library

- A royalty-free sound library was sorted for the game: 322 sounds in 112 folders.
- Each sound was scored from its name: 36 to use now, 71 usable with an edit, 45 as a layer only and 170 not usable.
- Best fits so far: sword swings, scrapes and heavy impacts, spear and stick hits, a spinning shield, creature voices for the Restless, body punches, a campfire, church bells, meadow birdsong, lake waves, storm and wind, and dog barks and a growl for the wolves.
- Nothing is in the game yet. Every sound gets a listening pass first, and the bells and birds get a check for period fit.

## Changes to the plan

- **Owain's sword and shield movement moves to motion capture,** group by group. Hand-built clips stay wherever the set has no match.
- **Game speed follows the clip** for this set, in place of a fixed speed.
- **A first sound library is chosen** for combat and the world scenes.

## Next

- Attacks from the same set: the three-strike light chain cut from one combo take, the heavy attacks, shield bash and kick.
- Defence: blocks, parries, broken parries and dodges.
- Hit reactions, deaths, knockdowns and the get-up.
- Listening pass on the sound library, then sound for the three world scenes.
