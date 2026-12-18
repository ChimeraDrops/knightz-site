---
title: Dev Log #74: Testing a comic book look
date: 2026-12-17
---

This week we started a style test. The question is simple: would KnightZ look better as a 3D comic book? To find out, we are building a second copy of the demo level in a stylized look and will compare the two side by side. No decision has been made yet. The demo on itch.io keeps its current look.

## How the test is set up

- The test runs on a copy of the Fall Edge demo level. The live demo and its assets are never edited. Every change goes onto a copied asset.
- Eight fixed cameras cover the same views in both levels: player start, a wide view of the wood edge, the brigand camp, the cart, Owain and a brigand in fighting range, both faces up close, and a tree canopy.
- The work runs in phases with a check after each one: style choice, a small sample set, then environment, props, characters and a full play test. Each phase starts only after the last one is approved.

## Picking a look

We tried three looks on the current scene using screen effects only:

- **Clean toy:** soft shading, bright colour, almost no lines.
- **Comic:** ink outlines on characters, thinner lines on props, three hard light steps and cool shadows.
- **Grim ink:** heavy black lines and large dark shadows.

Comic won. Characters wear a 2.5 pixel ink line and props a thinner one. Plants, ground and the backdrop get no lines, because lines on grass and leaf cards turned them into black blobs. Light is split into three steps: shadow, mid and lit. Exposure is fixed in the test level so the steps do not shift as you move.

## Converting the level

- Owain and all three brigand types now use comic materials in the test level, with outlines in normal play.
- A script converted every material in the level, more than 600 mesh parts, in a few minutes. Skin, cloth, metal, bark, rock and ground all read as one style now.
- Faces held up well. The fine skin noise is gone and faces read as clean shapes up close.

## Chunky leaves

The biggest change came from the trees. Each tree species uses a texture sheet of small leaf sprays. A new image tool merges those sprays into solid clumps and paints each clump in three flat tones, lit from the top left. We did this for the oak first, then for ash, birch, blackthorn, crab apple, dog rose, field maple, hawthorn, hazel and holly. Every crown at the wood edge now reads as bold shapes of light and dark.

A small loss: holly berries, rose hips and spring blossom merge into the leaf colour. None of these show in the autumn demo.

## Performance

![Frame time at the eight test cameras, current look and comic style test](assets/img/gallery/devlog74_style_test_frametime_1217.png)

The comic filter costs some time on its own. The solid leaf clumps more than pay it back: they draw faster than the fine sprays. After the leaf pass, every test camera ran a little faster than the current look. The two sets were measured on different days, so a back to back check is still to come.

## What is next

- Ground plants and grasses, which still show fine detail next to the bold trees.
- Ground paths, sky clouds and one or two shrubs that still read as flat olive blobs at a distance.
- Props: shared wood, cloth, leather and iron materials, then fixes per prop.
- Characters: bolder brows and eyes, simpler hair and cloth, and the severed parts and blood in the same style.
- Then a full play test and a side by side comparison. That comparison decides whether the whole game moves to the comic look, takes parts of it, or keeps its current style.
