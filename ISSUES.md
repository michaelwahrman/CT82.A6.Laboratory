# CT82.A6.Laboratory — open issues and questions

© 2026 Michael Wahrman. All rights reserved. Updated 2026-12-02.

While any of these are open, `index.html` shows a notice linking here.

## Questions waiting for Michael

Carried over from A1 (still open):

| # | Question | What was done meanwhile |
|---|---|---|
| Q1 | **A1 item 5 is cut off:** "There is a central tesla coil that dominates perhaps a third of the screen and when it operates …" — what happens when it operates? | It throws lightning to the floor, walls, trusses, the ball, and the ladders. |
| Q2 | **Project label:** is this **F** (fantasy / art)? | Assumed F. |
| Q3 | (how much colour) | Closed in A5: plasma colour removed (item 28); the picture is fully monochrome. |
| Q4 | **Sound?** | No sound. |
| Q5 | (scientist detail) | Closed in A4: the scientist is removed. |

Carried over from A2:

| # | Question | What was done meanwhile |
|---|---|---|
| Q6 | **Ladders:** OK that the two big ladders stand beside the coil (not on its front), and that the "shadow ladder" is a second identical ladder 16 m behind the first? | Built that way; bolts cross from the first ladder's horn to the second's. |
| Q7 | (A2's sign question) | Closed in A4: signs removed. |
| Q8 | **Ride car:** should we see a car (front edge, seat, a handrail) or is camera-only right? | Camera only. |
| Q9 | **Ride speed and length:** about 75 s a ride at the default speed (1.8 m/s; slider 0.4–3.5 m/s). Is the route right — in through the front wall, out through the back? | As described. |

Carried over from A3:

| # | Question | What was done meanwhile |
|---|---|---|
| Q10 | (sign wording and lettering) | Closed in A4: signs removed. |
| Q11 | **"Overload enabled by default":** is "the show throws it straight after COIL and keeps it on until the shut-down" what you meant? Or should OVERLOAD come on whenever COIL does, even when you work the switches yourself? | The show way only (still open). |

New in A5:

| # | Question | What was done meanwhile |
|---|---|---|
| Q12 | **Item 26 "Remove half the lighting":** did you mean the **lights** (lamps), or was it a typo for **lightning**, like item 22? | Read as lights: light sources 16 → 9 (hanging lamps 10 → 5, strike and panel glow lights removed). The lightning is as A4 (already half of A3). |
| Q13 | **What goes with the grain and the smoke?** The grain slider also drove the film's weave and flicker, and the window sun shafts are beams through the smoke. Remove those too? | Kept: weave and flicker at the old default strength, shafts at the old default brightness, no controls for them. |

New in A6:

| # | Question | What was done meanwhile |
|---|---|---|
| Q14 | **Coil off (item 30):** should the **Coil** button and the C key go too, so it can't be turned on at all? | Kept: the show never turns it on, but you can by hand. |
| Q15 | **Panel signage (item 32):** do the meter's scale numbers (0–100) count as signage? | Kept the numbers and ticks; removed the meter's name and every plate. |
| Q16 | **Which quarter of the panel (item 31)?** | Kept the left quarter (MAIN switch, kilovolts meter, the ladder lamp column). |

## Known issues

| # | Issue |
|---|---|
| I1 | **24 fps not seen on a real screen.** A5 caps drawing at 24 fps and shows the achieved rate in the control column. The cap was checked in a simulation (24.1 fps at 60–165 Hz), but the browser pane was hidden and drew only about 1–8 frames a second, so the readout showed that. If a machine can't reach 24, the readout will show less. |
| I2 | **Not tried:** a movie end to end (now at 24 fps), MIDI with a device, phones, Firefox, Safari, clicking panel switches/knobs with a real mouse, the whole ride watched in real time. |
| I3 | **Licence of the concept images is unknown** (`reference/concept_lab_*.webp`); used by eye only. See LICENSES.md. |
| I4 | Light shafts pass through the floor without a bright edge (from A1). |
| I5 | (scientist passing through switch handles) | Closed in A4: the scientist is removed. |
| I6 | The ride camera passes through nothing solid, but nothing stops it either: if the track were moved, the camera could go through a wall. The track has no buffers or ends shown; it simply fades to black in each corridor. |
| I7 | (sign font) | Closed in A4: signs removed. |
| I8 | With half the lamps (Q12) the corridors are very dark: the entry corridor picture is mostly black near the corner. Not changed, as nothing beyond item 26 was asked. |
| I9 | The panel's lamp logic still runs for the removed lamps and meters (nothing is drawn for them). It has no visible effect. |
