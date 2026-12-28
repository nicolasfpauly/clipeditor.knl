# Clip Editor

Trim, fade and stretch clips.

0.3.16 · HK 3.4 beta 27 · R246 · OP-1 original

[Download clipeditor.knl](dist/clipeditor.knl?raw=true) · [Guide](https://nicolasfpauly.github.io/Qennel/knl/#clipeditor) · [Library](https://github.com/nicolasfpauly/library.knl)

<img src="images/shift.png" alt="Clip Editor showing the original dotted outline, trimmed clip and fade curves" width="640">

## Controls

Stop over a clip. Press **Lift + Scissors** within 450 ms to edit, or hold **Lift** to save a copy (mono, up to 90 s). Tap Lift for the usual Tape action.

With Library, **Shift + Tape** opens the browser and **Shift + Lift** held saves all four tracks between IN and OUT. Press Scissors on a file to edit it.

### Editing

Turn white for speed. Click to switch between pitch and time stretch at the same zoom. Speed snaps at ×0.25, ×0.5, ×1 and ×2.

|Encoder|Turn|Shift + turn|Click|Shift + click|
|---|---|---|---|---|
|Blue|Scrub, hold and turn to zoom|IN|—|—|
|Green|Slide the selection, hold and turn to pan|Fade in|—|Save new Library copy|
|White|Speed|Fade out|Pitch / stretch|Reset edit|
|Orange|Gain|OUT|Metronome|—|

The dotted outline marks the original clip on Tape. The solid frame shows the edit. When the two overlap, the dotted vertical edges and rounded corners mark the points that changed. Zoom with blue, then hold green and turn to inspect the waveform without moving the playhead or the trims.

**Play** previews. **Stop** brakes. Use the arrows to scrub, Shift + arrows to jump between cues and Shift + Stop to change the grid.

**1 / 2** set IN and OUT. **3** toggles loop. **5** reverses.

**Lift** copies the edit. **Shift + green** saves a new file. **Drop** replaces the original on Tape or in a writable file. Scissors or Tape exits.

## Install

Install [clipeditor.knl](dist/clipeditor.knl?raw=true) in Qennel and press **T1** on the OP-1 to confirm and restart. The standard build runs on Hundekraft 3.4 beta 27. Library and Dictate are optional. Try Drop on a duplicate first.

This repository ships one standard build. NFP Transfer 4.9.0 (based on HK 3.4 beta 25) lacks the Tape marker API required by Clip Editor. Use HK 3.4 beta 27 for this version.

### 0.3.16

Drop uses the shared REPLACE artwork. The clock follows the edit and the tick appears only after success. The display code is built in. No separate Notifications plugin is required.

### 0.3.15

The transport icons now use a lossless palette. A smaller text cache and removal of the old built-in browser reduce memory use. Tested in the host simulator across all three display sizes. [0.3.14](https://github.com/nicolasfpauly/clipeditor.knl/blob/adb14e8b12874e62920ccc97fe01f305cc1a7e42/dist/clipeditor.knl?raw=true) is the last build tested on hardware.

## Credits

Nicolas Franck Pauly · Hundekraft · pcppcp (op1r) · [Licence](LICENSE) · [Notice](NOTICE)
