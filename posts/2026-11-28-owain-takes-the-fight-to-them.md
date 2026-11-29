---
title: Dev Log #64: Owain takes the fight to them
date: 2026-11-28
---

The combat demo got a full day of test fights. The main finding was that fights had become defensive. Owain blocked and parried well but rarely struck. A new set of offence rules now rewards attacking and punishes button mashing. Only two brigands fight at once, and a third waits his turn.

## Why striking did not pay

Test fights measured the problem.

- Owain's light attack takes about 0.7 s from press to hit. A brigand's wind-up can be as short as 0.34 s. An opening light lost that race every time.
- A strike that landed bought no time. The brigand could attack again 0.1 to 1 s after flinching.
- A second brigand could strike during any of Owain's swings.

## Advantages for attacking

- **Initiative.** For 0.75 s into Owain's swing, the brigand he is swinging at cannot start an attack. He can only defend or take the hit. Other brigands are held off for the same time, but only on the opening swing of a chain.
- **Pressure.** A strike that lands delays that brigand's next attack by 0.6 s, or 1.0 s for a heavy. A hit early in his wind-up cancels it.
- **Guard damage.** A blocked heavy now does twice the guard damage it did before. A parried strike does half.

## Penalties so it is not a button mash

- **Repetition is read.** A three-hit light combo is free. From the fourth light in a row he starts to guard and parry more often, and from the fifth he can get his guard up even while flinching. A heavy resets the count.
- **A parried light still hurts.** It staggers Owain, and with two brigands active the other one often lands a combo during the stagger. To keep single lights fair, brigands parry them less often than heavies.
- **Commitment.** A light that has not struck yet can be pulled back into guard. Stamina is still spent. Heavies cannot be pulled back.

![Test fight results as each offence rule was added](assets/img/gallery/devlog64_offence_runs_1128.png)

The first try without initiative was lost in wave 1. With every rule in, Owain landed 56 to 62 strikes per three-wave fight and won each time. The best run ended on 95 health with two hits taken. Four full three-hit combos landed in the latest run.

## Two at a time

Only two brigands now fight Owain at once. A third stands back about 7.5 m, faces him and starts no attack. He still defends if struck.

When an active brigand's guard falls to 30% or less, he can swap out with a reserve who has at least 25 points more. Both then wait 10 s before swapping again. Guard does not recover while a brigand rests in reserve.

![How the two-at-a-time rule and the offence rules work](assets/img/gallery/devlog64_two_at_a_time_1128.png)

## Footwork

Waiting brigands used to circle Owain every time he turned. Their waiting spot was tied to the way he faced. Now each brigand picks his spot from where he stands. He holds still for a moment, steps in, steps out or shifts to the side, then settles. Side steps move away from the nearest ally. Flankers walk to a spot and stand there instead of orbiting.

## No more jumps

A brigand sometimes shot across the screen in the air, passed Owain and landed on his far side. Attacks with a lunge and the dodge both launched him. Both are gone for living enemies. Brigands already close the distance during the wind-up, and the dodge is now a ground step back of about 1.1 m. A full three-wave test fight had zero frames with a brigand off the ground.

## Other fixes

- **Brigands left standing at their spawn.** Two spawn points sat just past the distance where brigands give up and walk home. Each wave now measures that distance from the middle of the clearing, so every brigand in a wave approaches.
- **Vanishing heads.** In close camera views the head, hair and clothes could disappear once a body bent over or fell. They now share the body's bounds and stay visible.
- **Clothing on the dead.** Trousers stay hidden above the knee while a character is alive, so they never poke through the tunic in motion. They now show once a character is dead, so a fallen body is not hollow inside the tunic.

## Changes to the plan

- **Two at a time** is now the rule for living enemies. Undead are not limited.
- **The combat demo comes first.** The Restless (undead) do not feature in the demo. Their import into Unreal waits until the demo is done.
- **Offence is a design goal.** Fights should reward attacking, with a cost for repeating the same move.

## Known issues

- A broken brigand can still swap out to the reserve, which takes a sever chance away from the player. A rule to keep broken fighters in is being considered.
- After an arm sever reaction the dead clothing switch comes about a second after he lands.
- A small gap remains at the waist inside the tunic.

## Next

- Hands-on play of the offence rules, the new footwork and the HUD.
- Tune how safe an opening light feels.
- The brigand's own parries, dodges and deaths.
