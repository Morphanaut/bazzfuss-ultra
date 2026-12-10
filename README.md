# BazzFuss Ultra

A modded Bazz Fuss circuit: a simple fuzz that can also howl on its own.

The idea: two Bazz Fuss style transistor stages in a row, plus a feedback loop called REGEN that sends the fuzzed signal back to the input. REGEN off: a regular fuzz. REGEN on: feedback, squeals and drones, even with nothing plugged in.

There are two versions:

- **Basic** — the fuzz and the feedback loop. Start here.
- **LFO** — the same, plus an LFO that makes the feedback rise and fall by itself.

## How to use this repository

1. Pick a version and open its schematic: [Basic](preview/Basic.png) or [LFO](preview/LFO.png).
2. Get the parts: [BOM_Basic.pdf](BOM_Basic.pdf) or [BOM_LFO.pdf](BOM_LFO.pdf).
3. Build it on a breadboard or stripboard, or draw your own PCB: the editable schematics are in [kicad/](kicad) (KiCad 10).

Power: 9 V DC, centre negative.

## Controls

| Control | What it does |
|---|---|
| INPUT | How hard the signal hits the fuzz |
| BIAS | Changes the character of the first transistor |
| BODY | Bass going into the fuzz |
| THICK | Bass between the two transistors |
| EDGE | Smoother or sharper sound |
| GRIT | Gain of the second transistor |
| VOLUME | Output level |
| REGEN (knob + switch) | Amount of feedback, on / off |
| RANGE (switch) | Pitch of the feedback: low / high / mid |
| TIME, DEPTH (LFO only) | LFO speed (clockwise is slower) and strength |
| WAVE, MOD (switches, LFO only) | Square / smooth wave, LFO on / off |

## Basic

![Basic schematic](preview/Basic.png)

## LFO

![LFO schematic](preview/LFO.png)

---

MORPHANAUT · 2026 · [MIT License](LICENSE)
