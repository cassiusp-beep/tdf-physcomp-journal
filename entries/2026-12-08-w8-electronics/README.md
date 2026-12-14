---
title: "W8 E1: the motor that kept stopping, two speeds, and the showcase"
date: 2026-12-08
week: 8
type: electronics
project: ambient-display
slides:
medium:
status: draft
---

# W8 E1: the motor that kept stopping, two speeds, and the showcase

**Week 8 · Electronics · Tue Dec 8, 2026**
Lecture: none, this was the showcase day. The timeline comes from [C25](../../sources/lecture-slides.md).

## Assignment

Project 2 is the Ambient Display [B-AD]: an ESP32 Feather pulls live data from a web API and shows it through light, water or movement, at museum quality. Tue Dec 8 was the critique and the Jacobs Design Showcase, Jacobs 310, 12:00 to 3:30 pm [C25]. Documentation is due Tue Dec 15 [C24; C25]. This entry covers the electronics from the day before the showcase to the end of it.

## What I did

**1. The motor went quiet (Mon Dec 7).** After I moved the box, the motor stopped. I first checked whether it was the firmware. The serial log showed the board running normally: it boots into the slow tier (2 rpm at the camshaft, 213.3 steps/s) while Wi-Fi joins, then it joined, fetched HTTP 200 and read 73.0 obs/min, which is slow. At 2 rpm one camshaft turn takes 30 s, so "silent" partly meant "almost still".

**2. Slow jittered, so I dropped it.** The slow tier then jittered instead of turning. I flashed the motor test (`pio run -e motortest`), which cycles the tiers for 10 s each and prints the step rate. The log showed every tier on target: 213.3, 1280.0 and 2133.3 steps/s. Watching the LED colours, only blue (slow) failed, so I decided to run two tiers only: okay (green, camshaft 12 rpm) below 120 obs/min, and FAST (orange, 20 rpm) from 120 up. The firmware never picks slow now, the board boots at okay, and the NeoPixel never tints below green. Flashed and checked: it booted to okay, read 82.9 obs/min and stayed green.

**3. Then green and orange stopped too.** Later the motor stopped and jittered at every speed. The step pulses were still on target in the log, so the fault was after the board: in the wiring or the mechanism. I asked whether it could be the software after all. The motor code had not changed since Nov 27, the fault started before any of that day's changes, and software does not usually work, jitter and stop by itself when a box is moved. But the serial log only reports what the board commands, not what the motor does, so the log alone could not rule out a wire.

**4. The wiggle test found it.** With the motor test running, I wiggled the wires one at a time. Shifting one wire made the motor move again: **the 3V wire into the breadboard's + rail**, which powers the A4988's logic (VDD). When that connection flickered, the driver kept resetting, so the motor stopped or rocked even though 12 V was fine. I gave it a fresh connection and secured it. Looking back, the slow tier's jitter in step 2 was most likely the same loose wire, so I dropped slow on a wrong diagnosis. I kept two tiers for the showcase rather than retest the night before.

**5. Sleep overnight, wake on showcase morning.** I wanted the box off overnight without unplugging everything, so I added a small `sleep` firmware. It holds the A4988's EN pin HIGH through deep sleep (the A4988 pulls EN low by itself, so a floating pin would switch the coils on), turns the NeoPixel and its power rail off, then deep-sleeps with no wake source. On showcase morning, flashing the main firmware woke it: it joined Wi-Fi, read **127.7 obs/min** and went straight to FAST. The log also said `batt none`, so no LiPo was connected and the box ran on USB-C plus the 12 V adapter.

**6. The showcase (Tue Dec 8).** The wave box ran all day on live iNaturalist data, with no issues.

TODO (Cassius): add a few lines in your own words about the showcase: how people reacted, what you watched the data do over the afternoon, and any critique feedback.

## Media

Real phone footage from the Jacobs Design Showcase, Tue Dec 8 (sound removed).

![The finished Wave Box on its showcase table: the laser-cut ply shell with finger joints and the engraved "Wave Box / Cassius Palacio, TDF PhysComp, Dec 2026", and the 16 coloured pins standing at different heights through the lid as the diagonal wave passes.](media/showcase_box_on_table.jpg)

[Video: the wave running at the showcase, shell on (MP4, 3 s)](media/showcase_wave_running.mp4). Filmed at 11:55 am, during setup. The pins rise and fall along the diagonals on live iNaturalist data.

[Video: the night before, close up (MP4, 63 s)](media/night_before_wave_closeup.mp4). Filmed at 11:59 pm on Mon Dec 7, after the 3V wire fix, with the box running at home before I put it to sleep for the night. The camera moves along the lid so the wave reads across the pins; the picture-in-picture is me on a video call.

Serial log excerpts (network names removed):

```
[AD] motortest: slow, target 213.3 steps/s, actual 213.3 steps/s
[AD] motortest: okay, target 1280.0 steps/s, actual 1280.0 steps/s
[AD] motortest: FAST, target 2133.3 steps/s, actual 2133.3 steps/s
```

Showcase morning, after the wake-up flash:

```
[AD] motion: tier okay, camshaft 12.0 rpm, motor 24.0 rpm, 1280.0 steps/s
[AD] iNat: 127.7 obs/min (3832 in 30 min) -> FAST, heap 191444, batt none
[AD] motion: tier FAST, camshaft 20.0 rpm, motor 40.0 rpm, 2133.3 steps/s
```

## Code and circuit

**Two tiers.** `src/data.cpp` steps the tier up and down with 2 obs/min of hysteresis. The only change is the floor, so it never steps below okay:

```cpp
SpeedTier currentTier = TIER_OKAY;  // slow (blue) dropped Dec 7: it jittered on the box, see tier.h
...
  while (t < TIER_FAST && rate >= upAt[t] + h) t++;
  while (t > TIER_OKAY && rate < upAt[t - 1] - h) t--;  // never below okay: two tiers only
```

The 2 rpm value stays in `src/tier.h`, marked unused, so slow can come back.

**Sleep firmware** (`src/sleep/sleep.cpp`, flashed with `pio run -e sleep -t upload`):

```cpp
  pinMode(kPinEnable, OUTPUT);
  digitalWrite(kPinEnable, HIGH);          // A4988 EN is active low: HIGH = driver off
  gpio_hold_en((gpio_num_t)kPinEnable);    // keep it HIGH through deep sleep
  gpio_deep_sleep_hold_en();
  ...
  digitalWrite(NEOPIXEL_I2C_POWER, LOW);   // NeoPixel power rail off
  esp_deep_sleep_start();                  // no wake source: sleeps until reset or reflash
```

Full source: [tdf-ambient-display](https://github.com/cassiusp-beep/tdf-ambient-display) (`src/data.cpp`, `src/tier.h`, `src/sleep/sleep.cpp`).

**Circuit.** Unchanged from [W7 E1](../2026-12-01-w7-electronics/README.md#code-and-circuit) (wiring table and breadboard photos there). The wire that failed is the **Feather 3V to the breadboard + rail**, which feeds A4988 VDD. That one wire powers the driver's logic, so a bad contact there stops the motor even with 12 V present.

## Results and reflection

_Draft from how I worked this week; rewrite in my own words before submitting._

The box ran the whole showcase on live data, which was the goal. Getting there was a lesson in reading symptoms. The motor stopped, jittered, and then worked when I shifted a wire. The serial log kept saying the steps were perfect, and that was true, but it only proved the software. I pushed back with "are you sure it wasn't your software", and the honest answer was that the log can't see past the board. That sent me to the wires instead of more code changes.

The mistake I want to remember is dropping the slow tier. I changed the design to fit a symptom before I had found the cause, and the cause turned out to be a loose 3V wire. Last week I wrote that every motor wire would get tinned and taped. I did that for the motor leads, but the wire that failed was a logic wire I hadn't thought of. Next time I wiggle-test every jumper, power wires included, before I change software or settings.

## Sources

- [B-AD] Project 2: Ambient Display brief
- [C25] 2026 TDF - PhysComp class 25 - Work Session (showcase date and timeline)
- [C24] 2026 TDF - PhysComp class 24 - Work Session (documentation due date)
- FastAccelStepper library (gin66), used for the step pulses
- Espressif ESP-IDF docs: `gpio_hold_en` and `gpio_deep_sleep_hold_en` (holding a pin through deep sleep)
