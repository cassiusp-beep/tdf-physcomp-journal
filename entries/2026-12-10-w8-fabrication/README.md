---
title: "W8 E2: laser-cut guide plates, a backup set of laser posts, and the final build"
date: 2026-12-10
week: 8
type: fabrication
project: ambient-display
slides:
medium:
status: draft
---

# W8 E2: laser-cut guide plates, a backup set of laser posts, and the final build

**Week 8 · Fabrication · Thu Dec 10, 2026**
Lecture: the last class. The project timeline comes from [C25](../../sources/lecture-slides.md).

## Assignment

Project 2 is the Ambient Display [B-AD]. After the prototype demo [C24] the box had to reach museum quality for the Jacobs Design Showcase on Tue Dec 8 [C25]. In [W7 E2](../2026-12-03-w7-fabrication/README.md) the printed walls warped, so I replaced them with 4 printed base posts and laser-cut plywood guide plates (DECISIONS 012). This entry covers cutting those plates, a backup set of laser-cut posts, and the final build that ran at the showcase.

## What I did

**1. Laser cut, Sun Dec 6.** I cut the two guide plates from 1/8 in plywood, kerf 0.15 mm. Each plate is two identical layers glued together into one 6.35 mm laminate:

- **Lower plate (CUT_1):** 16 double-D holes (round with two flats) that stop the pin stems from turning, fit 0.25 mm per side.
- **Upper plate (CUT_2):** 16 round holes, fit 0.25 mm per side.
- Both: 4 small column holes (3.2 mm) at the middle of each edge, and an engraved N so the layers line up.

The second layer of each plate is turned 90 degrees on the board, so the grains cross and the laminate stays flat. I skipped the stem-fit test strip and cut at the middle fit (0.25).

![CUT_2 on the board: the two upper-plate layers side by side, with the spare ply on the right and along the top.](media/cut2_upper_plate_preview.png)

**2. A backup I added at the laser.** At the laser, I asked whether the posts I was about to 3D print could be laser-cut instead, using the empty ply on the upper-plate board. By the time that design was ready I had already cut CUT_1, so the plate couldn't get new slots for posts to plug into. The laser posts had to find the plate by its edge instead.

Each laser post is three flat pieces that slot together:

- **Fin A** points out from the box centre. It has a small **fence** at the top that hugs the plate edge (0.3 mm clear) and a **lip** at the foot that drops into the old wall step on the base. The 4 fences centre the plate.
- **Fin B** runs along the edge. Its slot goes up from the bottom and fin A's slot goes down from the top, so they lock into a "+".
- A **foot pad** with a "+" slot gets glued to the base.
- The E (motor side) pieces have a notch for the motor wires.

I nested all 12 pieces in the spare zones of the CUT_2 board (CUT_3) and cut them right after CUT_2 without moving the board. A script checked that no part overlapped the plates and that every gap was at least 3 mm.

![CUT_3 on its own: 4 fin As standing on the right, 4 fin Bs lying along the top, 4 pads. Red is cut, black is engraved (N A, PAD N, UP), blue is a light score for the UP arrows.](media/cut3_laser_posts_preview.png)

![Axon: one laser post exploded (fin B drops onto fin A, the "+" stands in its pad), and all four at the mid-edges under the lifted plate.](media/laser_posts_axon.png)

**3. What went into the final box: the printed posts.** I printed the 4 P19 posts (3 plain and 1 E post with a wire tunnel). Each is one solid piece, 24 x 14 x 153 mm, with a small peg on top that goes up into the plate's column hole and a lip at the foot that sits in the old wall step. The laser posts were a backup and I didn't need them.

![Axon: one printed post up close (the E post, with the wire tunnel), and all four at the mid-edges with the pegs under the plate's column holes.](media/printed_posts_axon.png)

**4. Assembly order.** I drew a 6-step sheet so the build order was clear on the day:

1. Glue each plate's two layers (PVA), N marks on the same edge, a pin stem through two holes to line them up.
2. The 4 printed posts.
3. Stand them at the middle of each edge, lips out, the E post over the motor-wire groove; dry-fit, then glue the feet.
4. Lower the double-D plate so each post peg goes up into its column hole.
5. The 4 printed lower columns peg down into the same holes.
6. The round-hole upper plate, the upper columns, the lid, then the shell.

![Assembly sheet with the printed posts, 6 numbered steps.](media/assembly_steps_printed.png)

TODO (Cassius): one or two lines on the real build: what was fiddly, what you glued with, how long it took. Only what actually happened.

**5. The showcase.** The finished box ran all day at the Jacobs Design Showcase on Tue Dec 8, on live data, with no issues (the electronics side is in [W8 E1](../2026-12-08-w8-electronics/README.md)).

## Media

Real phone footage from the showcase, Tue Dec 8, about 1 pm (sound removed, cropped to the table).

![The box with its shell lifted off at the showcase: the coloured pins on top, the guide plates, the pink cams on the camshaft and the motor side, with the empty ply shell standing behind it.](media/showcase_mechanism_open.jpg)

[Video: the mechanism running with the shell off (MP4, 2 s)](media/showcase_mechanism_open.mp4). The camshaft turns and the pins move through the two guide plates.

The finished box with the shell on is in [W8 E1](../2026-12-08-w8-electronics/README.md#media).

**Final renders (Sun Dec 13).** After the showcase I made a set of studio renders of the finished box in Rhino 8 (Cycles), for the portfolio. They are renders, not photos. The wood colour and the pin colours were sampled from my showcase photos. The pin heights follow the cam phasing: each of the 7 diagonals is 360/7 degrees behind the one before it, with the cams' 12.5 mm throw.

![Render: the box at rest (off), three-quarter view, on a white studio background.](media/render_v07_hero.jpg)

![Render, close up: the front pins with their PLA layer lines and colour bands, standing in the lid's square holes.](media/render_v07_closeup.jpg)

![Render: the box running, at four moments in one camshaft turn (0, 90, 180 and 270 degrees). The raised crest moves diagonally across the 4 x 4 grid.](media/render_v07_on_four_moments.jpg)

## Code and circuit

The laser posts are generated by `cad/tools/laser_gen.py` (sheet 7). Each part is a polygon in post coordinates (r out from the box centre, z up), then placed on the board. Fin A:

```python
def fin_a(e):
    """(r, z): body r 95.6..110.1 up to z 55, fence r 110.1..113.1 up to 61.0 (hugs the plate edge at r 109.8),
    lip r 110.3..113.1 down to -99.9 in the old wall step. e = E post: 5 high wire notch r 95.6..108.5."""
    a, b = RS - SLOT / 2, RS + SLOT / 2
    foot = [(95.6, -93.0), (108.5, -93.0), (108.5, -98.0)] if e else [(95.6, -98.0)]
    return foot + [(110.3, -98.0), (110.3, -99.9), (113.1, -99.9), (113.1, 61.0), (110.1, 61.0), (110.1, 55.0),
                   (b, 55.0), (b, ZMID), (a, ZMID), (a, 55.0), (95.6, 55.0)]
```

The layout check that runs before any file is written:

```python
for i, a in enumerate(boxes):
    assert a[0] >= 5 and a[1] >= 5 and a[2] <= SW - 5 and a[3] <= SH - 5, a        # 5 mm to the board edge
    assert not (a[0] < M + PW + GP + 5 and a[1] < M + GP + 5), ('overlaps CUT_2', a) # clear of the plates
    for b in boxes[i + 1:]:                                                          # 3 mm between parts
        assert a[2] + 3 - g <= b[0] or b[2] + 3 - g <= a[0] or a[3] + 3 - g <= b[1] or b[3] + 3 - g <= a[1], (a, b)
```

The printed posts come from `cad/tools/post_gen.py` (one profile extruded, plus the peg and the E tunnel). Full source: [tdf-ambient-display](https://github.com/cassiusp-beep/tdf-ambient-display) (`cad/tools/`, `cad/laser/`, `cad/print/`). The circuit is in [W7 E1](../2026-12-01-w7-electronics/README.md#code-and-circuit).

## Results and reflection

_Draft from how I worked this week; rewrite in my own words before submitting._

Switching from printed walls to laser-cut plates was the right call. Plywood stayed flat where the large printed parts warped, and the laser holes came out truer than printed ones. The idea I'm proudest of came while standing at the laser: the upper-plate board had empty ply, so I asked whether the posts could come out of it too. It cost one extra cut on a board already in the machine. Even though the printed posts did the job and the laser posts went unused, it meant a failed print couldn't stop the showcase.

I also learned to ask for pictures. The two-layer posts "didn't make sense" to me until I saw them as an axon, so I asked for axons of the laser and printed posts before building. For the build day, the numbered assembly sheet mattered more than any paragraph.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C25] 2026 TDF - PhysComp class 25 - Work Session (showcase date and timeline)
- [C24] 2026 TDF - PhysComp class 24 - Work Session (prototype demo)
- Project repo: DECISIONS 012 (plates and posts) and 013 (laser posts backup, two tiers)
