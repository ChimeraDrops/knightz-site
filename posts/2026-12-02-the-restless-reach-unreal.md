---
title: Dev Log #68: The Restless reach Unreal
date: 2026-12-02
---

The Restless (undead) are now in Unreal. Twenty-five Restless figures stand in a review lineup on the three base bodies. The plan for the demo's world scenes is also set: four short scenes, with the winter night at the manor ready to build first.

## At a glance

![Restless figures in Unreal by body, and the demo world scenes](assets/img/gallery/devlog68_restless_unreal_1202.png)

## One body set for all the Restless

All Restless now use the healthy male, large male and healthy female bodies. The four early undead bodies from the start of the project are retired. Their files stay on disk but will not go into Unreal.

The body decides how a Restless fights:

- **Large male:** slow, tough and hits hard.
- **Healthy male:** normal speed, weak, comes in numbers.
- **Healthy female:** faster and weaker, and crawls faster once a leg is lost.

The look is set by the variant. Recent, Old Dead, Drowned and Roman each have their own enemy type. Possessed, Starved, Flayed and Half skeletal are extra looks for variety in larger fights and random encounters. Damaged Roman helmets and greaves are approved for the Roman figures and will be built next.

## Into Unreal

- 25 Restless character blueprints, each with body, head, hair or beard and a full outfit.
- Every body, head, garment and hairstyle has four levels of detail. Shape-changed bodies, such as Drowned, Starved and Roman, got their lower levels of detail built from the base body plus the shape change.
- 614 mesh files exported from Blender.
- New materials: Restless skin with an emissive option, eyes that glow red, and torn cloth that shows mud, blood and rot from painted vertex colour.
- Looks that only change the skin reuse the living body mesh with a new material.

Imports ran in small batches with a cleanup between them to keep the editor stable.

## Still to check

- The figures have not been tested with animation yet, and the red eyes have not been checked in a dark scene.
- On the Roman figures the head looks paler than the body in daylight.
- Male hair and beards fit only one of the three generic heads so far.
- Torn cloth shows skin underneath in places. Body masks under the clothes are not built yet.
- The female limb sever set and sever pieces for the Restless are still to build.

## World scenes for the demo

The demo will show the wider world in four short staged scenes. They loop behind the title menu, fill a Learn More page with caption cards and close the demo with a winter teaser. An inventory of what is already in Unreal set the order:

- **Winter night at the manor:** ramparts, braziers, winter trees and defenders are all in. It needs falling snow and night lighting. Build now.
- **Pasture:** Owain walks a field path past grazing sheep. The ewe and ram are finished in Blender and wait for import.
- **Herding:** two herding dogs bring runaway sheep back. Waits on the dog and sheep import.
- **Farming:** ploughing with the ox, cutting hay and stacking sheaves. The props are in. Work animations and a final plough are missing, so this scene uses a stand-in or waits.

The same footage will be the trailer source for the site, itch.io and Discord.

## Changes to the plan

- **The Restless use the three base bodies only.** The early undead bodies are retired.
- **Restless enemy types are set by body.** Large male, healthy male and healthy female each have their own moveset row.
- **The Restless went into Unreal before the demo ships.** Dev Log #64 said their import would wait until the demo was done. They still stay out of the demo and every demo scene.
- **Roman helmets and greaves are added** to the Roman figures.
- **Four world scenes** are planned for the demo menu, the Learn More page and the closing teaser.

## Next

- Build the winter night scene, then import the sheep and the herding dog.
- Test the Restless with animation and check them in the dark.
- Roman helmets and greaves.
