---
title: Dev Log #75: Grass that stays put
date: 2026-12-18
---

A short update on the comic style test. The chunky leaf pass from the last dev log passed its review in play. Every tree and shrub at the wood edge now reads as bold clumps of light and dark. One complaint came out of that play session: grass kept appearing in a ring around the player as he walked. That is fixed in the test level.

## Why the grass popped in

The grass ring came from draw distance. Each patch of placed ground plants has a distance where it fades out and stops drawing. Many grasses and small plants stopped at 25 to 50 m and started fading at 10 to 25 m. Walk a few steps and new grass faded in right in front of you. The live demo uses the same values, so the ring shows there too.

## The fix

- Every ground plant patch that stopped drawing closer than 160 m now fades out between 120 and 160 m.
- The high detail versions of each plant now hold twice as far before they switch to simpler ones.
- That covers 475 plant patches and about 30,500 individual plants in the test level.

![Grass draw distance before and after, and frame time at three test cameras](assets/img/gallery/devlog75_grass_draw_distance_1218.png)

## The cost

We measured the level before and after the change, back to back in the same session. Frame time went up by about 3 percent at the player start, the wide view of the wood edge and the fighting range camera. That is well inside the limit for the style test.

## Beyond the test

The same change will carry over to the main game for placed ground cover on every map. Bigger maps hold far more plants, so they will need a shorter fade distance or fewer plants at range. That work joins the existing post-demo task for grass around the player.

## What is next

- Confirm in play that the grass ring is gone.
- Ground plant sheets in the comic style, so grasses and ferns match the bold trees.
- Ground paths, sky clouds and the last shrubs that still read as flat olive blobs at a distance.
- A back to back frame time check of the full test level against the live demo.
- Then props, characters and the side by side comparison that decides the look of the game.
