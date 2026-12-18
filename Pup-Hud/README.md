# Pup-Hud for Ashita v4 (Debuff Fix)

Download: [Pup-Hud-ashita-v4.zip](../Pup-Hud-ashita-v4.zip)

This package includes the Pup-Hud addon for Ashita v4 with **working pet debuff icons**. It is the same HUD as [Pup-Hud for Windower](https://github.com/aragan/my-addons/tree/main/Pup-Hud).

![Pup-Hud](images/preview.jpg)

New in 1.1: the Overdrive look, its timer bar, and the pictures of the automaton's head and frame.

![Overdrive](images/overdrive.png)

## It displays
- Your automaton's HP, MP and TP bars, with the numbers on them
- TP per second (the average of the last 10 seconds)
- The automaton's last action, and its distance from you
- Its head and frame in short (ve/ss), with your Automat. Oil count
- Debuff icons on the automaton, with their timers, under the bars
- While Overdrive is up: gold words, bright edges, and a bar that counts down its time left
- A small picture of the automaton's head and frame, over the TP bar

## Commands
`/phud`, `/ph` and `/puphud` all work.

- `/phud test on|off|toggle|<count>` - shows sample bars and debuff icons without an automaton
- `/phud test overdrive` - shows the Overdrive look without an automaton
- `/phud icon both|head|frame|off` - picks which picture shows over the TP bar
- `/phud mode info on|off|toggle` - prints the head, the frame and their maneuver influence when you call the automaton
- `/phud info up|down` - moves the info text up or down
- `/phud pos <x> <y>` - puts the HUD at a place on the screen

## Moving the HUD
Call your automaton (or type `/phud test on`), then hold Shift and drag the text line (name and HP) with the mouse; the bars follow it.

## Install
Copy the folder `pup-hud` from the zip into:
`Ashita-v4/addons/`

Then in-game:
`/addon load pup-hud`

To have it every time, add that line to your script in `Ashita-v4/scripts/`.

## Debuff icons
The icons are in:
`Ashita-v4/addons/pup-hud/images/icons/`

Each file is the number of the effect with three digits (example: `002.png`). Replace any of them with your own 32 x 32 picture.

## Settings
Saved for each character in:
`Ashita-v4/config/addons/pup-hud/`

## Credits
The durations of the debuffs in `data/` come from TargetBar by dsw.
