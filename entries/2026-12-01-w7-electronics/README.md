---
title: "W7 E1: iNaturalist firmware, LED tiers and the first mechanism renders"
date: 2026-12-01
week: 7
type: electronics
project: ambient-display
slides:
medium:
status: draft
---

# W7 E1: iNaturalist firmware, LED tiers and the first mechanism renders

**Week 7 · Electronics · Tue Dec 1, 2026**
Lecture: TODO (Cassius): add the Dec 1 deck to [sources/lecture-slides.md](../../sources/lecture-slides.md) if one is posted, cite its key here and fill in `slides:` above. Until then the timeline comes from [C25](../../sources/lecture-slides.md).

> DRAFT, updated Sat Dec 5. The first half was written ahead of class from my Project 2 process log (Nov 27 and 28). The motor bench test and the Wi-Fi and battery work below (section 6) are real results from Fri Dec 4. I planned the bench test for Wed Dec 2, but it actually happened on Dec 4, and I did not test on Berkeley-IoT. The lines marked TODO are still missing.

## Assignment

Project 2 is the Ambient Display [B-AD]: an ESP32 Feather pulls live data from a web API and shows it through light, water or movement, at museum quality. The working prototype demo is Thu Dec 3 [C24], the Jacobs Design Showcase is Tue Dec 8 and documentation is due Tue Dec 15 [C25]. Tue Dec 1 is a work session [C25]. This entry is about the electronics: the data source, the firmware and the wiring for the motor.

TODO (Cassius): add one line on what was said in class on Dec 1, with the slide number.

## What I did

**1. Choosing the data (Nov 27).** The wave's speed is the data. I wanted a number that means growth, so I chose how many nature observations people upload to iNaturalist per minute, worldwide (DECISIONS 010). The request needs no API key and the reply is only a count, about 60 bytes, such as `{"total_results":3563,...}`. The rate is that count divided by a 30 minute window. I ruled out the sources common in class (Hacker News, Wikipedia edits, crypto) and a visitor "+1" page, and kept Berkeley sunlight as a backup.

I picked the tier thresholds from real counts. I pulled 15 minute windows from noon to 3:30 pm Pacific, the showcase hours, on three weekdays:

| Day | Around noon (per min) | By about 3 pm (per min) |
|---|---|---|
| Tue Nov 17 | about 90 | 130 to 137 |
| Tue Nov 24 | about 70 to 100 | 120 to 130 |
| Wed Nov 25 | about 80 to 110 | 120 to 142 |

All three afternoons rise through the showcase, so a visitor would likely see slow or okay early and FAST by about 3 pm. I used a 30 minute window because 15 minute windows jump by plus or minus 15 to 20 per minute. A live check from my laptop on Fri Nov 27 at 9:28 pm Pacific gave 3563 observations in 30 minutes, which is 118.8 per minute (okay).

**2. Firmware (Nov 27 to 28).** The code keeps the `net` / `data` / `display` split from the weather homework [C23, slides 17 and 19; W5 E1](../2026-11-17-w5-electronics/README.md). Once a minute, a background task asks for the count of observations created from 32 minutes ago to 2 minutes ago. The 2 minute offset skips iNaturalist's indexing lag. Three details came out of review:

- The board needs UTC time to build the window. It gets it from NTP, and if NTP is blocked (possible on campus networks) it sets the clock from the `Date` header of an iNaturalist reply after 30 seconds.
- Plain http answers 301 and redirects, so the board uses https without checking the certificate. That is acceptable because it sends nothing secret.
- As a rule for this project, the display never waits on the network: it keeps the last good value, and a hung-fetch watchdog and a softer stale transition were added after review.

Flashed on Sat Nov 28. On my home Wi-Fi the first fetch returned HTTP 200 and 158 observations per minute, which is FAST.

**3. LED tier preview (Nov 28).** The motor had not arrived, so the Feather's onboard NeoPixel shows the same three tiers in colour: slow is blue-teal, okay is leaf green and FAST is orange (255, 45, 0). The breath quickens with the tier, with periods of 6 s, 3 s and 1 s. I changed FAST from amber to a clearer orange because the earlier 110 green read as yellow.

**4. Soak test (Nov 28, 6 pm to 9 pm, home Wi-Fi).** I left the board running for 3 hours. Result: 180 of 180 fetches returned HTTP 200, with no Wi-Fi drops, restarts or parse failures. Free heap stayed steady at about 191 KB, and the low-water mark settled at about 127 KB after the first hour. Stack left was 8.2 KB. The median fetch took 1.2 s, with two slow ones at about 10 s that still succeeded. The rate over the test was 142 to 183 per minute, so the board sat in FAST the whole time.

This was on home Wi-Fi. **https and NTP are not yet confirmed on Berkeley-IoT.**

**5. Motor driver (Nov 27, not yet run).** The motor is a NEMA-17 (12 V, 350 mA) on an A4988 driver, because the Jacobs store did not carry the 28BYJ-48 and Adafruit's version has about a quarter of the torque (DECISIONS 006 and 007). The firmware uses FastAccelStepper, which makes the step pulses with the ESP32's RMT hardware so Wi-Fi cannot stall them. The three tiers turn the camshaft at 2, 6 and 20 rpm, which is 213, 640 and 2133 steps per second at 1/16 microstepping through a 2:1 gear pair. **This code compiles but has not run on the motor yet.**

**6. Bench test of the motor, Fri Dec 4 (planned for Dec 2, done two days late).**

*First run, no motor movement.* I flashed `pio run -e motortest`. The serial log showed the target and the actual step rates agreeing: slow 213.3, okay 640 and FAST 2133.3 steps per second, with brief off readings such as 1395.7 and 582.4 during the speed ramps. But the motor did not turn. The 12 V adapter was not plugged in. I had misread my own rule, "never connect the motor with 12 V in", as "never plug in 12 V".

*Finding the coil pairs.* I have no multimeter. I found the pairs by shorting two leads together and feeling the shaft: when two leads of the same coil touch, the shaft gets bumpy and harder to turn. The pairs are red with yellow, and green with grey. I wired red to 1A, yellow to 1B, green to 2A and grey to 2B.

*Buzzing, then turning.* With 12 V in, the motor buzzed and a tape flag on the shaft only wiggled. Swapping yellow and green made it worse, so I swapped them back. What fixed it was turning the A4988 current-limit pot up in quarter turns: after one of them the motor turned. The current limit had been too low. I wrote the reasoning into `docs/WIRING.md`: this 12 V motor has about 34 ohm per coil, so it cannot draw more than about 0.35 A at 12 V. Without a meter, the risk is too little current, not too much. The driver chip stayed only slightly warm.

*The three tiers on the real motor.* Blue (slow) crept smoothly: about half a turn in 9 s, close to the expected 15 s per turn, which confirmed 1/16 microstepping. Orange (FAST) ran smoothly. Green (okay) twitched back and forth at a camshaft speed of 6 rpm, and still at 8 rpm, which I read as motor resonance. At 12 rpm it twitched briefly while accelerating and then ran smoothly. So the okay tier is now 12 rpm, which is a wave every 5 s instead of every 10 s (firmware commit 6b7ef34 in the project repo, `src/tier.h`).

*A loose wire.* Later the red motor lead slipped out of the breadboard and the motor stopped. I reseated it and secured the leads (tinned or taped).

**7. Wi-Fi, Dec 4.** From where I was, the board could not join Berkeley-IoT or my home network (status 6, alternating every 15 s). I added support for a third saved network in the firmware (commit 2bc8ae5). It joined that third network with a signal of -58 dBm, NTP was valid, and then live data came in: `iNat: 104.5 obs/min (3136 in 30 min) -> okay`. The motor switched to the okay tier at camshaft 12 rpm (1280 steps/s). The fetch returned HTTP 200 in about 600 to 730 ms, with heap at about 191 KB. **Berkeley-IoT on campus is still untested.**

TODO (Cassius): flash the board on Berkeley-IoT, confirm the https fetch and NTP work there, and save a serial log in `media/`.

**8. Battery.** An Adafruit 3.7 V 2000 mAh LiPo plugs into the Feather's BAT socket. It is for the LED only: it powers the board, Wi-Fi and LED, never the motor. The firmware reads the battery voltage and blinks red twice every 5 s below 3.55 V. With no LiPo plugged in the log showed `batt 4.22 V 100%`, which is the charger output and harmless. With the LiPo plugged in and the CHG LED on, it read 4.05 V 85% while charging.

## Media

These GIFs are CAD renders of simulated positions from Fusion, not video or photos of the real object. They show the mechanism the electronics will drive: one camshaft turn is 36 frames, and the pins on each diagonal move together, which gives the diagonal wave.

![The finished box with its laser-cut ply shell and lid on, iso view. The coloured pins rise and fall in a diagonal wave through the lid's 16 windows, and the dark laser-cut edges show the finger joints and the shell tabs coming up through the lid.](media/wave_closed.gif)

![The same motion with the ply shell and lid hidden, so the printed frame, walls and the electronics port show. Same iso view, 36 frames.](media/wave_open.gif)

![Close-up of the white 30-tooth pinion on the NEMA-17 driving the black 60-tooth gear on the camshaft, one full motor turn (half a camshaft turn), with the shell, walls, plates and pins hidden.](media/gears_mesh.gif)

The gear close-up matters for the electronics: the 2:1 gears are why the step rates above are twice the camshaft's.

These two are real photos of my breadboard from the bench test on Dec 4. Top view: the Feather ESP32 V2 sits on the right with the USB-C cable plugged in and its onboard LED lit green. The A4988 driver is on the left with the 100 uF capacitor standing on top of it. The motor leads (red, yellow, grey and green) come in at the bottom left.

![Top view of the breadboard: Feather ESP32 V2 on the right with USB-C plugged in, the A4988 on the left with the 100 uF capacitor on top, and the motor leads coming in at the bottom left.](media/breadboard_top.jpg)

![Side view of the same breadboard from the long edge, with the Feather's onboard LED lit orange and the jumper wires to the A4988 on the left.](media/breadboard_side.jpg)

These are real photos and phone videos from the bench test on the night of Dec 4.

![The parts laid out before wiring: the NEMA-17 in its printed motor mount with the tape flag on the shaft, the breadboard with the Feather and A4988, the 12 V adapter and inline jack, and the LiPo.](media/motor_parts_layout.jpg)

![Close-up of the NEMA-17 seated in the printed motor mount, with its four leads (red, grey, yellow, green) coming out of the top.](media/motor_in_mount.jpg)

![The bench setup with the LiPo connected to the Feather, the board's LED lit, and my hand on the motor.](media/motor_test_lipo.jpg)

[Video: motor bench test, part 1 (MP4, 10 s)](media/motor_running_1.mp4). The breadboard with the LED green, then the motor in my hand with the tape flag on the shaft. Filmed right after the board joined Wi-Fi and pulled live iNaturalist data, so this is the okay tier (camshaft 12 rpm).

[Video: motor bench test, part 2 (MP4, 20 s)](media/motor_running_2.mp4). The motor in its printed mount on the desk with the tape flag, the breadboard with the LED lit, and the LiPo beside it.

TODO (Cassius): check these two captions against what the videos show, and add a clip of all three tiers (blue, green, orange) if you film one with the motor test firmware.

The serial log at that moment, cropped from my phone video of the laptop screen (I cut the lines above it, which name my Wi-Fi networks). The battery reading here is the charger's output, because the LiPo was not plugged in yet:

![Serial log: clock valid 2026-12-05 07:11:29 UTC, fetch HTTP 200 in 727 ms, then iNat: 104.5 obs/min (3136 in 30 min) -> okay.](media/serial_log_live_data.png)

## Code and circuit

**Code.** The tier thresholds live in `src/data.cpp`. They are starting values chosen from the evidence table above, and the 2 per minute hysteresis stops the wave flickering at a boundary:

```cpp
// Tier thresholds in observations per minute, worldwide (DECISIONS 010, starting values: tune
// them on the real feed).
const float kOkayFromPerMin = 100.0f;      // below this is slow
const float kFastFromPerMin = 120.0f;      // from this up is FAST
const float kTierHysteresisPerMin = 2.0f;  // how far past a boundary the rate must go to change tier
```

The request URL is built in `src/net.cpp` from the current UTC time:

```cpp
// Full request URL: created_d1 = now - 32 min, created_d2 = now - 2 min (a 30 min window that
// ends kIndexLagSec ago).
String buildUrl() {
  time_t end = time(nullptr) - kIndexLagSec;
  return String(kInatUrlStart) + "&created_d1=" + isoStamp(end - kWindowSec) +
         "&created_d2=" + isoStamp(end);
}
```

Full source: [tdf-ambient-display](https://github.com/cassiusp-beep/tdf-ambient-display) (`src/data.cpp`, `src/net.cpp`). The Wi-Fi credentials are in a gitignored `secrets.h` and are not in this journal.

**Circuit (wiring table from `docs/WIRING.md`).** The Feather stays on USB-C. The A4988 gets 12 V from a wall adapter, and the two grounds meet through the driver. Never connect or disconnect the motor while the 12 V adapter is plugged in.

Logic side:

| From (Feather) | To (A4988) | Notes |
|---|---|---|
| A0 (GPIO 26) | STEP | Sends each step |
| A1 (GPIO 25) | DIR | Sets the direction |
| A10 (GPIO 27) | EN | Enable, active low |
| 3V | VDD | Logic power |
| GND | GND next to VDD | Logic ground |
| EN | 3V through a 10k resistor | Required: keeps the driver off during reset, boot and flashing |
| STEP | GND through a 10k resistor | Recommended: stops stray steps during reset |
| MS1, MS2, MS3 | VDD | 1/16 microstepping, matches the firmware |
| SLEEP | RESET | Jumpered together so RESET does not float |

Power side:

| From | To | Notes |
|---|---|---|
| 12 V adapter + | VMOT | Motor power |
| 12 V adapter - | GND next to VMOT | Motor ground |
| 100 uF 25 V capacitor + | VMOT | Across VMOT and GND, close to the driver |
| 100 uF capacitor - (stripe) | GND beside VMOT | |
| Motor coil pair 1 | 1A and 1B | Pairs found with the multimeter, about 34 ohm each |
| Motor coil pair 2 | 2A and 2B | |

The current limit is set with the trim pot before the motor is connected: about 0.19 V at the pot for R068 sense resistors, or 0.28 V for R100. The 100 uF 16 V capacitor in the kit is a trap at 12 V, so I use the 25 V one. Power order: Feather on USB-C first, the 12 V adapter last.

The real breadboard is in the two photos above ([top view](media/breadboard_top.jpg)). Corrections from the bench: I found the coil pairs without a multimeter, by shorting two leads and feeling the shaft get harder to turn (red with yellow, green with grey), wired as red 1A, yellow 1B, green 2A, grey 2B. The "Never connect or disconnect the motor while the 12 V adapter is plugged in" rule means do not move the motor wires with 12 V on. It does not mean leave 12 V unplugged while testing. The battery (section 8) goes on the BAT socket and is not in the table.

TODO (Cassius): add a Tinkercad or Fritzing schematic export if the assignment needs a drawn "circuit diagram" [C17, slide 28]. The photos show the real wiring, but they are not a schematic.

## Results and reflection

The data side is proven and the motor now runs. The firmware fetched iNaturalist once a minute for 3 hours with 180 of 180 successes, and on Dec 4 it joined a third network, read 104.5 obs/min and moved the motor to the okay tier.

The bench test humbled me a bit. I worked through it with Claude Code as a coach, and I was the hands: it read the serial log and changed the firmware, and I wired, watched and reported back. The first "failure" was mine. I read "never connect the motor while the 12 V adapter is plugged in" as "never plug in 12 V", so the board was sending perfect steps to a motor with no power. Then I had no multimeter, so I asked for the steps "like a 3rd grader", and that is how I found the coil pairs by feel and fixed the current limit a quarter turn at a time. When I swapped two wires on a guess, the shaking got worse, which taught me to change one thing at a time and to describe exactly what I see ("it only wiggles", "green twitches") instead of guessing at the cause. Those plain descriptions are what pointed to resonance, so the okay tier is now 12 rpm because the real motor said so, not because of my first number.

Still untested: Berkeley-IoT on campus, a long motor run, and the motor inside the finished box. One small habit to keep: a loose breadboard lead stopped the motor once, so for the showcase every motor wire gets tinned and taped.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C25] 2026 TDF - PhysComp class 25 - Work Session (project timeline)
- [C24] 2026 TDF - PhysComp class 24 - Work Session (prototype demo date)
- [C23] 2026 TDF - PhysComp class 23 (slides 17 and 19, ESP32 and web APIs)
- [C17] slide 28, journal requirements for electronics entries
- [T-ROOPA] R. Ramanujam, ESP32 web API example (weather), the pattern the net/data/display split follows
- iNaturalist API, `GET /v1/observations` (https://api.inaturalist.org/v1/docs/)
