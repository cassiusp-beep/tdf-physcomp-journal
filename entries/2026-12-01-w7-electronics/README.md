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

> DRAFT written ahead of class from my Project 2 process log (Nov 27 and 28). Everything below the "TODO" lines still needs real material from Dec 1 and Dec 2. No photo, measurement or motor result in this draft is from the physical build yet.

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

TODO (Cassius, Wed Dec 2): wire it, set the current limit, run `pio run -e motortest`, and record the real step rates, whether the motor stalls or buzzes at FAST, and what the serial log says. Replace this paragraph with what happened.

TODO (Cassius, Wed Dec 2): flash the board on Berkeley-IoT, confirm the https fetch and NTP work there, and save a serial log in `media/`.

## Media

These GIFs are CAD renders of simulated positions from Fusion, not video or photos of the real object. They show the mechanism the electronics will drive: one camshaft turn is 36 frames, and the pins on each diagonal move together, which gives the diagonal wave.

![The finished box with its laser-cut ply shell and lid on, iso view. The coloured pins rise and fall in a diagonal wave through the lid's 16 windows, and the dark laser-cut edges show the finger joints and the shell tabs coming up through the lid.](media/wave_closed.gif)

![The same motion with the ply shell and lid hidden, so the printed frame, walls and the electronics port show. Same iso view, 36 frames.](media/wave_open.gif)

![Close-up of the white 30-tooth pinion on the NEMA-17 driving the black 60-tooth gear on the camshaft, one full motor turn (half a camshaft turn), with the shell, walls, plates and pins hidden.](media/gears_mesh.gif)

The gear close-up matters for the electronics: the 2:1 gears are why the step rates above are twice the camshaft's.

TODO (Cassius): real media from Dec 1 and 2, in `media/`:
- a photo of the A4988 wiring with the capacitor, the 12 V jack and the Feather
- a photo or screenshot of the serial log showing `[AD] iNat: ... obs/min ... -> tier`
- a video of the LED breathing at the three tiers, or of the motor at three speeds (H.264 MP4 under 20 MB)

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

TODO (Cassius): add a photo of the real breadboard to this section (or a Tinkercad or Fritzing schematic export, which is what the checker and the assignment ask for as a "circuit diagram" [C17, slide 28]), and correct this table if the real wiring differs.

## Results and reflection

TODO (Cassius): rewrite this in your own words after Dec 1 and 2. The facts so far, from the logs: the data side is proven and the motor side is not. The firmware fetched iNaturalist once a minute for 3 hours with 180 of 180 successes and steady memory, and the LED showed FAST throughout, because the rate stayed at 142 to 183 per minute on a Saturday evening at home. That tells me the pipeline is solid, but not what a showcase visitor will see, since my threshold evidence came from weekday afternoons and I have not tested on Berkeley-IoT. The motor, the driver wiring and the real step rates are still untested, and the A4988 is the part that can hurt the hardware if I wire it wrong, so the Dec 2 build day starts with the checklist in `docs/WIRING.md`.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C25] 2026 TDF - PhysComp class 25 - Work Session (project timeline)
- [C24] 2026 TDF - PhysComp class 24 - Work Session (prototype demo date)
- [C23] 2026 TDF - PhysComp class 23 (slides 17 and 19, ESP32 and web APIs)
- [C17] slide 28, journal requirements for electronics entries
- [T-ROOPA] R. Ramanujam, ESP32 web API example (weather), the pattern the net/data/display split follows
- iNaturalist API, `GET /v1/observations` (https://api.inaturalist.org/v1/docs/)
