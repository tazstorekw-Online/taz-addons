# Taz Addons

Addons for Warhammer Online: Return of Reckoning, by Taz.

## Taz Multi Circle

Circles on the ground around you, so you see distances instead of guessing. Every class has its own circles, its own pictures and its own pointer with the feet written inside.

**[Download Taz-Multi-Circle.zip](https://github.com/tazstorekw-Online/taz-addons/raw/main/Taz-Multi-Circle.zip)** (version 3.4)

![Pointers of all classes](taz-pointers.png)

### Why use it

In a big battle, with all effects on and the graphics of the new client, it is hard to judge distance. The circles stay easy to see, so you can move and kite freely and still know who is in range.

**Damage:** see how far your AoE reaches. An enemy inside the circle can be hit, so you know when to strike and when to step closer.

**Tanks:** see your guard range. Keep the damage dealer you guard inside the circle while you both move.

**Healers:** two circles are on by default, 150 ft for single target heals and 100 ft for group heals. If the player you want to heal is outside the group heal circle, hold the group heal and move closer first.

### How to use it

1. **Just play.** The circle of your class appears by itself. For many classes it also follows your mastery.
2. **Look for the arrows.** Every circle has pointers with the distance written inside. They mark the edge: your range ends there.
3. **Type `/myring`** to open the window. Add a second circle, change the look, and turn anything on or off.

### What you see from the start

| Class | Circle |
|---|---|
| Tanks | GUARD LIMIT, 30 ft. Green = the one you guard is in reach, red = too far |
| Healers | Two circles in two colours: GROUP HEAL CIRCLE 100 ft and SINGLE TARGET CIRCLE 150 ft |
| Melee damage | AOE LIMIT, 25 ft: how far the blows reach that need no target |
| Ranged damage | The one of your mastery, see below |
| Magus, Engineer | The circles of your mastery path, and the bonus range of your pet or turret |

### Your mastery decides

| Class | Mastery and circle |
|---|---|
| Squig Herder | Bouncin' 25, Big Shootin' 100, Quick Shootin' 65 ft (80 with the tactic) |
| Shadow Warrior | Assault 25, Scout 100, Skirmisher 65 ft (80 with the tactic) |
| Bright Wizard | Conflagration 25, the others 100 ft |
| Sorceress | Destruction 25, the others 100 ft |
| Healers | Heal paths: two circles. Damage paths: 100 ft spells or 25 ft AoE |

Food, gear, tactics and buffs that raise the range are counted in. The guard circle always stays at 30 ft.

### Make it yours

Type `/myring` in the game: a window with switches for everything.

- three circles of your own at any distance, also around your pet or turret
- the pictures of any class for each circle
- the pointer of any class
- RESTORE DEFAULT puts everything back

![Looks](taz-circles-new.png)

### Install

1. Unpack the zip and put the folder `TazMultiCircle` into `Interface\AddOns` of your game. If you have an older version, delete its folder first.
2. Close the game and start it again, so that it finds the new pictures.
3. Type `/myring`.

### Needs

- **LibSlash** for the commands and the window. Without it you still get the circles of your class.
- **TurretRange**, only for the circle around a pet or turret (Magus, Engineer).

Most ranges come from the ability texts and are not all measured in the game yet. If something looks wrong, tell Taz.
