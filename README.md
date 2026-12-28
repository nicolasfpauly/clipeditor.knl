# Clip Editor 0.3.8

[Download clipeditor.knl](dist/clipeditor.knl?raw=true) · [Optional Library plugin](https://github.com/nicolasfpauly/library.knl)

OP-1 Original R246, Hundekraft 3.4 beta 27 standard. The native grid reader is specific to this firmware. No NFP firmware required. Host tested only. Try a copy of a clip before replacing any original.

![Clip Editor preview](images/edit.png)

## Stopped Tape

- Tap Lift for the original action, dispatched on release.
- Hold Lift alone for 450 ms to copy the complete source clip under the head to Library / Clips. This is an automatic, non-destructive mono save with a generated name. The limit is 90 seconds. A temporary 4 KiB buffer is freed on completion or cancellation.
- Press Lift then Scissors before 450 ms for Clip Editor. The chord cancels the pending copy. After the save threshold the same hold cannot open the editor.
- Shift + Tape opens Library. Shift + Lift held saves the four-track loop. Both gestures require library.knl. This update leaves Library unchanged, including its existing Tape-hold shortcut where enabled.
- Inside Clip Editor, Lift continues to copy the rendered selection to the clipboard.

From Library, press Scissors on a file to edit it.

## Pitch and time stretch

Click white to switch modes without reframing the source. The current waveform width and centre become the reference for subsequent speed changes. White snaps near 0.25x, 0.5x, 1x and 2x. White and Shift + orange can align the rendered duration to the distance from the original Tape clip start to the next clip. This uses the actual Drop destination even after moving IN. Overlap protection remains active. There is no crossfade.
Gain changes remain audible without the dB label. Trim and fade overlays no longer draw circular handles. Grid and neighbour snap feedback stays on the ruler.

At 1x the clip opens centred with 32 logical pixels of space on each side. Tape starts with its current subdivision. Pitch fixes the waveform while the ruler scales. Stretch fixes the ruler during speed changes and scales the waveform. Scrubbing or zooming lets the view follow the head again. Dots show the original duration when visible. Green chevrons indicate HK markers. The T. STRETCH badge appears only in stretch mode. Turning white shows the rendered duration in Pitch or the playback multiplier in Stretch. After the last speed step, the readout holds for 450 ms and fades over 400 ms. Shift + white adjusts the fade without invoking the readout.

Tape shows the nearest clips on the same track in low contrast, with their actual gaps. Only visible portions appear. The editor collects up to 96 peak values per side during idle passes and pauses neighbour reads during preview. These are visual guides only. The central waveform takes priority if it covers a neighbour. Library files have no Tape neighbours.

Zoom has six clicks per doubling and twelve clicks below unity. Fast zoom and Shift turns coast briefly. A single detent stays precise. IN, OUT and both fades use the visible source span to scale their steps, bounded to 1–2048 samples. A grid snap briefly enlarges the tick with inward chevrons. This is an experimental visual approximation.

## Controls

![Trim and fade preview](images/shift.png)

|Encoder|Turn|Shift + turn|Click|Shift + click|
|---|---|---|---|---|
|Blue|Scrub, hold and turn to zoom|IN|No action|Reserved|
|Green|Move trimmed window inside source|Fade in|No action|Save new Library copy|
|White|Speed|Fade out|Pitch / stretch|Reset edit|
|Orange|Gain|OUT|Metronome|Reserved|

Play previews, Stop brakes, arrows shuttle. Stop + arrows jumps to the first or last selected sample. Shift + arrows steps through transients, markers and grid lines. Shift + Stop cycles bar through 1/16 locally. Tape itself has four divisions down to 1/8. Snapping is automatic.
Keys 1, 2, 3, 5 set IN, OUT, loop and reverse with or without Shift. Lift with or without Shift copies the render. Scissors with or without Shift or Tape exits. Release Drop alone to replace the original from Tape or a writable Library source. Drop + Scissors and Shift + Drop do not replace. Shift + green names the new copy automatically, stops preview and locks edits while rendering in chunks. The editor remains open.

## Build

Set KENNEL to the beta 27 ext/kennel directory and TC to the Blackfin toolchain root containing bin. Set PYTHON if needed. Run sh tests/run.sh with Clang and sh build.sh for the standard bundle. Set CLIP_RENDER to an absolute PPM output path for synthetic previews at idle Pitch, Pitch duration, Stretch multiplier and a zoomed-out fading readout. See LICENSE and NOTICE.

```sh
export KENNEL=/path/to/standard/ext/kennel
export TC=/path/to/blackfin-toolchain
sh tests/run.sh
sh build.sh
shasum -a 256 -c SHA256SUMS
```

The images above are synthetic renders from the test harness. The [legacy NFP binary](dist/nfp/clipeditor.knl) remains at [0.1.6](https://github.com/nicolasfpauly/clipeditor.knl/tree/6078920). Use the standard download above for 0.3.8.

Nicolas Franck Pauly · NFP. Based on Hundekraft and pcppcp’s op1r work. Independent project for the Teenage Engineering OP-1. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
