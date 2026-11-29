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

> DRAFT written ahead of class from my Project 2 process log and DECISIONS file (Nov 27 and 28). It describes the design and the CAD checks only. Nothing here has been printed, cut or assembled yet, and the sections marked TODO need real photos and measurements from Dec 2 and 3.

## Assignment

Thu Dec 3 is the working prototype demo for Project 2, the Ambient Display [C24; B-AD]. The showcase is Tue Dec 8 and documentation is due Tue Dec 15 [C25]. For fabrication entries the journal asks for images and a write-up [C16; C18].

TODO (Cassius): add what the demo asked for, with the slide number, and how it went.

## What I did

**Mechanism.** The display is a 4 x 4 grid of square pins that move in a diagonal wave, driven by one camshaft and one stepper motor, in a 228.6 mm square box that is 234 mm tall. A diagonal wave would normally need four row camshafts. But the pins on each anti-diagonal move together, and every anti-diagonal's centre lies on the main diagonal, so one camshaft corner to corner works (DECISIONS 004). It carries 7 round eccentric cams, each lifting one bar that carries that line's pins: 1, 2, 3, 4, 3, 2 and 1 pins. A round eccentric gives exact sine motion and gravity returns the pins, so there are no springs. I am wary of camshafts because the turntable dragon jammed from stacked tolerances, and that shaped every choice below.

**Redesign 1: round stems (Nov 27, DECISIONS 008).** Before modelling, a geometry check showed 44 mm square pins in square holes would rack, and their corners would overhang the next line's bar by about 2 mm. Each pin became a hollow square cap with a round 12 mm stem guided by two plates. All the precise fits sit in the plates, so a bad fit means reprinting two plates and not 16 pins.

**Redesign 2: fully printed joinery (Nov 28, DECISIONS 009).** The first model needed 41 heat-set inserts and 45 screws, and a tolerance review showed that screwed joints from line to line over-constrain gravity-return pins. The new design has no inserts, nuts, set screws or magnets. The cams, the 60-tooth gear and two end spacers ride a plain 8 mm rod as one stack, and each cam's hub ends in asymmetric dog teeth that only mesh at that cam's phase (k x 51.43 degrees). The phasing cannot be assembled wrong, because a wrong cam or wrong angle does not seat. The cost is 7 distinct cam parts and PLA snap fits that coupon 1 has to tune.

**Redesign 3: laser-cut ply case (Nov 28, DECISIONS 011).** The shell and the top plate with the 16 windows are now laser-cut from 1/8 in plywood at Jacobs on Dec 2, and the mechanism stays printed. The shell is a four-wall finger-jointed box that slides over the printed walls, with two tabs per wall that come up through slots in the lid. The lid is two plies laminated with crossed grain, sits on top like a case lid, and is located by four column pegs, the same datum as the printed top plate. To open the box, lift the lid and then the shell. I had considered a ply plate that snapped onto the wall hooks, but real ply thickness left about 1 mm of play.

**Checks in CAD.** In Fusion, with 59 user parameters (fit values first), a sweep of the camshaft from 0 to 360 degrees in 15 degree steps found no collisions across all 47 parts, and the measured pin rise matched the expected rise to 0.000 mm. The gears are real involute gears (module 1.5, 60 and 30 teeth). The first design had 0.12 mm backlash and a minimum tooth gap of 0.056 mm. The current design uses a gear backlash of 0.25 plus a printed mesh gauge, and a 36-position mesh check found 0 interference and a minimum tooth gap of 0.117 mm per side. My first sweep was wrong because Fusion had grounded the shaft, so it did not turn. I threw those rows out and reran it. Moving mass is about 192 g and the worst-case load is 0.40 N cm at the motor, so friction is the risk, not torque.

## Media

These GIFs are CAD renders of simulated positions driven through the Fusion joints, not video of the real object.

![A low three-quarter view with the shell, lid and one wall hidden: the 7 coloured cams on the diagonal camshaft push their bars up and down, and the bars carry the pins through the two guide plates. 36 frames for one camshaft turn.](media/wave_open_side.gif)

![Opening the box: the lid lifts about 80 mm off the column pegs, then the shell lifts about 200 mm off the printed walls, then both come back down. The mechanism is still. 37 frames.](media/lid_shell_liftoff.gif)

The other three GIFs (the closed box, the open box and the gear close-up) are in [W7 E1](../2026-12-01-w7-electronics/README.md#media).

TODO (Cassius): real photos, in `media/`:
- the printed fit coupon 1 with calipers, showing the measured fit
- the one-line rig, or one assembled line of cams, turned by hand
- the laser-cut shell and lid, dry-fitted and then glued
- the finished box, and a video of it running at the three speeds if it works by Dec 3

## Code and circuit

Not required for a fabrication entry [C16; C18]. The wiring and firmware are in [W7 E1](../2026-12-01-w7-electronics/README.md#code-and-circuit). The CAD parameters and part colour code are in `cad/WAVE_DESIGN.md` in the [ambient display repo](https://github.com/cassiusp-beep/tdf-ambient-display).

## Results and reflection

TODO (Cassius): rewrite this in your own words after Dec 2 and 3, with the measured coupon fits and what the demo showed. The facts so far: the design went through three redesigns before any part was printed, each one driven by a check in CAD instead of a failed print: square pins that would rack, a screw-and-insert frame that over-constrained the pins, and a printed case that took 12.5 hours of printing. The CAD sweep shows no collisions and no torque problem, but a render cannot show friction, warping or whether the snap fits hold. That is what coupon 1 and the Dec 2 build day have to answer, and I have only one build day before the demo because I am printing remotely until then.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C24] 2026 TDF - PhysComp class 24 - Work Session (prototype demo date)
- [C25] 2026 TDF - PhysComp class 25 - Work Session (showcase and documentation dates)
- [C16] and [C18] fabrication entry requirements
- DECISIONS 004, 008, 009 and 011, Ambient Display repo
