[← All addons](../README.md)

# Taz Mouse

Shows where your mouse is in a big fight.

## [⬇ Download Taz-Mouse.zip](https://github.com/tazstorekw-Online/taz-addons/raw/main/Taz-Mouse/Taz-Mouse.zip)

Version 2.2, by Taz

![Looks 1 to 4](taz-mouse.jpg)

### What does it do?

In a big fight there are many effects on the screen. It is easy to lose the mouse. This addon puts a bright line around it.

- **The line goes with your mouse.** It is always there. The arrow of the game changes to a sword, a hand or a bag? The line changes too.
- **It keeps its size.** You want it to grow when you move the mouse fast? Type `/tazmouse grow`. Type it again and it stops.
- **Clicks work as before.** The addon only shows, it does not catch your click.
- **You want another look?** There are ten. Type `/tazmouse next`.

### New in version 2.2

- **The outline does not grow any more.** It stays on the mouse and goes with it. `/tazmouse grow` switches the growing on or off, for every look.

### New in version 2.1

- **The outline comes by itself.** It is look 5. Did you choose another look before? Then your look stays.

### New in version 2.0

- **Outline.** A bright line around the mouse arrow of the game.
- **Five more new looks:** spinning ring, corners, star, comet and waves.
- **Three new colours:** orange, red and purple.

![The new looks: outline, spinning ring, corners, star, comet, waves](new-2.0.jpg)

The game does not tell an addon which arrow it shows. The addon looks at what is under your mouse. So the outline can sometimes have the wrong shape.

### Commands

| Type this | What it does |
|---|---|
| `/tazmouse` | Mark on or off |
| `/tazmouse 1` | Ring, and a big ring that closes in |
| `/tazmouse 2` | Four blades that point to the mouse |
| `/tazmouse 3` | Ring with a trail behind it |
| `/tazmouse 4` | Ring with long lines over the screen |
| `/tazmouse 5` | Outline of the mouse arrow. This is the look you have at the start |
| `/tazmouse 6` | Spinning ring |
| `/tazmouse 7` | Four corners |
| `/tazmouse 8` | Star |
| `/tazmouse 9` | Comet |
| `/tazmouse 10` | Waves |
| `/tazmouse next` | The next look |
| `/tazmouse outline` | The outline together with any other look |
| `/tazmouse grow` | It grows when you move fast, on or off |
| `/tazmouse yellow` | The colour. You can also use white, blue, pink, green, orange, red or purple |
| `/tazmouse size 56` | How big, from 30 to 140 |
| `/tazmouse fight` | Only in a fight, or always |

### What is in the package?

One folder: `TazMouse`

| Files | How many | What |
|---|---|---|
| .lua | 2 | the addon itself |
| .mod | 1 | tells the game about the addon |
| .xml | 1 | its windows |
| .tga | 12 | pictures |

### Install

1. Close the game.
2. Do you have an old version? Delete the old folder `TazMouse`.
3. Open the zip. Put the folder `TazMouse` into `Interface\AddOns` in your game folder.
4. Start the game. Type `/tazmouse help` to see all commands.

### You also need

- **LibSlash**, for the commands. Without it the addon works, but you cannot change it.

### Something is wrong?

Version 2.2 is new. Tell Taz if something is wrong. Is the outline wrong? Tell him what was under your mouse.
