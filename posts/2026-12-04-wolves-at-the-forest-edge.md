---
title: Dev Log #70: Wolves at the forest edge
date: 2026-12-04
---

A third world scene for the demo is built in Unreal. A red deer herd grazes at the edge of an autumn wood. Five wolves break from the trees and chase them across open pasture. The stag and hind went into Unreal to make it happen.

## At a glance

![Deer and wolves scene timeline, gallop speeds and scene stats](assets/img/gallery/devlog70_deer_wolves_1204.png)

## The scene

- Three stags and five hinds graze in front of the trees under a clear midday sky.
- Five wolves creep along the tree line from the first frame.
- One hind stands sentry. She turns her ears, then barks a warning at about five seconds.
- The wolves break cover. All eight deer bolt within about a second. Deer facing away go straight into a gallop. Deer facing the wood lift their heads and turn to flee.
- Three wolves chase the herd out of shot. Two pull up. One howls and one scans the field.
- The camera stands 27 m out in the pasture at eye height. It pans from the herd to the wolves, follows the chase, then settles on the two wolves.
- 20 seconds at 30 frames per second. Every runner has its own lane, and no two animals pass closer than 1.3 m.

## Stag and hind in Unreal

- **Stag:** 34 clips and four levels of detail.
- **Hind:** 33 clips and four levels of detail.
- Both share a new deer skeleton in Unreal. The white hart and roe buck will join it later.
- These two went in ahead of the planned batch import of all animals, the same way the ewe and herding dog did.

## Faster deer

The first cut was reviewed and two problems came back: one stag did not flee, and the herd looked too slow.

- The stag that stood his ground had an antler threat that ran past the moment the wolves reached him. He now turns and runs with the rest.
- The speed was checked before anything changed. Hoof speed on the ground matched the travel speed in every gait, so the first cut was true to the clips. The clips themselves are slow. The stag gallop covers about 2 m per stride. A real red deer covers 4 to 5 m.
- In the second cut the deer run 1.7 times faster: 7.4 m/s for a stag and 6.5 m/s for a hind. Each deer now covers 77 to 93 m in the shot.
- The wolves run at their full chase speed, 6.6 m/s.
- The cost is some hoof slip during the gallop. The proper fix is a longer gallop stride for the stag and hind in Blender.

## Getting autumn on screen

The wood had to show autumn colour. The first test came out fully green with spring blossom. The day of the year in the environment controls only reached the bought foliage. The game's own trees and plants follow a separate season setting. With both set to autumn, the canopy and shrubs turn orange, red and gold. Only the render changed. The project still starts in spring.

## Changes to the plan

- **A deer and wolves scene joins the demo world scenes,** next to the winter watch and the spring pasture.
- **The stag and hind went into Unreal early,** on a new deer skeleton.
- **A longer gallop stride** for the stag and hind is added to the animal list.

## Next

- Sound for all three scenes.
- Longer gallop stride for the deer, and a start clip from grazing into a run.
- Farming scene, once work animations exist.
- The rest of the animals into Unreal.
