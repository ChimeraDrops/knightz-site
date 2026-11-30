---
title: Dev Log #65: The demo gets a front door
date: 2026-11-29
---

The combat demo now runs from start to finish. It opens on a title screen, has a pause menu, and ends on a win or lose screen. Button mashing now costs stamina and time, nobody leaves the ground in a fight, and a killing cut slows the game for a moment so the player sees it land. The HUD is approved.

## Two clips from the demo

The first clip is a full three-wave fight from the offence prototype covered in Dev Log #64. Owain fights two brigands at a time while a third waits.

<video controls preload="metadata" playsinline poster="assets/img/gallery/devlog65_offence_fight_1128.jpg" style="width:100%;border-radius:6px;border:1px solid #3a4146;margin:8px 0 24px"><source src="assets/video/devlog65_offence_prototype_1128.mp4" type="video/mp4"></video>

The second shows the brigand's arm sever reaction on the test floor, with the blood that pumps in beats.

<video autoplay loop muted playsinline poster="assets/img/gallery/devlog65_sever_reaction_1127.jpg" style="width:100%;border-radius:6px;border:1px solid #3a4146;margin:8px 0 24px"><source src="assets/video/devlog65_sever_reaction_1127.mp4" type="video/mp4"></video>

## Start to finish

![Demo screens, mash penalties and the sever camera](assets/img/gallery/devlog65_demo_flow_1129.png)

- **Title.** Begin, Combat instructions, About the game, Discord, Website and Quit. The clearing stays live behind the menu, and the waves hold until Begin.
- **Combat instructions.** A list of the controls.
- **Pause.** Resume, Restart, Combat instructions and Quit to title.
- **Won and lost.** "The clearing is yours" or "Owain has fallen" appears 3.5 s after the last blow. Both offer Play again, Give feedback, What comes next..., Title and Quit.
- **Coming soon.** What comes next... opens a card with links to this site and the Discord.
- **Restart** goes straight back into the fight and skips the title.

## Menu art, first pass

The menus now use the KnightZ: The Failing Light logo and illuminated button plates with knotwork ends. Two bands of glare sweep across the logo at different speeds, with a pulsing flare on the Z and a glint on the lower gem. Buttons brighten on hover.

This first pass was cut from a mockup image, so it is low resolution. A final pass needs the logo and plates at full size and an uncial font for the button labels.

## Mash penalties

Dev Log #64 added rewards for attacking. Two new costs keep it from turning into a button mash.

- **Stamina climbs through a chain.** The second swing of a chain costs 1.4 times the stamina. The third costs 1.8 times. This applies to lights and heavies.
- **Missing costs time.** A swing that touches nobody, because it was out of reach or dodged, lasts 0.35 s longer. The window to chain the next swing opens 0.35 s later too.

## Nobody leaves the ground

Heavy knockback, shield bash, kick and the blade kick-off used to launch living fighters into the air. They now slide back along the ground instead. Reactions that come from an animation clip move the body through the clip itself. The undead still get thrown.

## A real dodge for the brigand

The brigand's dodge now uses a licensed motion capture clip: a short step back of about 1.5 m with planted feet. It replaces the scripted slide. In the soak runs every dodge used the clip.

## The sever camera

When a cut takes a brigand out, game speed eases to a quarter and the view narrows by 30%. It holds for about a second, then speed returns over 0.6 s as the body falls. A second cut during the effect holds it again. It has been checked in a scripted fight and is waiting for hands-on play.

## Soak runs

Five full fights ran unattended at three times speed with a scripted Owain. Three were won, one lost and one result was not recorded. Across all runs no fighter left the ground, no more than two brigands were active at once and no run got stuck. The scripted defence is coarse at that speed, so these runs test stability, not balance.

## HUD approved

The bronze brooch HUD passed hands-on review and is now marked complete.

## Changes to the plan

- **The demo has a defined shape.** Title, three waves, a win or lose screen and a coming soon card.
- **No airborne fighters.** Living fighters stay on the ground in combat. Only the undead can be thrown.
- **The HUD is done** for the demo.

## Still to build for the demo

- Short clips saved on every sever, a replay from a low camera, and a gallery at the end of the fight to keep the best ones.
- A teaser behind the What comes next button.
- Scenes of the wider world looping behind the title, and a fuller About page.
- Other brigands stepping back in fear when one goes down.
- Settings for graphics, key rebinding and gamepad.
- Music, weapon sounds and brigand voices.
- A content warning at launch, a test on a mid-range PC, a crash report route, and a packaged build.

## Known issues

- The new menus were tested by script. Mouse clicks and key presses on the buttons are next.
- The reserve swap did not come up in the soak runs and needs another check.

## Next

- Hands-on play of the whole demo from the title screen.
- The brigand's own blocks, light parries, deaths and fear step.
- Sever clip capture.
