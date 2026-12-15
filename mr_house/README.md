# Mr. House — Piper TTS voice

A Piper TTS voice of **Mr. House** (Robert House), the securitron-backed casino
magnate from *Fallout: New Vegas*, trained on a recording set of 594 clips.

## Files

| File | What it is | sha256 |
|---|---|---|
| `en_US-mr_house-medium.onnx` | The voice model (63.5 MB) | `f27853f09552bb3fd18cd4c32ffc8638a4aa117a200f1c8dc4dd710ce6ddc309` |
| `en_US-mr_house-medium.onnx.json` | Model config — keep it next to the ONNX file | `45058017ccd52c9d76d49972fc18e10d4b8a77146bc76f4827b157f152b31f9c` |

## Specs

- Engine: [Piper](https://github.com/rhasspy/piper)
- Quality: medium
- Sample rate: 22050 Hz, mono, PCM16
- Phonemes: espeak (en-US)
- Training epoch: 5919 (global step 2,873,956), 238 steps/epoch

## Usage

```sh
echo "The amount of money I have saved from my ventures is quite substantial." | \
  piper --model en_US-mr_house-medium.onnx --output_file mr_house.wav
```

Any Piper front-end that takes an ONNX voice should work. The two files must
stay together — the config is read by filename.

## Provenance

- Trained 2026-12-15 in the TextyMcSpeechy TTS Dojo (`mr_house_v3_dojo`) from
  the default `M_voice/medium` pretrained base; dataset revision v3.
- Checkpoint selection was made by ear over a Whisper-scored evaluation
  battery; the chosen epoch passed a 19-row human listening review with no
  failures.
- The training checkpoint (845 MB) is not included here — it exceeds GitHub's
  per-file size limit. It is kept in the local project delivery folder.
