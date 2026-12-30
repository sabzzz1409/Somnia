# Adversus Gnostic

A retro first-person horror arena game that runs in the browser. Made for phones in landscape, with no HUD: your body, your weapon and the world tell you how you are doing.

One HTML file. Plain JavaScript and Canvas. No engine, no libraries, no server.

## Design rules

- **No HUD.** Nothing shows health, stamina or ammo except your body, your weapon and the world.
- **No visible controls.** No thumbstick or jump button on screen; touch just works.
- **Roblox mobile is inspiration for the look and feel only,** never a reason to add a HUD.
- **Mobile only,** played in landscape.

## Play

Open it on a phone and turn it sideways, then tap to go fullscreen (where the browser allows it). The screen refits after rotating. Computers are blocked; tablets count as mobile.

To host it free with GitHub Pages: **Settings → Pages → Deploy from a branch → main / (root)**.

## Controls

- **Left half:** drag to move (the thumbstick is invisible).
- **Right half:** drag to look.
- **Tap the right half:** jump.
- **Attacks** are automatic: look at a target.

Close targets get the shovel. Far targets get the revolver.

## The farm reward

Kill 50 aliens on the farm to be beamed back with a new power, for the rest of that run:

- Jump higher, up to **5 jumps** before landing (tap again in the air).
- Actions cost half the stamina.
- A thick, pulsing **green outline** around your weapon shows you have it.
- A message announces it: "JUMP HIGHER. 5 TIMES."

Dying on the farm ends the run.

## Reading your body

- **Health:** red closes in from the edges.
- **Stamina:** your arm sags, then the world turns grey.
- **Ammo:** 6 rounds in the cylinder, up to 6 spares beside it.
- **Darkness:** stop hitting things and black creeps in.

## What is out there

- A stadium with hills and pits that reshape every minute
- Walking, flying and digging enemies
- A sky that goes from blue to grey to red to a night with only lanterns and eyes
- Biblically accurate angels that blink. Don't watch.
- A wandering purple hole with sandworms underneath
- A glowing stretch of wall that drops you onto a farm with cows and a UFO
- Original 8-bit music and a church choir, generated in code

## Endings

There are five. Locked badges on the menu will insult you and give a clue.

<details>
<summary>Spoilers</summary>

1. **Tree Sacrifice:** let the darkness take you, never shoot an angel, then walk to the burning tree.
2. **Angel Exodus:** in the darkness, shoot the angels until their light kills you.
3. **Meteor Extinction:** make 10 kills at night, then kill every remaining enemy.
4. **Worm Meal:** fall down the hole and kill all five worms.
5. **Devil by the Horn:** one angel is false. Hit it 12 times, then kill what comes out.

</details>

## After all five endings: the true ending

Once all five badges are earned, every new game gives you:

- **Parry:** a 20% chance to block an enemy attack.
- **A sun you can shoot.** It takes 8 hits. Each one cracks the sun and sky further and darkens it. The last one brings a pitch black thunderstorm.

Over 20 seconds, a 10-floor spiral stair tower rises in the middle of the stadium, with an open terrace on top. The whole tower is lit while the stadium around it stays black. The stair is a wide hallway with an open colonnade, like the Leaning Tower of Pisa. A tall tentacled stalker rises from the ground, smoking black, and follows your path. **One touch is death.** Shots and the shovel only stall him. In the storm the warning **DON'T DO IT. IT'S SIN** flashes, and water pours down the arena wall, slowly flooding the stadium. Fall off the tower and you float; swim back to the stair. Staying in the water hurts after a moment. The stalker swims too. Sometimes a twitching eye opens on his head; look at it and the screen tears apart. and lightning cracks every few seconds. Each floor has one torch, two aggressive guards (one on foot, one flying) that never follow or respawn, and spare ammo. An embryo cries on the terrace, louder as you get closer. Floors are too high to jump between, and the alien jump power stops working, so you must climb the spiral. Bullets do nothing to the embryo: reach it and the view turns to it, the shovel strikes and the crying stops. That is **Self Execution**.

## Saving

Only your ending badges are saved, in the browser's local storage.

## Credits

Game design by me, from a notebook sketch. Code written with Claude.
