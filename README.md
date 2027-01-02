# Clip Editor

## Beta 35 review

Original OP-1 · HK 3.4 beta 35 · Blackfin GCC 7.3.0. Local SDK checks only. Hardware testing pending.

- [clipeditor.knl](dist/clipeditor.knl?raw=true) · 107,874 bytes of RAM


Trim, fade, stretch and reposition clips on the OP-1 original.

0.3.31 · HK 3.4 beta 35 · OP-1 original

[Download clipeditor.knl](dist/clipeditor.knl?raw=true) · [Guide](https://nicolasfpauly.github.io/Qennel/knl/#clipeditor) · [Library](https://github.com/nicolasfpauly/library.knl)

<img src="images/shift.png" alt="Clip Editor showing the original dotted outline, trimmed clip and fade curves" width="640">

## Controls

Stop over a clip. Press **Lift + Scissors** within 450 ms to edit, or hold **Lift** to save a copy (mono, up to 90 s). Tap Lift for the usual Tape action.

With Library, **Shift + Tape** opens the browser and **Shift + Lift** held saves all four tracks between IN and OUT. Press Scissors on a file to edit it.

### Editing

Turn white for speed. Click to switch between pitch and time stretch at the same zoom. Speed snaps at ×0.25, ×0.5, ×1 and ×2.

| Encoder | Turn | Hold and turn | Shift + turn | Click | Shift + click |
|---|---|---|---|---|---|
| Blue | Scrub | Zoom | Trim IN, keep OUT fixed | — | — |
| Green | Slide the selection within the source | Move the whole clip on Tape | Fade in | — | Save a new Library copy |
| White | Speed | Pan the view | Fade out | Pitch / stretch | Reset edit |
| Orange | Gain | — | Trim OUT, keep IN fixed | Metronome | — |

### Fit a clip between two neighbours

1. Hold white and turn to see the clips on either side. Panning leaves the playhead and trims in place.
2. Hold green and turn to place the clip against the previous one. Its duration stays the same.
3. Turn white to adjust the duration or hold Shift and turn orange to trim OUT. With snapping on, the end catches the start of the next clip. Turn again to cross it.

<img src="images/overlap.png" alt="The next clip begins behind the active clip. Dotted corners show the overlap." width="640">

The solid outline follows the edit. Dotted edges mark the original boundaries and the covered part of the next clip. Drop refuses to overwrite a neighbour. Move back to the join before saving.

**Play** previews. **Stop** brakes. Use the arrows to scrub, Shift + arrows to jump between cues and Shift + Stop to change the grid.

**1 / 2** set IN and OUT. **3** toggles loop. **5** reverses.

**Lift** copies the edit. **Shift + green** saves a new file. **Drop** writes the edit at the previewed position and clears the vacated part of the original on Tape. In a writable file it replaces the original audio. Scissors or Tape exits.

## Install

Install [clipeditor.knl](dist/clipeditor.knl?raw=true) in Qennel and press **T1** on the OP-1 to confirm and restart. Built with the Hundekraft 3.4 beta 35 SDK. Library and Dictate are optional. Try Drop on a duplicate first.

This repository ships one standard build. NFP Transfer 4.9.0 (based on HK 3.4 beta 25) lacks the Tape marker API required by Clip Editor. Use HK 3.4 beta 35 for this build.

### 0.3.21

Adjacent clips sit behind the edit. The shared edges stay solid while dotted corners and vertical edges show the overlap.

### 0.3.20

The next clip keeps its full height. Brighter dashes follow the shared border only where clips overlap.

### 0.3.19

Shift + blue trims IN while keeping OUT in place. Shift + orange trims OUT. Only the covered portion of the next clip is dotted.

Hold white and turn to pan. A tap switches pitch/stretch. Hold green and turn to place the rendered clip on Tape without changing its duration or source trims. Move it against the previous clip, then turn white to fit the gap up to the next clip. Placement is previewed until Drop, which clears the vacated part and refuses to overwrite neighbours or audio in the gap. Exit with Scissors to discard the preview.

### 0.3.18

Hold green and turn to inspect the previous or next clip on the same track, even at the default zoom. Zoom and speed changes keep the manual view centred. Play returns to the playhead.

With snapping enabled, turn white or adjust OUT to meet the next clip. Turn again to cross the join. A dotted inset frame shows the next clip behind the edit. Drop refuses to overwrite it. Neighbour peaks are computed once in the background and reused when the view changes.

### 0.3.16

Drop uses the shared REPLACE artwork. The clock follows the edit and the tick appears only after success. The display code is built in. No separate Notifications plugin is required.

### 0.3.15

The transport icons now use a lossless palette. A smaller text cache and removal of the old built-in browser reduce memory use. Tested in the host simulator across all three display sizes. [0.3.14](https://github.com/nicolasfpauly/clipeditor.knl/blob/adb14e8b12874e62920ccc97fe01f305cc1a7e42/dist/clipeditor.knl?raw=true) is available as an earlier build.

## Credits

Nicolas Franck Pauly · Hundekraft · pcppcp (op1r) · [Licence](LICENSE) · [Notice](NOTICE)
