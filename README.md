# VOLUTA PHerc. 332: version 1.1, 62 turns with ink, 15 to 16% of the papyrus still missing

[![Strip](figures/strip.jpg)](https://andreashad04.github.io/voluta-pherc0332/)
*Violet lies over a hole, yellow is stretched, orange may have the wrong number, at red a turn steps across the layers. Under white there's no papyrus.*

**[Open the strip in your browser](https://andreashad04.github.io/voluta-pherc0332/)** or [roll it open](https://andreashad04.github.io/voluta-pherc0332/unroll/).

I unrolled Scroll 3 from the public 2.4 µm scan (volume 20251211183505, places are z, y, x in its voxels). I unrolled it with two public models, winding model v3 by Sean Johnson and the team for the sheets and [Studio](https://huggingface.co/paranke/vesuvius-studio-multiscroll-cpt-20261023) by Priyank Aranke for the ink. It's 62 turns with 1,616 cm² (1,562 by full squares). Side by side they're 2.4 m long.

15 to 16% of the papyrus is on none of my turns (none within 77 µm). With a stricter limit of 50 µm it's 28 to 29%. In many places a turn jumps to the sheet next to it, so look at the scan first.

## New since 1.0

- I moved every point onto the fibres that run around the scroll, 23 µm in the middle. By the public fibre test 59.8% of the length of 303 traced fibres now keeps its number within a quarter turn, it was 50.1%. More points and marks in place of cuts alone give 57.6%.
- Below the tear at plane 28,000 turns 1 to 11 and a part of turn 12 had a number one too low. That's mended.
- Doubtful places stay in and are marked.
- I read the ink again on the new surface. The [release page](https://github.com/AndreasHad04/voluta-pherc0332/releases/latest) has it at 9.6 µm a pixel, and all turns with a point every 32 voxels.

## Use a turn

Each turn is a folder in `turns/`, as tifxyz for VC3D with a point every 64 voxels. `mark.tif` says which points I don't trust. 1: papyrus is near, 2: over a hole, 3: stretched, 4: the number may be wrong, 5: a step across the layers, 6: no papyrus under it. Mark 1 has 75% of the area and a zip of its own.

`python locate.py turns my_segment` tells on which turns your segment lies.

![Plane](figures/plane.jpg)
*One plane of the scan, on the right with my turns.*

## How good is it?

- **In 20 random windows.** Checked line by line, twice. On 292 cm of line there are 41 places where a turn jumps to another sheet or cuts a fold short, 9 of them without a mark. That's one every 7 cm or so. The true number is a good deal higher: 3 of 18 random places that I hadn't called were faults too. With mark 1 alone it's 9 on 219 cm.
- **Turn numbers from 44 outwards are too low**, on 674 of the 1,616 cm². The team has numbered 194 of its traced fibres here. Up to turn 42 83 to 84% of their points have the same number as my turn, and 99% are at most one off. On turns 44 to 62 it's only 3%. Add 1 on turns 44 to 46, 2 on 47 to 53 and 3 on 54 to 62, then it's about two thirds, and 97% are at most one off. Only a part of it has mark 4. [`number_to_add.csv`](number_to_add.csv) has every turn.
- **Numbers at the high planes.** Above plane 30,500 turns 35 to 43 mostly have a number that's too low, by one in the middle. All of that is marked, most of it with 4.
- **Two turns on one sheet.** 7.3% of the points have the next turn nearer than 48 µm, before it was 4.7%.
- **Pieces.** Turns 58 to 62 are only pieces, turns 48 to 57 have a gap near the lower edge.
- **The ink** comes from a model, and no papyrologist has looked at it. On turns 28 to 30 and 49 it draws dark dashes along the fibres that don't look like writing. 19 fields are only dark, without letters (`ink_dark_fields.csv`).

## More

- [METHOD.md](https://github.com/AndreasHad04/voluta/blob/main/METHOD.md) says how it's made, [NOTES.md](NOTES.md) has every measurement and file.
- Others on this scroll: [max-public](https://github.com/SuperOptimizer/max-public) by Forrest, [Reader V5](https://github.com/DomRusso2/reader-v5) by KLAVIS, [scrollturns](https://github.com/NikhilGogu/scrollturns), [sheetwalk](https://github.com/musicowololo-source/sheetwalk), [scrollread](https://github.com/phantom755/scrollread). Thanks to them and the team.

Scripts are MIT, everything else is CC BY-NC 4.0 like the scans it comes from. The program follows in January 2027.
