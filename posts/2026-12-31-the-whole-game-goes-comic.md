---
title: Dev Log #77: The whole game goes comic
date: 2026-12-31
---

The comic look is no longer a test. The whole game now uses it: every character, animal, prop, building, plant, the terrain, water, blood, fire and the sky. It also runs faster than the old look.

## Plan change

Dev Log #76 said there was no decision yet to restyle the full game. That decision is made. KnightZ moves to the comic look, with ink outlines and three light steps, from here on. The free demo on itch.io is still version 0.3 for now.

## What changed

- Characters, hair, outfits, weapons, the Restless and gore.
- Animals, props, buildings, trees, shrubs, ground plants and terrain.
- Blood, fire and the comic ash sky.
- The older oak, ash and alder trees and their distance images. Their leaves now turn in autumn and match the winter state, so every tree follows the season switch.
- Winter twigs are thicker and flatter, with clear berries.
- River and creek water now has three depth colours, drawn light and dark shapes and flat foam. Flow, foam and the live simulation around the player work as before. Wading legs and riverbed stones no longer show through the surface.
- Ground decals use flat tones and hard edges.

The world maps were not edited. The look is added when the game runs, so level work and the restyle stay separate.

## Faster frames

![Frame time and texture memory before and after the restyle](assets/img/gallery/devlog77_restyle_performance_1231.png)

- Combat demo fight: 10.71 ms to 5.86 ms per frame.
- A region map start view: 6.05 ms to 3.94 ms.
- The hub map: about 7.0 ms to 6.26 ms, with texture memory down from 807 MB to 469 MB.

Most of the demo gain, about 4.4 ms, came from the sever clip recorder. It made the processor and the graphics card wait on each other every frame. It now reads frames without waiting. Clip size and quality are unchanged.

Other savings: characters switch to lower detail levels sooner, 37 weapons plus the bow and sling gained detail levels, texture sizes were capped, and some surface detail that the flat look does not show was removed. Full detail models are unchanged up close.

## Checked in play

- A 16 minute scripted demo fight with no crash. Win and lose screens both trigger, and sever clips record with correct colours.
- All ten region maps and the demo level viewed in play.
- The hub in spring, autumn and winter: trees, water and twigs correct in all three.

## Six more animals in Unreal

The ram, goat, hound, wolfhound and red fox are now in Unreal, and the wolf was imported again on the updated canine skeleton. Each has four detail levels, a physics body and the comic materials. Together they bring 317 clips. Every clip matches its Blender length, and root travel matches Blender to within 0.0045 cm.

## What is next

- A look check on the new water, the older trees and the decals.
- A new demo build with the full restyle.
- The player outfit reads very dark on the world maps. It needs a lighter pass.
- Footstep markers and review levels for the new animals.
- Night, snow and interiors in the new look are still to be checked.
