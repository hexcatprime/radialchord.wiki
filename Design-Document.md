# Overview

Joystick inputs are received as a 2d vector spanning -1..1. The vector is converted to degrees using trigonometric functions. Degrees range from 0°..360°. Each degree belongs to a "Zone", which is a discrete range defined in the configuration file. The user will move the joystick into a given Zone, which the program will interpret as a selection.

## Chord Joystick

This joystick is responsible for selecting the Chord, or groups of letters (known henceforth as "Notes"). The user selects a Chord before they select a Note to print.

An example menu for a Chord joystick:

| **CHORDS** |
|--|
| Chord_0 |
| Chord_1 |
| Chord_2 |
| Chord_3 |


*The finished project will have a gui preview of which Notes are available in a given Chord*

## Note Joystick

While a Chord is selected on the Chord Joystick, the user has access to its Notes. To select the Note, the user shifts the Note joystick into the Note's representative Zone. No functionality for neutral positions is planned yet. They would hypothetically be accessed by the user manipulating the Note joystick without having a Chord selected.

> [!NOTE] 
>  The intended behavior should allow for dynamic switching between Chords. Notes are prepared when selected, but aren't printed until the user releases the Note joystick.

An example menu for a Note joystick:

| **CHORD_0** |VALUE |
|--|--|
| Note_0 | a | 
| Note_1 | b |
| Note_2 | c |
| Note_3 | d |

In this example the user selected Chord_0 and has access to the notes within. If the user wanted to type the word "bad", they would do the following while pressing the Chord joystick to the 12:00 position (Chord_0):
- push Note joystick (*NJ*) to the 3:00 position
- release *NJ* (b)
- push *NJ* to 12:00
- release *NJ* (a)
- push *NJ* to 9:00
- release *NJ* (d)

## Example Continued

If the user wanted to type "bat" instead of "bad" they would have to change Chords part way through completion of the word, this would involve moving the Chord joystick after printing the letter "a".

*In this hypothetical the letter "t" exists in Chord_1, Note_0*

- push and hold Chord joystick (*CJ*) to 12:00
    - push *NJ* to 3:00
    - release *NJ* (b)
    - push *NJ* to 12:00
    - release *NJ* (a)
- push *CJ* to 3:00 (changes Note table to Chord_1)
    - push *NJ* to 12:00
    - release *NJ* (t)

## Expansion Opportunities

If my genie could just snap this program into existence I would like the following features in a full release:

- Gamepad buttons augment virtual keyboard input (e.g right bumper maps to ctrl and printing an "a" while right bumper is depressed runs "ctrl+a")
- Configurable handedness between Chord/Note joystick
- Configurable offset. Shift the beginning of each Zone. Offset of 45° would put the first Zone's center at 1:30 instead of 12:00
- Configurable Note groupings, especially to find an "ideal" key layout
- Modality, Some keybinding would toggle the keyboard so the user can have one of the joysticks as a virtual mouse.

## Statefulness

There are 8 Chords each with 8 Notes, this wasn't chosen arbitrarily. I think subdividing the circle further would make the input system challenging to use and ruin the ergonomics. But there is still necessity for Chords that have more than 8 notes. This is needed for situations like the number Chord. It would be inelegant to have numbers 0..7 on one Chord, leaving 8 and 9 on another.*How shall we fix this?*

The program must be **stateful**, meaning it has a memory of what it's done previously. The program remembers the Note joystick's last position and prepares the corresponding Note. It awaits a trigger before printing, the Note joystick returning to [0,0]. The same principle is applied to the Zone selection process. It may be possible to cram an infinite amount of Chords and Notes into this input method, but only 8 would be visible at any given time. 

Upon passing the 8th Zone in the radial menu, it could spiral out to show the user the next 8 Zones. The user could choose from there or return to the preceding 8 Zones by pushing the joystick counterclockwise and descending through the Zones. This is predicated on the program knowing the user selected an 8th Zone and just moved back into the 1st Zone. Some logic in here would override that process and show the user the next Zones. Proficient users could even reach these higher Layers quickly by first pushing the joystick counterclockwise to the last Zone and then pushing it back to the threshold where the next Layer would appear.

For the sake of completeness it may be necessary to implement some kind of soft-return or soft-cancel feature. The user may not want to print a selected key and releasing the Note joystick triggers a dead man's switch of sort.