---
title: Dev Log #67: Every sever saves a clip
date: 2026-12-01
---

The combat demo now records a short video clip every time Owain severs a limb. The first version works in the editor. The Give feedback and Report a problem buttons now open the KnightZ Discord, where testers can post in the #feedback channel.

## Sever clips at a glance

![Sever clip recorder, first test fight and status](assets/img/gallery/devlog67_sever_clips_1130.png)

## How the clips work

The game keeps the last 14 seconds of play in memory. It grabs the game view about 30 times a second, shrinks each frame to at most 1920 pixels wide and compresses it in the background.

When a cut severs a limb, the recorder waits 3.5 seconds and then writes a clip. Each clip runs from 6 seconds before the cut to 3.5 seconds after it. The slow motion, the sever camera zoom and the HUD are all in the shot.

Each clip is an H.264 MP4 at 6 Mbit/s with a still image of the cut beside it. A small KnightZ: Failing Light watermark with the website address sits in the bottom right corner.

Clips belong to the current session. They are cleared on a restart or a quit to the title screen. A console switch turns recording off.

## First test

One scripted fight in the editor produced one sever and one clip. The clip ran 9.5 seconds, held 247 frames at 26 frames per second and came to 7.1 MB.

## Known problems

- The sky above the tree line comes out black in the clips, and the ground looks brighter than in the game. The likely cause is a colour format mismatch when frames are read back. Not fixed yet.
- The clips use the normal game camera with the sever zoom. A replay from a low cinematic camera is not built.
- Debug text and the lock-on marker show up in clips when they are on screen.
- The memory cost of the 14 second buffer and the effect on frame rate have not been measured.
- Clips have not been tested in a packaged build yet.

## Feedback goes to Discord

Give feedback and Report a problem now open an invite to the KnightZ Discord server. The invite works for players who have not joined yet. The About page names the #feedback channel.

## Changes to the plan

- **Sever clips are in.** The clip format is decided: MP4 video with a watermark and a still image of the cut.
- **The feedback channel is set.** Demo feedback and problem reports go to the #feedback channel on Discord.

## Still to build for the demo

- The end-of-fight gallery: thumbnails of each clip, tick the ones to keep, open the folder and clear the rest.
- A cinematic replay of the cut.
- A fix for the black sky in clips.
- A teaser, scenes of the wider world behind the title and a fuller About page.
- Music, weapon sounds and brigand voices.
- Key rebinding and gamepad support.
- A test on a mid-range PC.
- A release build with the debug tools off and a smaller package.

## Next

- A new packaged build with the clip recorder inside it.
- Hands-on play of the packaged demo: combat feel, the dodge and fear step clips, the sever camera, menus by mouse and settings.
- The brigand's own blocks, light parries and deaths.
