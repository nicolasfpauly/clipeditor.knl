# Clip Editor

Trim, fade and stretch clips.

0.3.8 · HK 3.4 beta 27 · R246 · OP-1 original

[Download clipeditor.knl](dist/clipeditor.knl?raw=true) · [Guide](https://nicolasfpauly.github.io/Qennel/knl/#clipeditor) · [Library](https://github.com/nicolasfpauly/library.knl)

<img src="images/shift.png" alt="Trim points and fades" width="640">

## Controls

Stop over a clip. Press **Lift + Scissors** within 450 ms to edit, or hold **Lift** to save a copy (mono, up to 90 s). Tap Lift for the usual Tape action.

With Library, **Shift + Tape** opens the browser and **Shift + Lift** held saves all four tracks between IN and OUT. Press Scissors on a file to edit it.

### Editing

Turn white for speed. Click to switch between pitch and time stretch at the same zoom. Speed snaps at ×0.25, ×0.5, ×1 and ×2.

|Encoder|Turn|Shift + turn|Click|Shift + click|
|---|---|---|---|---|
|Blue|Scrub, hold and turn to zoom|IN|—|—|
|Green|Move trimmed window inside source|Fade in|—|Save new Library copy|
|White|Speed|Fade out|Pitch / stretch|Reset edit|
|Orange|Gain|OUT|Metronome|—|

**Play** previews. **Stop** brakes. Use the arrows to scrub, Shift + arrows to jump between cues and Shift + Stop to change the grid.

**1 / 2** set IN and OUT. **3** toggles loop. **5** reverses.

**Lift** copies the edit. **Shift + green** saves a new file. **Drop** replaces the original on Tape or in a writable file. Scissors or Tape exits.

## Install

Install in Qennel and restart. Host tested only. Try Drop on a duplicate first.

## Credits

Nicolas Franck Pauly · Hundekraft · pcppcp (op1r) · [Licence](LICENSE) · [Notice](NOTICE)
