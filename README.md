# Muck v2 - arr 1

A [Songbird](https://tivra.com) project.

| | |
|---|---|
| Tempo | 122 BPM |
| Meter | 4/4 |
| Tracks | 51 |
| Clips | 86 |
| Plugins | 83 |
| Automation lanes | 1 |

## Tracks

- Kick
- Kick [dub]
- 2-Group
- Upper bass
- Upper bass [dub]
- Bass
- Bass [dub]
- 5-Monoment Bass
- 5-Monoment Bass [dub]
- 6-Surge XT
- 6-Surge XT [dub]
- 7-Group
- 8-Group
- Perc
- Perc [dub]
- Perc
- Perc [dub]
- Shaker
- Shaker [dub]
- Shk2
- Shk2 [dub]
- 13-Group
- Pad
- Pad [dub]
- Low stab
- Low stab [dub]
- High stab
- High stab [dub]
- Vox
- Vox perc
- Vox perc [dub]
- Vox harm
- Vox harm [dub]
- Vox lead
- Vox lead [dub]
- 21-guitar_A4_very-long_piano_normal
- 21-guitar_A4_very-long_piano_normal [dub]
- Audio
- Audio [dub]
- Ambiance
- Audio
- Audio [dub]
- Audio
- Audio [dub]
- Audio
- Audio [dub]
- Audio
- Audio [dub]
- A-Long Reverb
- B-Short Reverb
- C-Delay - Console 1

## Layout

- `bird/` — one generated `.bird` per arrangement: its sections, tracks and clips as readable notation. Rewritten on every save; edits belong in the app.
- `entities/` — content keyed by stable id (clips, plugins, automation, channels). Each file stays whole until it grows large, then transparently shards into `entities/<type>/NN.json` so merges stay size-independent.
- `spaces/` — projections that place entities (arrangement rows, mixer bus) plus per-user workspaces under `spaces/users/<id>.json` (open tabs, active tab, playback scope).
- `state/` — global project state (transport, settings, sections, …).
- `samples/` & `visuals/` — media payloads, stored in R2 (see `manifest.json`).
