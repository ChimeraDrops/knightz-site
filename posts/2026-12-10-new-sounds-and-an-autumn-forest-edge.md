---
title: Dev Log #72: New sounds and an autumn forest edge
date: 2026-12-10
---

The combat demo got its first full set of sound effects on 10 December. Swings, hits, voices, footsteps and menu clicks now play in the demo build. The demo fight also moved to a new level at the edge of an autumn wood, under a normal daytime sky.

## At a glance

![Sound effects made, picked and added to the demo build](assets/img/gallery/devlog72_new_sounds_1210.png)

## Sound effects made in house

- The missing demo sounds were made with a local AI text-to-sound model that runs on our own machine. It has an open licence that allows commercial use.
- Each sound starts from a short written prompt. 44 sounds were asked for, with three takes each.
- Every take is listened to and picked by hand. 68 of the 132 takes were rejected.
- The picks were cut, trimmed, levelled and looped into 58 clips and added to the game.
- Notes from the listening pass were acted on. One pain take was split into two lines that play at random. A scream that rang too much was softened. A brazier loop was slowed down. Three winter winds will cycle at random.
- A second batch with rewritten prompts redid the ones that missed. It added a brigand attack yell, two deer gallops and a deer alarm bark.

## Voices recorded for the fighters

- The pain, effort and guard broken voices are our own recordings, cut into 17 clips.
- They were cleaned up to remove a tinny, echoey sound and levelled to match the rest.
- Owain and his allies use them as recorded. The brigands use the same clips pitched a little lower and slowed slightly, so the two sides sound different.
- These recordings replace the generated pain and hit voices.

## What plays in a fight

- A swing now makes a sound whether it hits or misses. Sword, seax and shield each have their own swing.
- Kicks and shield bashes have body impacts. Sword hits add a flesh cut, and heavy hits add blood.
- Fighters grunt on most attacks and cry out when hit. A short cooldown stops voices from stacking.
- Brigands sometimes yell as they wind up, gasp when they step back in fear, scream when a limb is cut and groan when they die.
- After a death the sword drops and the body falls, each on its own beat.
- Every fighter has footsteps, spaced by how fast they move.
- The menus click and give a soft sound on hover.

The fire, wind, snow, livestock, wolf and deer sounds are made and in the project. They will be wired into the three world scenes next.

## An autumn forest edge

![Player view across the ring toward the autumn wood](assets/img/gallery/devlog72_fall_edge_view_1210.jpg)

- The demo fight moved from the forest glade to a new level at a western forest edge, the same spot as the deer and wolves scene.
- The goal is to show the autumn colours. The old glade looked mostly green for two reasons: the demo never set a season when it started, and its older trees stayed green in autumn.
- The demo now sets autumn when play begins. Every plant and the environment follow it.
- All 49 older trees in the level were swapped for the current oak and ash at the same spots. None of the trees in the level are green now.
- 88 new shrubs and trees ring the fight area: hawthorn and blackthorn thickets, dog rose, hazel and bramble in front, then small trees, then oak, ash and field maple. Leaf and twig litter is denser toward the wood.
- A brigand camp sits under the wood edge with a fire, a tent, a lean-to, bedrolls, a weapon rack, a loot pile and a woodpile. Deadwood, stumps and rocks dress the edge of the ring.
- The cart ambush, the three enemy waves, the spawn points and the boundary wall came over from the glade unchanged.
- A painted backdrop of the distant woods surrounds the level, captured in daylight in autumn colours.

![Overview of the fight ring at the forest edge](assets/img/gallery/devlog72_fall_edge_ring_1210.jpg)

## A normal sky for the demo

- The demo level now uses a clear daytime sky in place of the red ash sky of the hub. The hub keeps its ash sky.
- The sun sits in the south and lights the wood edge as seen from the fight ring. Light fog adds depth.
- Leaf litter pads and flat clover and grass patches near the ring read as orange or lime discs in daylight. They were removed.

## The grass circle

- In play, a round patch of dense, knee-high grass followed the player with a hard circular edge.
- The cause is ground grass that only grows within a set distance of the camera. Past that edge only the ground texture remains.
- For the demo, that grass is turned off while the demo runs. The ground is the terrain texture plus the hand-placed grasses and flowers.
- A fix for every map is planned: drop the flat grass pads, fade grass out over a wider band, stagger the end distance per plant, and tint the distant ground to match. Smoother level of detail changes for trees are planned with it, with a Nanite test on three tree species.

## Changes to the plan

- **Demo work only for now.** The fix for the grass circle on every map and the level of detail work wait until main development resumes.
- **The demo fight is at the autumn forest edge,** with a normal daytime sky. The forest glade level is kept but no longer used.
- **Demo sound effects are made in house** with a local AI model and picked by ear, with our own voice recordings for the fighters.

## Next

- Play test of the new sounds and the new level: sound balance against the music, how often fighters yell and grunt, sun strength, camp scale and brigand paths around the camp.
- Sound for the three world scenes: fire, wind and animals.
- Better wolf sounds, shorter cow calls and a stag roar.
- A new packaged build of the demo once the level is approved.
