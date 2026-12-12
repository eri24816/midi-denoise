# Denoising rough piano takes

Demo page for the PAT 563 Music and AI project report. Built from the sfs-demo page template (midi-demo-page).

One player shows every sample: a sample list, a mid / max distortion control, and three piano rolls (original, corrupted, denoised) on a shared time scale.

- `src/App.vue`: the page, the sample list and the distortion control.
- `src/components/EditorGroup.vue`: the three piano rolls.
- `src/components/PianorollEditor.vue`: one piano roll with playback.
- `resource/`: MIDI files per sample, `settings.json` for row and distortion order, and the generated `list.json`.
- `generate_list.js`: writes `resource/list.json`.
