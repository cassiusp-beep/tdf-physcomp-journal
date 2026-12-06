---
title: "W7 E2: The wave box, laser-cut case and prototype demo"
date: 2026-12-03
week: 7
type: fabrication
project: ambient-display
slides:
medium:
status: draft
---

# W7 E2: The wave box, laser-cut case and prototype demo

**Week 7 · Fabrication · Thu Dec 3, 2026**
Lecture: TODO (Cassius): add the Dec 3 deck to [sources/lecture-slides.md](../../sources/lecture-slides.md) if one is posted, cite its key and fill in `slides:` above. The demo date comes from [C24](../../sources/lecture-slides.md).

> DRAFT, updated Sat Dec 5. The first half was written ahead of class from my Project 2 process log and DECISIONS file (Nov 27 and 28). Since then the parts have been printed, and the 4 printed walls came out warped, which changed the design (section "Dec 5 pivot" below). I do not yet have photos of the printed parts or notes on the demo, so the sections marked TODO still need those.

## Assignment

Thu Dec 3 is the working prototype demo for Project 2, the Ambient Display [C24; B-AD]. The showcase is Tue Dec 8 and documentation is due Tue Dec 15 [C25]. For fabrication entries the journal asks for images and a write-up [C16; C18].

TODO (Cassius): add what the demo asked for, with the slide number, and how it went.

## What I did

**Mechanism.** The display is a 4 x 4 grid of square pins that move in a diagonal wave, driven by one camshaft and one stepper motor, in a 228.6 mm square box that is 234 mm tall. A diagonal wave would normally need four row camshafts. But the pins on each anti-diagonal move together, and every anti-diagonal's centre lies on the main diagonal, so one camshaft corner to corner works (DECISIONS 004). It carries 7 round eccentric cams, each lifting one bar that carries that line's pins: 1, 2, 3, 4, 3, 2 and 1 pins. A round eccentric gives exact sine motion and gravity returns the pins, so there are no springs. I am wary of camshafts because the turntable dragon jammed from stacked tolerances, and that shaped every choice below.

**Redesign 1: round stems (Nov 27, DECISIONS 008).** Before modelling, a geometry check showed 44 mm square pins in square holes would rack, and their corners would overhang the next line's bar by about 2 mm. Each pin became a hollow square cap with a round 12 mm stem guided by two plates. All the precise fits sit in the plates, so a bad fit means reprinting two plates and not 16 pins.

**Redesign 2: fully printed joinery (Nov 28, DECISIONS 009).** The first model needed 41 heat-set inserts and 45 screws, and a tolerance review showed that screwed joints from line to line over-constrain gravity-return pins. The new design has no inserts, nuts, set screws or magnets. The cams, the 60-tooth gear and two end spacers ride a plain 8 mm rod as one stack, and each cam's hub ends in asymmetric dog teeth that only mesh at that cam's phase (k x 51.43 degrees). The phasing cannot be assembled wrong, because a wrong cam or wrong angle does not seat. The cost is 7 distinct cam parts and PLA snap fits that coupon 1 has to tune.

**Redesign 3: laser-cut ply case (Nov 28, DECISIONS 011).** The shell and the top plate with the 16 windows are now laser-cut from 1/8 in plywood at Jacobs on Dec 2, and the mechanism stays printed. The shell is a four-wall finger-jointed box that slides over the printed walls, with two tabs per wall that come up through slots in the lid. The lid is two plies laminated with crossed grain, sits on top like a case lid, and is located by four column pegs, the same datum as the printed top plate. To open the box, lift the lid and then the shell. I had considered a ply plate that snapped onto the wall hooks, but real ply thickness left about 1 mm of play.

**Checks in CAD.** In Fusion, with 59 user parameters (fit values first), a sweep of the camshaft from 0 to 360 degrees in 15 degree steps found no collisions across all 47 parts, and the measured pin rise matched the expected rise to 0.000 mm. The gears are real involute gears (module 1.5, 60 and 30 teeth). The first design had 0.12 mm backlash and a minimum tooth gap of 0.056 mm. The current design uses a gear backlash of 0.25 plus a printed mesh gauge, and a 36-position mesh check found 0 interference and a minimum tooth gap of 0.117 mm per side. My first sweep was wrong because Fusion had grounded the shaft, so it did not turn. I threw those rows out and reran it. Moving mass is about 192 g and the worst-case load is 0.40 N cm at the motor, so friction is the risk, not torque.

**Dec 5 pivot: wood guide plates and printed posts (DECISIONS 012).** The 4 printed walls, a print of about 20 hours, came out warped. The base printed flat, and the motor mount's snap tabs snapped off (I will glue it after the mesh gauge sets the gear distance). The walls had one real structural job, carrying the lower guide plate. The laser-cut 1/8 in ply shell already wraps the box well and hides the inside, so I moved that job to 4 printed base posts, 24 x 14 mm and 153 mm tall, one at the middle of each edge. Each post has a small peg on top that goes into the plate's column hole from below, and a lip at the foot that drops into the old wall step, so the four posts locate themselves and centre the plate. The east post has a wire tunnel over the motor-wire groove. Both guide plates are now 2-layer laser-cut ply laminates instead of printed plates: they stay flat, the holes are more accurate, and the stem fit is 0.25 mm per side (I pick it on the day from a test strip with 0.15, 0.25 and 0.35). I considered reprinting the walls, but they might warp again, and wooden posts would need drilling and jigs on the day.

I checked the new parts in Fusion before printing. There were no collisions through a full camshaft turn in 15 degree steps, nor over the full bar and pin travel. That check also caught that the east tunnel was too short: the wire groove reaches a radius of 107.55 mm, so I widened the tunnel to 108.5 mm before printing. The cost is gluing time on the build day, and the lid now rests only on the 4 upper columns, about 0.7 mm higher than before.

Plan: print P19 (the 4 posts, about 4 hours), laser cut on Sun Dec 6, assemble on Mon Dec 7, showcase on Tue Dec 8.

## Media

These two are renders, not photos. The first is a diagram of the new stack: the base, the 4 posts, the two laminated plates and the columns, pulled apart, with a close-up of one corner hole. The second is a Fusion screenshot of the model with the posts and the ply plates in place, shell and lid hidden.

![Exploded diagram of the new stack: base, 4 printed posts, the lower plate (two glued ply layers), the lower columns, the upper plate and the upper columns. A close-up shows one corner hole, with the post peg pushing up and the column peg coming down into the same hole.](media/guide_stack_axon.png)

![Fusion screenshot of the box with the shell and lid hidden, showing the coloured pins through the two ply plates, which sit on the printed base posts above the camshaft and motor.](media/guide_posts_fusion.png)

These GIFs are CAD renders of simulated positions driven through the Fusion joints, not video of the real object.

![A low three-quarter view with the shell, lid and one wall hidden: the 7 coloured cams on the diagonal camshaft push their bars up and down, and the bars carry the pins through the two guide plates. 36 frames for one camshaft turn.](media/wave_open_side.gif)

![Opening the box: the lid lifts about 80 mm off the column pegs, then the shell lifts about 200 mm off the printed walls, then both come back down. The mechanism is still. 37 frames.](media/lid_shell_liftoff.gif)

The other three GIFs (the closed box, the open box and the gear close-up) are in [W7 E1](../2026-12-01-w7-electronics/README.md#media).

This one is a real photo, from the night of Dec 2: the printed parts dry-fitted on the base. The 7 cams and the 60-tooth gear are on the 8 mm rod between the two bearing blocks, the motor sits in its mount below the gear with the 30-tooth pinion lying loose beside it, and the 16 pins stand in their caps behind, with fit coupon 1 at the back right.

![Printed parts dry-fitted on the base: the camshaft with 7 cams and the 60T gear between two rainbow bearing blocks, the NEMA-17 in its mount under the gear, the loose 30T pinion, 16 pink pins standing in their rainbow caps, and the fit coupon behind.](media/printed_parts_dryfit.jpg)

TODO (Cassius): real photos, in `media/`:
- the warped printed walls next to the flat base (this is the evidence for the pivot)
- the printed fit coupon 1 with calipers, showing the measured fit
- one assembled line of cams, turned by hand (the dry-fit photo above shows the stack, not it turning)
- the laser-cut shell and lid, dry-fitted and then glued
- the finished box, and a video of it running at the three speeds if it works by Dec 3

## Code and circuit

Not required for a fabrication entry [C16; C18]. The wiring and firmware are in [W7 E1](../2026-12-01-w7-electronics/README.md#code-and-circuit). The CAD parameters and part colour code are in `cad/WAVE_DESIGN.md` in the [ambient display repo](https://github.com/cassiusp-beep/tdf-ambient-display).

## Results and reflection

Fit coupon 1 went fine: the test fits worked, so I kept the designed clearances.

TODO (Cassius): add how the Dec 3 demo went.

This week the design changed because of a real print instead of a CAD check. The design went through three redesigns before anything was printed (square pins that would rack, a screw-and-insert frame that over-constrained the pins, and a printed case that took 12.5 hours), all caught in Fusion. Then the 4 printed walls (about 20 hours) came out warped, the base printed flat, and the motor mount's snap tabs snapped off.

The part I'm proud of is that I spotted the fix myself. The laser-cut ply shell already wraps the box and hides the inside, so I asked for interior supports instead of reprinting the walls. Working it through with Claude Code, the walls' only real job (holding up the lower guide plate) moved to 4 small printed posts (about 4 hours), and both guide plates became laser-cut ply, which stays flat. The Fusion check then caught a wire tunnel that was too short before I printed it.

I also learned to say when I'm lost. When the laser folder had three kerf folders, three hole sizes and a test strip, I said I didn't know what the options were for, and it became two clearly named files. When "two layers" didn't make sense to me, I asked for an axon drawing, and the exploded view made it click: the layers are glued into one plate first. My computer running out of memory froze Fusion once, so heavy CAD and other big jobs should not run at the same time.

The lesson: print the smallest part that does the job, let the laser cutter make the flat parts, and ask for a picture when words aren't enough.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C24] 2026 TDF - PhysComp class 24 - Work Session (prototype demo date)
- [C25] 2026 TDF - PhysComp class 25 - Work Session (showcase and documentation dates)
- [C16] and [C18] fabrication entry requirements
- DECISIONS 004, 008, 009, 011 and 012, Ambient Display repo
