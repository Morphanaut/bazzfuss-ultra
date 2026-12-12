# BazzFuss Ultra

A modded Bazz Fuss circuit: two transistor stages with a switchable oscillation feedback loop.

There are two versions:

- **Basic** — fuzz and feedback loop, emitter-follower output.
- **LFO** — adds an LFO that modulates the feedback loop through a vactrol, with an op-amp output stage. With MOD on, the vactrol is placed across REGEN and R6: the LFO raises the feedback pitch above the REGEN setting and brings it back. Two red LEDs in its feedback path limit the swing and soften the clipping.

Power: 9 V DC, centre negative.

## Contents

| Path | What |
|---|---|
| `BOM_Basic.pdf`, `BOM_LFO.pdf` | Parts lists |
| `preview/` | Schematic images |
| `kicad/` | KiCad 10 schematics |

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
| CV IN (3.5 mm jack, LFO only) | External control voltage to DEPTH; with no plug, DEPTH gets the LFO |

## Basic

![Basic schematic](preview/Basic.png)

## LFO

![LFO schematic](preview/LFO.png)

---

MORPHANAUT · 2026 · [MIT License](LICENSE)
