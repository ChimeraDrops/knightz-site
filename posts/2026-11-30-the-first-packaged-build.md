---
title: Dev Log #66: The first packaged build
date: 2026-11-30
---

The combat demo now builds as a standalone Windows game. The first package came out at 2.96 GB and starts in the demo clearing. Four more demo items went in today: a fear step-back for the brigands, a settings menu, a content warning and a way to report problems. The menus also got their final art.

## Where the demo stands

![Demo checklist and the first packaged build](assets/img/gallery/devlog66_demo_build_1130.png)

## The first packaged build

The demo had only run inside the editor until now. Getting a standalone build took seven fixes.

- A third-party physics plugin shipped as editor-only files. It is now built from its open source code, so the game build can link it.
- One sky material check only exists in the editor. Game builds now skip it.
- The build only collects the demo level. It used to try to pack every map in the project.
- Several items the game loads by name (inputs, HUD, blood and sparks, weapons, combat tuning and Owain's animation set) were missing from the first cook. They are now on an always-include list.
- The build tool stalled on a version control check. That step is now watched and cleared during every build.

The full build, cook and package run takes about four minutes. A 40 second smoke run with no input stayed up, loaded the demo clearing and found the menu font inside the package. One prop material falls back to the default and still needs a look.

Nobody has played the packaged build yet. Hands-on testing is planned for next week.

## Menu art, final pass

The menus now use the full-size KnightZ logo and illuminated button plates at full resolution. Headings and button labels are set in Uncial Antiqua, an open-licence uncial font. Each label opens with a large red or gold first letter. The hovered button switches to a lit parchment plate with ink lettering. The logo glare was retuned to the new art, with a flare on the Z and a glint on the lower gem.

## Brigands step back in fear

When Owain severs a brigand, the others flinch. Each living brigand still in the fight steps back about 75 cm on a licensed motion capture clip and holds off attacking for about 1.5 s. The step starts 0.2 s after the cut lands. Three scripted runs of all three waves produced the expected number of fear steps and no fighter left the ground.

## Settings

A settings screen now opens from the title and the pause menu:

- Graphics quality: Low, Medium, High or Epic.
- Display: fullscreen, borderless or windowed.
- Mouse speed from 50 to 200 percent, and invert look.
- Volume from 0 to 100 percent.

Settings are saved between runs. Key rebinding and a gamepad check are not built yet.

## Content warning and problem reports

A warning screen now appears once before the title: the demo shows graphic violence, severed limbs and blood, and is meant for mature players. Players can continue or quit.

About the game now has a Report a problem button. It opens the folder with the game's log and the feedback link, and asks the tester to attach the newest log.

The title menu now reads Begin, Combat instructions, Settings, About the game, Discord, Website and Quit.

## A correction to Dev Log #65

The brigand dodge clip from Dev Log #65 worked in the soak runs, but its entry was never saved to disk. Later sessions fell back to the scripted slide. The entry is now saved and confirmed after two editor restarts. Every asset save is now checked for success.

## Changes to the plan

- **A packaged build exists.** The demo can now be tested outside the editor.
- **The physics plugin is built from source** so it can ship with the game.
- **Final menu art and font are in.** The menu art no longer needs a final pass.

## Still to build for the demo

- Short clips saved on every sever, a replay and an end-of-fight gallery. The clip format is still being decided.
- A teaser, scenes of the wider world behind the title and a fuller About page.
- Music, weapon sounds and brigand voices.
- Key rebinding and gamepad support.
- A test on a mid-range PC and a feedback channel link.
- A release build with the debug tools off and a smaller package.

## Next

- Hands-on play of the packaged demo: combat feel, the dodge and fear step clips, the sever camera, menus by mouse and settings.
- The brigand's own blocks, light parries and deaths.
