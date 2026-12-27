<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" alt="CutTheRope-Mod" width="340">
  </picture>
</p>

# CutTheRope-Mod

A mod for **Cubes and Portals** that brings Om Nom and the mechanics of *Cut the Rope* into the
voxel world: hang candy from a rope, swing it, slice the rope with a swipe of the mouse, and watch
the little green monster open his mouth and catch it in mid-air.

> Unofficial fan project. Not affiliated with, endorsed by or connected to ZeptoLab.
> *Cut the Rope* and Om Nom belong to ZeptoLab — this mod is a tribute made by a fan.

![version](https://img.shields.io/badge/version-1.0.2-green)
![game](https://img.shields.io/badge/Cubes%20and%20Portals-0.25.0--alpha.1-blue)

## What's in it

**Om Nom.** He hatches from a spawn egg or crawls out of a box, hops around instead of walking, and
is alive in the small ways: his eyes wander and he blinks while he is standing still. Hold a candy
near him and he grins at you, wanting it. Feed him and he follows you around. Crouch and touch him
and he sits down ("Sit") until you tell him to get up ("Up"). Hit him and he shrinks into a sad
little dome. Now and then he begs for candy on his own, and now and then he just looks sad.
He walks over to candy left on the floor and eats it with a mouth that opens wider than his whole
body — and if candy comes falling from above, he tilts his head back, opens up, and catches it.
If he opens his mouth and the candy lands somewhere else, he is sad about it for a few seconds.

**The rope.** Right-click a block and a rope hangs below it, swinging on real pendulum physics.
Right-click the rope with candy in hand and the candy hangs from the end. Right-click another rope
with an **empty** hand and that rope ties itself to the same candy — so one candy can hang from two
or three ropes at once, pulled between them. Left-click gives it a shove. Hold the right button and
**move the camera sideways**: a white blade sweeps the way you moved and cuts. The candy flies off
with the speed the swing gave it.

**The box.** "Feed with Candy": put it down, right-click it, and two eyes watch you from the dark
inside. Fifteen seconds later Om Nom climbs out.

**The bubble.** The candy that touches it goes inside and floats upward. Click the bubble to pop it
and the candy drops again.

**The star.** It spins and glows in mid-air. Candy that passes through it makes it vanish in a burst
of sparks — the first star of a run plays one sound, the next one plays another.

**The ramp.** A cardboard chute. Candy that lands on it slides down, passes from one ramp to the
next, and shoots off the bottom end — a way to steer the candy across the room to Om Nom.

**The air cushion.** Place it and it faces the camera — its nozzle points back at you, the way Create's
blocks face whoever places them. Hold Shift while placing and it points where you are looking instead. A quick click lets out a
little puff that nudges the candy — hanging on a rope, inside a bubble or flying free. Hold the click
and it lets out all its air at once: a strong blast that sends the candy much farther, then it slowly
fills back up.

**Candy on the floor** stacks up to six per block. Crouch with candy in hand to place one, crouch
with an empty hand to pick one back up.

**ZeptoLab logo.** A bonus item. Right-click holding it and a thank-you appears on screen with a
spinning star.

## Install

Copy both folders into your mods directory:

```
~/.cubes-and-portals/mods/cuttherope
~/.cubes-and-portals/mods/cuttherope_hud
```

Then enable them in the world's mod list and start the world. `cuttherope` needs the game's
`animals`, `cane` and `colors` mods, which ship with Cubes and Portals.

In game, `F5` reloads mods without restarting.

## Controls

| What you want | How |
|---|---|
| Hang a rope | Right-click a block with the rope in hand (it hangs from the cell below) |
| Make the rope longer | Right-click the hook again with another rope (up to 4 blocks) |
| Hang the candy | Right-click the rope with candy in hand |
| Tie another rope to the same candy | Right-click a second rope with an **empty** hand |
| Shove the candy | Left-click the rope |
| **Cut the rope** | Hold the right button near the rope and move the camera left or right |
| Pop a bubble | Click it |
| Break a star or an empty bubble | Left-click it (the item comes back to you) |
| Place a bubble / star / air cushion | Right-click a block (it lands on the side you clicked from, or on top) |
| Aim the air cushion | It faces you when placed; with Shift held it points where you look |
| Small puff / full blast | Click the cushion / hold the click on it |
| Break the air cushion (back to your bag) | Shift + left-click it |
| Feed Om Nom by hand | Right-click him with candy |
| Sit / stand | Crouch and right-click him with an empty hand |
| Leave candy on the floor | Crouch and right-click the ground with candy |
| Pick candy back up | Crouch and right-click the pile with an empty hand |

## Recipes

All of them are shapeless.

| Item | Ingredients | Makes |
|---|---|---|
| Candy | 2 sugar cane + 1 red dye | 2 |
| Rope | 3 sugar cane | 3 |
| Ramp | 3 paper + 1 rope | 2 |
| Bubble | 2 paper + 1 blue dye | 2 |
| Star | 2 yellow dye + 1 white dye | 1 |
| Air cushion | 2 paper + 1 red dye + 1 yellow dye | 1 |
| Spawn egg | 1 egg + 2 candy + 1 lime dye | 1 |
| "Feed with Candy" box | 4 paper + 1 candy | 1 |

## How it is built

`cuttherope` is a **two-sided mod** (`side = both`): the world runs on the server — Om Nom, the
pendulum physics, the candy, the ramps — while the drawing of the ropes, the bubbles and the stars,
and the mouse swipe that cuts, run on the player's own machine, because `core.render` and
`core:input` do not exist on a server. In a single-player world there is no connection at all, so
the two halves talk through memory instead of `core.net`, and the swing is drawn every frame.

The candy is a thing with a position and a velocity, and each rope is a **constraint** on it: "you
cannot be further than L from my hook". That is why one candy can hang from several ropes, and why
cutting one is simply removing one constraint from a list.

Every model is generated by Python, no Blender involved:

| Script | Makes |
|---|---|
| `make_omnom.py` | `omnom.gltf` — Om Nom and his 15 animation clips |
| `make_box.py` | the box, the candy on the floor, the item icons |
| `make_candy.py` | `candy_world.gltf` — the candy that hangs from the rope |
| `make_bubble.py` | `bubble.gltf` and its painted reflections |
| `make_star.py` | `star.gltf` — the five-pointed star |
| `make_cushion.py` | `cushion0..4.gltf` — the air cushion, full to almost empty |
| `make_sprites.py` | `rope_held` and `zeptolab_held` — items that are only an icon, as a pixel plate |

Run any of them from inside the `cuttherope` folder (`python3 make_star.py`) to rebuild that asset.
They need `numpy` and `Pillow`.

## Credits

- **ZeptoLab** — *Cut the Rope* and Om Nom. All credit for the character and the original game is
  theirs; this is a fan tribute, nothing more.
- **Cubes and Portals** — the game this runs in.
- Sounds taken from the original game, used here in a non-commercial fan project.

## License

Three kinds of file, three sets of terms. [NOTICE](NOTICE) lists exactly which files fall where.

- **The code** — the Luau source, the Python generators and the documentation — is under the
  **MIT License** ([LICENSE](LICENSE)): use it, change it, learn from it.
- **The art made for this mod** — the bubble, the star, the air cushion, the ramp, the rope, the box
  and the spawn egg — is under **CC BY 4.0** ([LICENSE-ASSETS](LICENSE-ASSETS)): reuse it anywhere, even
  commercially, as long as you credit it.
- **What comes from *Cut the Rope*** — the sounds, the candy artwork, Om Nom and the logos —
  belongs to ZeptoLab, and nothing here grants any right over it.

This mod is an unofficial, non-commercial fan project.
