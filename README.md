# VOLUTA PHerc. 332: an automatic unrolling, 62 turns with ink, first pass

**This is a first automatic pass, not a finished scroll.** 15 % of the papyrus is on none of the turns (14 % when the smaller
second layers count too). In places a turn jumps onto the neighbouring sheet, 5.1 % of the surface runs over holes where
no sheet was found, 1.2 % is stretched, and on 9.3 % the number of the turn is in doubt. The last three are marked,
node by node. Look at the spot in the scan before you build on it.

In 20 windows drawn by lot a turn leaves its sheet or cuts a fold short 57 times on 252 cm of line, and 24 of the 57 places carry no mark. The list is far from complete: after a later search I expect about 110 such places on these lines (80 to 240), one every 2 cm or so.

![Turn 31 of PHerc. 332, left the papyrus in the scan, right the same place with the output of the ink model](figures/rows.jpg)

*Turn 31, 3.5 cm of it from the upper edge down: left the papyrus as the scan shows it, right the same place with what the ink model sees. It is the output of a model, not a reading, and nobody has edited it. White spots are holes in the turn, and 5 in 100 places of this piece carry a doubt mark. KLAVIS and Forrest have shown rows of writing of this scroll before.*

[![The unrolled strip of PHerc. 332, doubtful places in colour](figures/strip.jpg)](https://andreashad04.github.io/voluta-pherc0332/)

*The whole strip in 4 rows, 2.4 m from the outermost turn (top left) to the core (bottom right), with the numbers of the turns.
Below, the framed piece from near, 3.9 cm wide. In colour what this set doubts itself: violet lies over a hole, yellow is stretched, orange is
where the number is in doubt. A place without colour can be wrong too. The dark strokes are the output of an ink model. Of turns 58 to 62 only pieces are left, and from turn 48 to 57 a gap comes back near the lower edge on every turn. On turns 28 to 30, all over turn 49 and near the lower edge of the inner turns the ink model also lays dark dashes along the fibres that do not look like writing.*

The strip in the browser, nothing to install: <https://andreashad04.github.io/voluta-pherc0332/>

## Why

PHerc. 332 is a carbonised papyrus scroll from Herculaneum, and it is still rolled up. Others have unrolled it with other programs, their work stands [below](#other-sets-of-this-scroll). A voluta is one turn of a rolled papyrus.
Sheets are usually traced by hand or from a hand set seed, piece by piece. I wanted to know what happens when a computer counts all sheets of a whole scroll at
once, without a traced surface or a seed, and where that breaks. The only thing set by hand is the centre line of the scroll, a file of the Vesuvius Challenge.

## What I tried

1. **Winding phase.** The public winding surface model v3 runs on the whole scan at 9.6 um in tiles of 192 voxels, one every 96. In
   every tile its phase is a whole number on each sheet, but each tile starts counting anywhere.
2. **One number for every sheet.** All steps from sheet to sheet that the tiles see are solved together for the whole scroll. A number
   that no sheet carries costs something, and so does moving a point away from the first count.
3. **Laying flat.** The points of one turn are laid into the plane as rigidly as possible, then every node is set onto its own sheet
   again. Where two layers carry one number (folds, crushed places) the smaller one goes into `second_layers`.
4. **Holes and air.** A turn runs on over a hole when the papyrus on both sides carries its number, and the place is marked. Surface
   that runs through air is cut out, so the turns have ragged edges and gaps where the scroll is torn.
5. **Cutting jumps.** The way from every point of a turn to the next one is measured across the layers of the scan. A sheet with its gap is about 10 voxels thick
   at 9.6 um, so a way of 10 voxels or more across the layers (9 where a point between them is missing) means that the surface has left its sheet. There it is cut, and
   what lies beside the cut is marked as doubtful. This asks only the scan, not the winding model that made the count. What lay on the wall of the scroll case went out
   too (11.4 cm2). Then 2.3 cm2 came back in places where the model had said the wrong way round where the next sheet lies. The turns went from 1,644 to 1,594 cm2, counted on the flat grid. Measured in space the loss is 146 cm2, 8.6 %, a good part of
   it steep steps between two sheets.
6. **Ink.** The public Studio ink model reads the layers around every turn. Nobody has edited what it found.

What goes in besides the scan are the winding model and the centre line of the scroll, set by hand, that the Vesuvius Challenge publishes. The code follows under MIT in January.

## What came out

62 flat meshes, one a turn, 1,594 cm2 over 7.4 cm of the height (planes 2,714 to 33,604 of the 2.399 um scan). Every grid point counts there for a square of 0.15 mm. When only squares with all four corners count it is 1,539 cm2. Side by side they are a strip of 2.4 m. Where the torn edges of two neighbours
overlap (0.2 % of the area) the strip shows one of them, the single pictures show both.
For the most part the lines follow the sheets. These are the places where they do not:

![A plane of the scan with the turns drawn in, jumps circled](figures/plane.jpg)

*Plane 17,938 of the scan, left as it is, right with the turns drawn in (blue and green in turn, marked places in the colours of the strip above).
Below, the framed 5.4 mm, there the turns are thin dots so that the scan under them stays visible. Every line in this piece was gone through one by one, enlarged.
The 28 circles are places where a line steps sideways, mostly onto the neighbouring sheet, or stays off the papyrus for 0.3 mm or more. 11 of them carry a mark of the set, 17 do not. The piece was not picked: it lies halfway out, right of the centre, on the
plane in the middle of the scroll. 23 of them are of the second kind. The longest is turn 16, left of the middle: it runs between two sheets for 2.6 mm. Thick bundles, like the one between the two dark gaps at the upper left and the one at the upper right, hold more sheets than lines. The sheets without a line are part of the 15 % that is missing.*

- **Jumps.** Where the sheets are pressed or fan out, a turn can change its sheet, and the marks catch only a part of it. How many are left stands
  [below](#how-i-measured).
- **What is missing.** 15 % of the papyrus has no turn within 77 um, 14 % no second layer either. That was measured on 16 planes over the
  whole height, papyrus is every voxel above the Otsu level of the scan, without what holds the scroll.
- **Where the numbers don't hold.** On the innermost turns, 1 to 13, they're one too low below plane 27,200: a sheet that is turn 5 above it is turn 4 further
  down. Of 103 places where a hand traced line crosses that plane only 5 keep their number. On turns 39 to 49 they're one too low above plane 32,000, on
  the last 4 mm. On the other turns the team's fibres keep their number from plane 4,000 up. The next version mends both.
- **Marks.** `mark.tif` in every mesh folder: 1 found on papyrus (84 % of the area), 2 over a hole (5.1 %), 3 stretched more than
  1.5 times (1.2 %), 4 the number is in doubt (9.3 %): the winding model contradicts it, or the place lies beside a cut
  or where the surface slants across the layers.
- **The numbers of the turns** grow outwards by one and start at 1. The first one is only the innermost sheet I found, so they are names and not a count from the centre. The solver had numbered
  the turns from the outside in. That showed when I measured how far every turn lies from the centre line, so the numbers were turned round.
- **Ink.** The ink is what a model sees. It is not a reading, it also marks some fibres and cracks, and no papyrologist has looked at it.

## How I measured

**Lines traced by the team.** The Vesuvius Challenge has 51 lines that were traced by hand on slices of this scroll, each on one sheet over several rounds. None of them went into this unrolling.
A line has to keep one number once the rounds it makes are counted off. 81.4 % of their 152,139 points have the surface of the right turn within 38 um, 86.4 % have some surface
there. With the lines turned by a quarter round the centre, as a control, the right turn is there for 3.3 %. The lines lie between planes 7,494 and 17,670, the rest of the height has no such test.

**Places by lot, gone through one by one, twice.** The seed was written down first, then 20 windows of 5 x 5 mm across the scroll were drawn by lot over all turns and heights. In each
window every line was followed enlarged, about 31 of them, and the list was closed before the marks of the set were opened. Then every line was pulled
straight and gone through again without the first list. The last two rows are measured by a program in the
same windows: where does a line stay 19 um or more away from all papyrus for 0.3 mm or more?

| 20 windows, after the cut | |
|---|---|
| line followed | 252 cm |
| jumps onto a neighbouring sheet | 37 |
| folds cut short | 20 |
| both kinds without a mark | 24 |
| runs off the papyrus, measured | 227 |
| line in these runs | 10.3 cm |

That is one every 4.4 cm on the list. Counted the same way it was one every 5.1 cm on PHerc. 842, so this scroll came out worse. At 28 more places the papyrus is pressed so hard that no border between the sheets can be seen, those are not counted.
One look does not find them all: the first had 38 of the 57 on its list, the second 36, and only 17 are on both lists. Then all 57 places were mixed with 30 others by lot and looked at a third time without the lists. 46 were a fault again, 5 could not be told and 6 were none, and one of the 30 was a fault that both looks had missed.
If each look misses by chance, the two lists alone make that about 66 to 80, and this is what stood here at first. It was too low.
On 26 December two programs that do not know the lists searched the same lines, one by the scan and the winding model, one by the direction of the fibres. At 20 places both pointed at something that no look had marked. These 20 were mixed with 37 others and looked at twice more without names. At 4 of the 20 both looks saw a jump, at 6 more one of them saw a jump or a cut fold. Of 20 places drawn by lot none was a fault for both and 3 for one. The two programs together had found only 6 of the 57, so most of what they do not find is missing on the list as well. That makes about 110 jumps and cut folds on the 252 cm, and the margin is wide (80 to 240). `by_lot_search.csv` has the 20 places with both answers.
`by_lot.csv` has every place with its coordinates in the scan. Somebody else may count a few more or less.

**My own tests.** They are quick and they are mine, so read them with care.

| | | what it cannot see |
|---|---|---|
| papyrus that has a turn within 77 um | 85 % | whether it is the right turn |
| neighbouring nodes of one turn that lie on two sheets, by the winding model | 0.5 % | what the winding model gets wrong, it made the count too |
| places where the next turn out is not the next sheet, by the winding model | 2.4 % | the same |

**The ink by a second model.** On the 5 turns with the clearest rows (29 to 33) KALAMOS L read the same surfaces. Of the marks of the first model (the strongest 2 % of the area) 59 to 72 % are among the strongest of the second too,
and 14 to 33 % when one of the maps is moved to another place. KALAMOS is my own model and one of its nets grew out of the first one, so the two are not independent. It says that the marks
do not come from one reading alone, no more.

**Pictures on their meshes.** I compared every picture with the scan read at the nodes of its mesh. The correlation is 0.79 in the
middle and 0.47 at the lowest, and none fits better anywhere else.

## What did not work

- **Trusting the direction of the model.** The winding model also says on which side the next sheet lies. In places it says it the wrong way round, and there the step that sets a turn
  onto its sheet lost the papyrus, once on 23 turns lying on top of each other. Now a point that looks towards the centre asks the numbers of the sheets around it.
  31,016 of 9.6 million points were turned round and 2.3 cm2 came back. Real folds stayed as they were.
- **Staying off the case.** The wall of the case touches the scroll almost all the way round, and the outermost turns had run onto it. It is smooth and has no fibres.
  11.4 cm2 went out, piece by piece after a look at each. Small bits can be left.
- **Cutting every jump.** The cut wants a way of 10 voxels across the layers. Softer steps get past it, and so do sharp folds that a turn cuts off in a straight line.
- **The outermost turns.** From turn 58 on only pieces hold together.
- **Judging it by the winding model.** The model that made the count finds few of its own mistakes. The circles above were found by going through
  the lines one by one, and the cuts ask the scan alone.

## What you can do with it

- **Look around.** The [page](https://andreashad04.github.io/voluta-pherc0332/) goes from the whole strip down to single fibres. Lay the second layers over it, switch the
  doubtful places on, click a spot to get its turn, its place in the scan and a link to that view, or type a scan coordinate
  and land on the sheet there. The [second page](https://andreashad04.github.io/voluta-pherc0332/unroll/) opens the closed scroll with a slider, turn by turn.
- **Open a turn in VC3D**, or in any tool that takes a published segment. Every folder in `turns/` is a plain tifxyz on
  the 2.399 um volume 20251211183505, in full resolution coordinates. `mark.tif` beside it says for every node what stands behind it.
- **Find out where your own segment lies.** `python locate.py turns my_segment` lists the turns it lies on, so you see if it changes
  sheet on the way. `python locate.py turns 18186 5018 8411` does the same for one point, and `--csv numbers.csv` writes a winding number for every
  node. Two pieces of one sheet fit together, two sheets on top of each other differ by one.
- **Tell me where it jumps.** Open an issue with the place, and I will mend it in the next version.

The meshes alone are in the [release](https://github.com/AndreasHad04/voluta-pherc0332/releases/latest) as two zips.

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
| `second_layers/` | 85 smaller pieces (37 cm2) where a second layer carries the number of a turn. On the page they lie about 1.0 mm beside their place |
| `pictures/` | every turn and second layer as a picture, 38 um a pixel, papyrus with the ink over it. Row r, column c of the mesh is pixel (4c, 4r) |
| `ink/` | the ink map alone, same size |
| `turns.csv` | area, first and last plane, marks and second layers of every turn |
| `by_lot.csv` | the 57 jumps and cut folds in the 20 windows drawn by lot: place in the scan, which look found it, whether it is still in this version and whether the set marks it (the nearest grid point is marked, or one within 0.15 mm) |
| `by_lot_search.csv` | the 20 places of the later search in the same windows: window, turn, place in the scan (level 0), what each of the two looks saw |
| `locate.py`, `centre.csv` | which turns a point or a segment lies on, and the centre line it uses for the winding number |

All sheets lie upright (high z is the bottom of the scroll) and are seen from the inner side.

## Licence and credits

Scripts: MIT. Meshes and pictures: CC BY-NC 4.0, because they come from the scans of the Vesuvius Challenge.
Scan, centre line and hand traced lines: Vesuvius Challenge and EduceLab. Winding surface model v3: Sean Johnson and the Vesuvius Challenge team. Ink model: Priyank Aranke (Studio). The page uses OpenSeadragon.
