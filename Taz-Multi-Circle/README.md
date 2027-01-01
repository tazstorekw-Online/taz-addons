[← All addons](../README.md)

# Taz Multi Circle

Draws circles on the ground. They show how far your skills go.

## [⬇ Download Taz-Multi-Circle.zip](https://github.com/tazstorekw-Online/taz-addons/raw/main/Taz-Multi-Circle/Taz-Multi-Circle.zip)

Version 4.1, by Taz

![Circles of the Magus](magus-circles.jpg)

![Magus, Engineer, Bright Wizard, Sorceress, Shadow Warrior, Squig Herder](ranged-dps.jpg)

![Melee DPS](melee-dps.jpg)

![Tanks and healers](tanks-and-healers.jpg)

### Why use it?

In a big fight there are many effects on the screen, also in the new client. It is hard to see how far away a player is. The circle is easy to see. You can move and kite, and you still know who is close enough.

- **DPS:** see how far your AoE goes. Enemy inside the circle = you can hit him.
- **Tank:** see how far your guard goes. Keep your friend inside the circle.
- **Healer:** see how far your heals go. Friend outside the group heal circle = the group heal does not reach him. Move closer first.

### How to use it

1. **Play.** Your circle comes by itself.
2. **Look at the arrows.** The number in the arrow is the distance. Your skill ends at the arrows.
3. **Type `/myring`.** A window opens. There you can change everything.

### New in version 4.1

- **The line does not go away any more.** On hills the camera comes very close to you. Then the line was gone, and only the numbers and pictures were there. Now the line stays.

### New in version 4.0

![Before and now](new-4.0.jpg)

- **Everything is smaller and finer.** Small pictures, thin lines. You see more of the fight. The distance is the same.
- **You want it big again?** Type `/myring big`. Type it again for small.
- **Magus and Engineer: a thin circle around your pet or turret.** It has the colour of the pet. Yellow = you only get the small bonus. Red = no bonus.
- **You want the old pictures around the pet?** Type `/petring line`.

### New in version 3.8

- **New look for all DPS classes.** Thin lines of light, and new pictures for every class.
- **The size is correct now.** The circle stays the same when you turn, ride or move the camera.

### New in version 3.6

- **The size stays the same.** Move the camera or walk in any direction. The circle does not get bigger or smaller.
- **The circle is locked on you.** You are always in the middle. Do you want to move it? Type `/myring`, switch **LOCKED** off, then press **-** or **+**.
- **On a mount** the circle stays on the ground.

### New in version 3.5

- **CHANNEL HEAL circle** for Warrior Priest and Disciple of Khaine. If you have the skill (Martyr's Blessing or Khaine's Refreshment), the circle comes by itself. It is 25 ft. Friends inside get the heal.
- **Make any circle bigger or smaller.** Type `/myring` and press **-** or **+** next to the circle. This works for every class.

### Which circle do I get?

| Class | Circles |
|---|---|
| Tanks | Guard, 30 ft. Green = guard works. Red = too far |
| Healers | Two circles: group heal 100 ft, single target heal 150 ft |
| Warrior Priest, Disciple with the channel heal | Three circles: 100 ft, 150 ft and channel heal 25 ft |
| Melee DPS | AoE, 25 ft |
| Ranged DPS | See the next table |
| Magus, Engineer | 100, 65 or 40 ft, and one more circle for the pet or turret |

Some classes get another circle when they change their mastery (spec):

| Class | Mastery and circle |
|---|---|
| Squig Herder | Bouncin' 25 ft, Big Shootin' 100 ft, Quick Shootin' 65 ft |
| Shadow Warrior | Assault 25 ft, Scout 100 ft, Skirmisher 65 ft |
| Bright Wizard | Conflagration 25 ft, the others 100 ft |
| Sorceress | Destruction 25 ft, the others 100 ft |
| Healers with a DPS mastery | 100 ft for spells or 25 ft for AoE |

Do you have food, gear or tactics that give more range? The circle gets bigger by itself. The guard circle stays at 30 ft.

### What can I change?

Type `/myring`:

| I want to | Do this |
|---|---|
| Turn a circle on or off | Press the ON / OFF button |
| Make a circle bigger or smaller | Press **-** or **+** |
| Add my own circle | Choose the feet, then press ON. You can have three |
| Add a circle around my pet or turret | The same, in the line of the pet |
| Change how it looks | Open the page **Looks** and click a picture |
| Move the circle away from me | Switch **LOCKED** off, then press **-** or **+** |
| Go back to the start | Press **RESTORE DEFAULT** |

### What is in the package?

One folder: `TazMultiCircle`

| Files | How many | What |
|---|---|---|
| .lua | 6 | the addon itself |
| .xml | 2 | its windows |
| .mod | 1 | tells the game about the addon |
| .tga | 254 | pictures |

### Install

1. Close the game.
2. Do you have an old version? Delete the old folder `TazMultiCircle`.
3. Open the zip. Put the folder `TazMultiCircle` into `Interface\AddOns` in your game folder.
4. Start the game. Type `/myring`.

### You also need

- **LibSlash**, so that `/myring` works.
- **TurretRange**, only for the pet or turret circle (Magus and Engineer).

### Something is wrong?

Most distances come from the text of the skills. Not all are tested in the game. Tell Taz your class, your mastery and the number you see.
