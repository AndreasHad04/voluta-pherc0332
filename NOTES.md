# Notes on VOLUTA PHerc. 332, version 1.1: how it was made and what I measured

**This isn't a finished scroll.** 15 to 16 % of the papyrus is on none of the turns, that means none within 77 um. Within 50 um it's 28 to 29 %. In places a turn jumps onto the neighbouring sheet.
4.0 % of the surface runs over holes where no sheet was found, 0.8 % is stretched, on 16 % the number of the turn is in doubt, 2.3 % has the mark for a step across the layers and 1.9 % the mark for no papyrus.
All of that is marked node by node. Look at the spot in the scan before you build on it.

The [README](README.md) is the short version, [METHOD.md](https://github.com/AndreasHad04/voluta/blob/main/METHOD.md) says how my scrolls are made. This is the long one.

[![The unrolled strip of PHerc. 332, doubtful places in colour](figures/strip.jpg)](https://andreashad04.github.io/voluta-pherc0332/)

*The whole strip in 4 rows, 2.4 m from the outermost turn (top left) to the core (bottom right), with the numbers of the turns. Below, the framed piece from near, 3.9 cm wide.
In colour what this set doubts itself: violet lies over a hole, yellow is stretched, orange is where the number is in doubt, red is where the surface steps across the layers, and under white there's no papyrus. A place without colour can be wrong too. The dark strokes are the output of an ink model. Of turns 58 to 62 only pieces are left, and from turn 48 to 57 a gap comes back near the lower edge. On turns 28 to 30 and on turn 49 the ink model also lays dark dashes along the fibres that do not look like writing.*

The strip in the browser: <https://andreashad04.github.io/voluta-pherc0332/>

## What changed since 1.0

| | 1.0 | 1.1 |
|---|---|---|
| where the surface lies | the inner side of the sheet | the layer of the fibres that run around the scroll |
| numbers below the tear at plane 28,000 | turns 1 to 11 and a part of turn 12 one too low | mended |
| doubtful places | 40.9 cm2 of jumps were cut out | marked with 5 and 6, 12.3 cm2 cut out |
| places where the scan holds nothing | in the set | 8.6 cm2 are out |
| on the wall of the case | 11.4 cm2 were out | 3.2 cm2 more are out |
| points | every 64 voxels | the same, and every 32 voxels in `PHerc0332_turns_fine.zip` |
| ink | read on the old surface | read again on the new one |

## Every point moved

Fibres that the team traced by hand run on the outer side of the sheet, seen from the core. My surface of 1.0 lay on the inner side, and that is one reason why traced fibres and turns did not agree within a quarter turn. The winding model doesn't know the difference, it finds the sheet and not a side of it.

I trained a small net on hand traced fibres of two other scrolls, Paris 4 and PHerc. MANB. No fibre of PHerc. 332 went into it. It gets the scan in a band around the surface and says at which depth the layer of the round fibres lies. One path along every row of a turn follows what it says, and every point went there along its normal.
Where only one next turn is in reach the surface is laid a little off that layer, towards the empty side. In the middle the points moved by 23 um (5 to 44 um for 80 % of them), 89 % of them outwards. The second layers moved the same way, without that last rule.

By the public test on 303 hand traced fibres of this scroll (the program spiral-fit-repair by Abd Elilah Tauil, unchanged): how much of their length has a turn on both sides, and how much of it keeps one number to within a tenth, a quarter, a half or one turn.

| set | has turns | a tenth | a quarter | a half | one turn |
|---|---|---|---|---|---|
| 1.0, a node every 64 voxels | 81.8 % | 24.6 % | 50.1 % | 68.3 % | 77.7 % |
| the same turns not moved, a node every 32, nothing cut out | 90.0 % | 29.3 % | 57.6 % | 74.6 % | 84.4 % |
| moved to the other side by the simple rule, without the net | 92.9 % | 27.9 % | 57.3 % | 76.4 % | 86.9 % |
| moved with the net | 92.7 % | 33.7 % | 60.4 % | 76.0 % | 86.6 % |
| **1.1**, a node every 32 voxels (`PHerc0332_turns_fine.zip`) | 89.7 % | 33.5 % | 59.8 % | 74.9 % | 84.7 % |
| 1.1, a node every 64 voxels (`turns/`) | 84.7 % | 28.6 % | 55.2 % | 71.2 % | 80.3 % |

So the larger part of the gain comes from more points and from marks in place of cuts. The net is what brings it nearer than a quarter turn. For a half and for one turn the simple rule does the same without any net. The last step loses a little again: what lay on the case and on empty places is out, the jumps are cut, and what lies double beside turns 12 and 13 is in `second_layers` now.

These fibres did not go into the net, but they helped on the way. They showed that the surface has to lean at empty places, and with them I chose which nodes went back to their old place and how high the tear lies. So this is no blind test.

**Two turns on one sheet.** The move has a price. 4.7 % of the points had the next turn nearer than 48 um before it, now it's 7.3 %. A sheet with its gap is about 100 um thick, so many of these lie on one sheet with their neighbour. 66,477 points went back to their old place, where the two turns stood nearer than 24 um. When all of them went back the fibre test got worse, so the rest stays. Most of it are single points between good ones. Places where at least half of the points around stand too near have mark 4.

## The numbers below the tear

The scroll is torn at about plane 28,000. Below it a glued joint was not counted, so turns 1 to 11 had a number that was one too low there, and so did the part of turn 12 behind the joint. They have their right numbers now, and every turn is one folder again: the piece above the tear and the piece below it, with two empty rows between them.
Two layers lie double beside the joint. They keep the numbers 12 and 13 and are in `second_layers` (`PHerc0332_t012b` and `t013b`). Of the turn before the innermost one hardly any papyrus is left below the tear, so turn 1 has only the piece above it.

Of the traced fibres that change by this, the placed length that keeps its number within a quarter turn went from 64.9 to 69.0 %. I moved the border 750 planes higher than my table had it, because fibres that run around at planes 27,050 to 27,630 keep one number only then. All of turns 1 to 13 at planes 26,900 to 28,200 has mark 4, and so has a strip beside the joint.

**Where numbers are wrong.** The team has given 24,452 points on 194 traced fibres the number of their winding, counted through the whole scroll ([anchors](https://dl.ash2txt.org/datasets/spiral_datasets/PHerc0332/20251211183505/anchors/)). 98.5% of them have one of my turns within 144 µm, the middle distance is 17 µm. I took the nearest turn and compared the numbers, with one constant for the whole scroll because the two counts begin at different places.

Below plane 30,500, turns 1 to 42 have the same number at 84% of 13,441 points and are at most one off at 99%. Further out my count loses a turn at 44, a second one at 47 and a third one at 54. On turns 44 to 62 3% of 9,682 points (110 fibres, all planes) have the same number. With 1, 2 and 3 added it's 66%, and 97% are at most one off. A second program, with the plain nearest point and the number from the angle, has 84%, 3% and 67%. `number_to_add.csv` has it turn by turn, below plane 30,500. [TurnLinks](https://github.com/marttibot/turnlinks) had measured it before me. I looked at two places in the scan (planes 14,937 and 15,185, turns 41 to 43), and at both there's a sheet between two of my turns with none of mine on it.

Above plane 30,500 turns 35 to 43 mostly have a number that's too low, by one in the middle. The traced fibres don't show the border at every angle, so I didn't change the numbers there. That part has 20 cm², all of it is marked, 79% with 4. Of the 674 cm² on turns 44 to 62 only 122 have it, so `PHerc0332_turns_sure.zip` has these numbers too.

## The marks

| mark | what it says | share of the area |
|---|---|---|
| 1 | papyrus is near | 75 % |
| 2 | runs on over a hole, both sides of it have this number | 4.0 % |
| 3 | stretched more than 1.5 times, or an edge of its square is longer than 0.6 mm | 0.8 % |
| 4 | the number is in doubt: the winding model contradicts it, it lies beside a jump or in one of the zones above, half of the points around stand nearer than 48 um to the next turn since the move, or the surface slants across the layers | 16 % |
| 5 | a step across the layers was found here on the old surface | 2.3 % |
| 6 | the scan shows no papyrus here, the surface runs through air | 1.9 % |

What went out: 8.6 cm2 where the public scan holds nothing at all, 14.6 cm2 on the wall of the case, 12.3 cm2 at places where the new surface goes 10 voxels or more across the layers of the scan from one node to the next. No two neighbours in the grid lie more than 8 grid steps (1.2 mm) apart in the scan.
2.1 cm2 that 1.0 had won back at turned normals are in this set too, moved with the papyrus around them.

## How it was made

1. **Winding phase.** The public winding surface model v3 runs on the whole scan at 9.6 um in tiles of 192 voxels, one every 96. In every tile its phase is a whole number on each sheet, but each tile starts counting anywhere.
2. **One number for every sheet.** All steps from sheet to sheet that the tiles see are solved together for the whole scroll. A number that no sheet carries costs something, and so does moving a point away from the first count.
3. **Laying flat.** The points of one turn are laid into the plane as rigidly as possible, then every node is set onto its own sheet again. Where two layers carry one number (folds, crushed places) the smaller one goes into `second_layers`.
4. **The move**, the numbers and the marks as told above.
5. **Ink.** The public Studio ink model reads the layers around every turn, with the same settings as in 1.0. I took out thin rings and lines that it draws at specks where the scan has no data, nothing else was edited. The pictures have it at 38 um a pixel, `PHerc0332_ink.zip` in the release has it as it was read, at 9.6 um a pixel.

What goes in besides the scan are the winding model, the centre line of the scroll, set by hand, that the Vesuvius Challenge publishes, and the traced fibres of the two other scrolls. The code follows under MIT in January 2027.

## What came out

62 flat meshes, one a turn, 1,616 cm2 over 7.4 cm of the height (planes 2,749 to 33,575 of the 2.399 um scan). Every grid point counts there for a square of 0.15 mm. When only squares with all four corners count it is 1,562 cm2. Side by side they are a strip of 2.4 m. Where the torn edges of two neighbours overlap (0.2 % of the area) the strip shows one of them, the single pictures show both.

![A plane of the scan with the turns drawn in](figures/plane.jpg)

*Plane 18,026 of the scan, left as it is, right with the turns drawn in (blue and green in turn, marked places in the colours of the first picture). Below, the framed 5.4 mm, there the turns are thin dots so that the scan under them stays visible. The piece was not picked: it lies halfway out, right of the centre, on the plane in the middle of the scroll.*

- **What is missing.** 15 to 16 % of the papyrus has no turn within 77 um. Those are two samples: 16.3 % on 16 planes over the height, 15.3 % on 16 planes between them. Papyrus is every voxel above the Otsu level of the scan, without what holds the scroll and without the outermost 0.15 mm of the masked scan, because the wall of the case lies there.
- **The rule matters.** A missed sheet that touches one of mine counts as found within 77 um. The stricter rule sees more of them, and it also counts places where my surface lies at the edge of its sheet:

| papyrus without a turn within | 38 um | 50 um | 60 um | 77 um |
|---|---|---|---|---|
| 1.0, first sample | 45.3 % | 29.6 % | 23.5 % | 16.1 % |
| 1.0, second sample | 44.2 % | 28.3 % | 22.4 % | 15.1 % |
| 1.1, first sample | 42.5 % | 29.1 % | 23.7 % | 16.3 % |
| 1.1, second sample | 41.4 % | 27.9 % | 22.5 % | 15.3 % |

- **The numbers of the turns** grow outwards by one and start at 1. They are names and not a count from the centre, the first one is only the innermost sheet I found.
- **Ink.** The ink comes from a model. It is not a reading, it also marks some fibres and cracks, and no papyrologist has looked at it.

## How I measured

**Lines traced by the team.** The Vesuvius Challenge has 51 lines that were traced by hand on slices of this scroll, each on one sheet over several rounds. None of them went into this unrolling.
A line has to keep one number once the rounds it makes are counted off. 83.6 % of their 152,139 points have the surface of the right turn within 38 um (in 1.0 it was 81.4 %), 87.6 % have some surface
there. With the lines turned by a quarter round the centre, as a control, the right turn is there for 3.3 %. The lines lie between planes 7,494 and 17,670, the rest of the height has no such test.

**Dark fields.** In 19 fields the ink is dark all over, more than half of a circle of 5 mm. Together that's 7.6 cm2, 0.5 % of the area, and I can hardly make out a letter there. `ink_dark_fields.csv` lists them. Leave them out if you train on the ink.

**The team's ink model for the full scan.** I also read 7 windows of 5.8 mm, where the ink is strong, with [ink_canonical_2um](https://huggingface.co/scrollprize/ink_canonical_2um) on the 2.4 um scan. Its ink has a correlation of 0.47 with the ink here, and 0.46 with KALAMOS S, a third public net. These two have 0.76 with each other. The papyrus is brighter here than in the scan of PHerc. 1667, where I use that model (grey value 137 against 117, the gaps between the sheets are the same), but shifting the grey values to those of 1667 changed little (0.47 in place of 0.46 over both). I don't know the cause yet, so this version keeps the ink at 9.6 um.

**The ink on the old and the new surface.** The points moved by a part of the thickness of a sheet, so the model sees other layers. On 2728 windows of 5 x 5 mm the two maps have a correlation of 0.86, with one of them moved by 5 mm it's 0.04. 65 % of the strongest 2 % are the same. The strongest strokes stand 73 grey levels above their surroundings, on the old surface it was 73, and 3.4 % of the area is over the middle of the scale, before 3.5 %.

**Random windows.** The seed (2812332) was written down first, then 20 windows of 5 x 5 mm were drawn at random on the turns of this version. Every line in them was followed from edge to edge, 684 lines with 292 cm. It took two separate passes, and the second one didn't get the list of the first. Together they called 44 places.
These were mixed with 18 random places that neither pass had named and 12 jumps made on purpose. Two fresh passes judged all 74, across the scroll and along it, and weren't told which was which. A fault is a place that at least one of these two calls one.

| | |
|---|---|
| line followed | 292 cm |
| jumps onto a neighbouring sheet | 30 |
| folds cut short | 11 |
| called a fault by both of the fresh passes | 35 of the 41 |
| without a mark | 9 |
| runs beside the papyrus, measured on the scan | 260 |
| line in these runs | 13.4 cm |

38 of the 44 called places are faults, 1 is a line that changes to the other side of its own sheet, and 5 are fine. All 12 jumps made on purpose were seen, by both. At 55 more places the first two passes couldn't tell, those aren't counted.

**It's more than that.** 4 pairs of these places lie less than .3 mm apart on one turn, one from each pass, and show the same fault. So the passes found 34 different ones. The first had 17 of them on its list and the second 28, 12 are on both. That means the first missed 16 and the second 5. (1 more came to the second pass through a search program.) If each misses by chance that makes 17 x 28 / 12, about 40 jumps and cut folds on these lines, 34 to 51 in nine of ten cases.
That's too low. 3 of the 18 random places turned out to be faults too, and both fresh passes say so. They were drawn from 1,762 places that the first round had listed for a closer look and then let go, so both rounds miss the same kind of place. 18 places are too few for a number. If their share held for all the others it would be about 230 faults more, and anything from 70 to 520 fits. So take what's in the table as the least there is.

**What that means when you use a turn.** The marks catch 32 of the 41. On mark 1 alone (`PHerc0332_turns_sure.zip`) it's 9 on 219 cm of line, one every 24 cm, on the marked rest 32 on 73 cm. But 2 of the 3 random ones carry no mark either. So mark 1 is the better part and not a clean one. On all marks together that's one every 7 cm or so, at least, so a long piece of a turn is hardly ever one sheet. Look at the scan at every spot you build on.

For 1.0 the same kind of count found 57 jumps and cut folds on 252 cm, and with the missed ones I expected about 110 (80 to 240). Those were other windows and other passes, so the smaller number doesn't say that 1.1 jumps less.
`by_lot.csv` has every place with its coordinates in the scan and how it was found, `windows.csv` the windows.

**Creases.** The mesh can close over a fold: two rows that are neighbours in the picture lie further apart in the scan than they look. `creases.csv` has 166 such places with 21.5 cm2 of papyrus in them, and 25 where the picture is drawn too wide (2.1 cm2).

**Pictures on their meshes.** I compared every picture with the scan read at the nodes of its mesh. The correlation is 0.69 in the middle and 0.39 at the lowest, and none fits better anywhere else.

## What did not work

- **All places back where two turns meet.** That took the fibre test from 60.4 to 59.9 % within a quarter turn, so only the nearest ones went back.
- **Sharp numbers at the high planes.** The fibres say that the numbers of two groups of turns are off there, but the border can't be told at every angle.
- **Staying off the case.** The wall of the case touches the scroll almost all the way round, and the outermost turns had run onto it. It is smooth and has no fibres. Small bits can be left.
- **Cutting every jump.** The cut wants a way of 10 voxels across the layers. Softer steps get past it, and so do sharp folds that a turn cuts off in a straight line.
- **The outermost turns.** From turn 58 on only pieces hold together.

## What you can do with it

- **Look around.** The [page](https://andreashad04.github.io/voluta-pherc0332/) goes from the whole strip down to single fibres. Lay the second layers over it, switch the doubtful places on, click a spot to get its turn, its place in the scan and a link to that view, or type a scan coordinate and land on the sheet there. The [second page](https://andreashad04.github.io/voluta-pherc0332/unroll/) opens the closed scroll with a slider, turn by turn.
- **Open the turns in VC3D.** Open the volume as a project, then File, Stores, Import from Folder, and pick `turns`. Every folder in it is a plain tifxyz on the 2.399 um volume 20251211183505, in full resolution coordinates. `mark.tif` beside it says for every node what stands behind it.
- **Find out where your own segment lies.** `python locate.py turns my_segment` lists the turns it lies on, so you see if it changes sheet on the way. `python locate.py turns 18237 5063 8456` does the same for one point.

To read the ink yourself: the folders have the usual orientation of a segment, so in `vc_render_tifxyz` the layers run away from the core and with `--flip-normals` towards the reader. With [KALAMOS](https://github.com/AndreasHad04/kalamos) it's one line, `python -m kalamos turns/PHerc0332_t027 SCAN.zarr/2 ink.tif --shrink 4 --net S`.

The [release](https://github.com/AndreasHad04/voluta-pherc0332/releases/latest) has the turns, the turns with just the points of mark 1 for programs that don't read `mark.tif`, the second layers, and everything with a node every 32 voxels.

## Other sets of this scroll

- Forrest unrolled the whole scroll with [max-public](https://github.com/SuperOptimizer/max-public) and showed ink maps of it. The result lies on the data server of the Vesuvius Challenge (`max-unroll-20261224`).
- KLAVIS shows rows of writing on turns 31 and 30 of that unrolling in the README of [Reader V5](https://github.com/DomRusso2/reader-v5), since 22 December.
- [scrollturns](https://github.com/NikhilGogu/scrollturns) by NikhilGogu and [sheetwalk](https://github.com/musicowololo-source/sheetwalk) by musicowololo-source have sets of the whole scroll too, [scrollread](https://github.com/phantom755/scrollread) by phantom755 reads the ink of many scrolls.
- The Vesuvius Challenge has published two wraps of it.

Thank you all. Your public code and pictures helped me to see where mine goes wrong.

## Files

| path | content |
|---|---|
| `turns/PHerc0332_t001` to `t062` | one tifxyz a turn, a node every 64 voxels of the 2.399 um scan, and `mark.tif` |
| `second_layers/` | 85 smaller pieces (47 cm2) where a second layer carries the number of a turn. On the page they lie about 0.9 mm beside their place |
| `pictures/` | every turn and second layer as a picture, 38 um a pixel, papyrus with the ink over it. Row r, column c of the mesh is pixel (4c, 4r) |
| `ink/` | the ink map alone, same size |
| `turns.csv` | area, first and last plane, marks and second layers of every turn |
| `known_places.csv` | the 41 faults of the random windows, and the zones where the numbers are in doubt with one place on every turn. Turn, place in the scan, how far it lies from that turn in mm, what is wrong, how it was found |
| `by_lot.csv`, `windows.csv` | the faults of the random windows with their marks, and the windows: plane, edges, faults |
| `ink_places.csv` | where the ink model marks the most, with the place in the scan |
| `ink_dark_fields.csv` | fields where the ink is dark all over, with place, size and the dark share |
| `creases.csv` | places where a crease of the papyrus is closed in the mesh or drawn too wide |
| `locate.py`, `centre.csv` | which turns a point or a segment lies on, and the centre line it uses |

All sheets lie upright (high z is the bottom of the scroll) and are seen from the inner side.

## Licence and credits

Scripts: MIT. Meshes and pictures: CC BY-NC 4.0, because they come from the scans of the Vesuvius Challenge.
Scan, centre line, hand traced lines and fibres: Vesuvius Challenge and EduceLab. Winding surface model v3: Sean Johnson and the Vesuvius Challenge team. Ink model: Priyank Aranke (Studio). The page uses OpenSeadragon.

This work was supported by computing time awarded on the Aphroditi infrastructure of the High Performance Computing and AI Facility of The Cyprus Institute under project ID 423. Computational resources were provided by the High Performance Computing facility of the University of Cyprus (UCY HPC), https://hpc.ucy.ac.cy.
