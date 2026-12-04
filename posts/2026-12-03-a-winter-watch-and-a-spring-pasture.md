---
title: Dev Log #69: A winter watch and a spring pasture
date: 2026-12-03
---

The first two world scenes for the demo are built in Unreal. One is a winter night on the palisade. The other is a spring pasture where a herding dog brings back a stray ewe. The ewe and the herding dog went into Unreal to make it happen.

## At a glance

![Pasture scene timeline and the status of the demo world scenes](assets/img/gallery/devlog69_world_scenes_1203.png)

## Winter watch on the palisade

- Owain, Custennin and Madog stand watch on the manor wall with swords and shields.
- The camera starts outside the wall, pushes in, then rises up and over to settle behind the three guards.
- Red sky, snow on the ground, falling snow, burning braziers and lightning in the distance.
- The shot runs 20 seconds at 30 frames per second, rendered at 1920 x 1080.
- Four versions so far. The latest puts 125 walking figures on screen at once with no errors.

## Spring pasture

- Three cows, two oxen and ten ewes graze in a field under a clear sky.
- Each animal grazes at its own pace and steps forward to new grass. Two ewes lift their heads as the dog runs past.
- One ewe wanders off. The dog gets up, gallops wide around her, cuts her off and walks her back to the flock. Then it lies down again.
- The herding scene planned in Dev Log #68 is now part of this one.

## Ewe and herding dog in Unreal

- **Ewe:** 27 clips and four levels of detail on the new small herd skeleton.
- **Herding dog:** 48 clips, 13 face shapes and four levels of detail on an updated canine skeleton with a new shoulder setup.
- The wolf, hound, wolfhound and fox will move onto the updated canine skeleton later.
- These two went in ahead of the planned batch import of all animals.

## Fixing sliding feet

The first pasture render had feet that slid and animals that stuttered. The fixes are now rules for every scripted scene:

- Walk and run clips play in place. The travel is keyed on the animal.
- One-shot moves, such as a flee turn, take their travel from the clip's own root motion, frame by frame.
- Every clip change lands on a whole frame, so no frame is skipped.
- Walks start and stop on the step whose hooves best match the standing pose.

In the second version 13 of the 16 animals show no drift at all. Planted hooves slip at most 0.14 cm in a frame.

## Found along the way

- The Restless materials had not been saved with a setting needed on animated characters. They looked fine in the editor but would have rendered plain grey in the packaged demo. Fixed.
- In winter, ground cover and grass still show green over the snow in normal play. It was hidden for the render. A proper fix is planned.

## Changes to the plan

- **Pasture and herding are one scene.** The demo now needs three world scenes instead of four.
- **The ewe and herding dog went into Unreal early,** ahead of the full animal batch.
- **A new canine skeleton** will carry all the dogs, the wolf and the fox.

## Next

- Farming scene, or a stand-in, once work animations exist.
- Sound for the scenes.
- Ram, goat and the rest of the animals into Unreal.
- Grass and ground cover that turn white under snow.
