# Lock the Character: five locks, one recognizable hero

[![bounty](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![rank](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/xiaoxi68ui/makefun-lock-character/rank.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![reward](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/xiaoxi68ui/makefun-lock-character/reward.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976)

Entry for the make.fun bounty **"Lock the Character, Lock the
Look"**:
<https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976>

## The formula

Five numbered locks a first-time creator runs end to end: a
reference sheet plus a verbatim ID card (face, hair, outfit,
palette hex, proportions, scar/accessory) carried by a
LoRA/adapter or a character reference in every shot; a shot
template with camera, light, style and a negative prompt,
held together by seed, first/last stills, eyeline and reused
background plates; one voice profile with dialogue recorded
first so the mouth animates to the waveform; a finish chain
(inpaint, deflicker, interpolation, upscale last, export
settings); and a fix/QC checklist that rejects any frame
whose anchors drift from the sheet.

Gate self-check: 998 characters (cap 1,000), five steps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

Node 22, standard library only. `main.ts` writes the entry
to `entry.txt` in the output directory (`/output` in the
grader), guards the character gate, and verifies the bytes
after writing. `output/entry.txt` in this repo holds the
same text.
