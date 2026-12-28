# Clip Editor 0.3.8

[Download clipeditor.knl](dist/clipeditor.knl?raw=true) · [Optional Library plugin](https://github.com/nicolasfpauly/library.knl)

Trim, fade and stretch a clip. OP-1 original · HK 3.4 beta 27 · R246.

![Clip Editor preview](images/edit.png)

## Tape

Stop over a clip. Press **Lift + Scissors** within 450 ms to edit, or hold **Lift** to save a copy (mono, up to 90 s). Tap Lift for the usual Tape action.

With Library, **Shift + Tape** opens the browser and **Shift + Lift** held saves all four tracks between IN and OUT. Press Scissors on a file to edit it.

## Editing

Turn white for speed. Click to switch between pitch and time stretch at the same zoom. Speed snaps at ×0.25, ×0.5, ×1 and ×2.

![Trim and fade preview](images/shift.png)

|Encoder|Turn|Shift + turn|Click|Shift + click|
|---|---|---|---|---|
|Blue|Scrub, hold and turn to zoom|IN|No action|Reserved|
|Green|Move trimmed window inside source|Fade in|No action|Save new Library copy|
|White|Speed|Fade out|Pitch / stretch|Reset edit|
|Orange|Gain|OUT|Metronome|Reserved|

**Play** previews. **Stop** brakes. Use the arrows to scrub, Shift + arrows to jump between cues and Shift + Stop to change the grid.

**1 / 2** set IN and OUT. **3** toggles loop. **5** reverses.

**Lift** copies the edit. **Shift + green** saves a new file. **Drop** replaces the original on Tape or in a writable file. Scissors or Tape exits.

Host tested only. Try Drop on a duplicate first.

<details>
<summary>Build and tests</summary>

Set `KENNEL` to the beta 27 `ext/kennel` directory and `TC` to the Blackfin toolchain root. Set `PYTHON` if needed.

```sh
sh tests/run.sh
sh build.sh
shasum -a 256 -c SHA256SUMS
```

</details>

Previews rendered by the test harness.

Nicolas Franck Pauly. Based on Hundekraft and pcppcp’s op1r work. Independent project for the Teenage Engineering OP-1. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
