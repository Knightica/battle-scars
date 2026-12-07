# whisper.cpp (local Whisper)

**Use for:** Free local speech to text on Apple Silicon: a second-opinion transcript next to a cloud speech-to-text service, and voice notes.
**Status:** Active

## Setup & access

- `brew install whisper-cpp` gives `/opt/homebrew/bin/whisper-cli`. Keep the model files in any directory and point to one with `-m`.
- Hebrew: ivrit.ai's tuned model, Hugging Face `ivrit-ai/whisper-large-v3-turbo-ggml` (`ggml-model.bin`, 1.6 GB).
- Input: 16 kHz mono WAV (`ffmpeg -ar 16000 -ac 1 -c:a pcm_s16le`). `-l he -t 6 -oj -of <base> --prompt "<names>"` writes `<base>.json` with `transcription[].offsets.from/to` (ms) and `text`.

## Scars & gotchas

- **The `-oj` JSON can hold raw control characters inside strings** - So `JSON.parse` fails ("Bad control character in string literal") and the run silently loses its second opinion. Replace `[\u0000-\u001f]` with spaces before parsing.

- **Speed on an M1 desktop Mac with 6 threads** - About 28 s for 3 min of audio, about 9 min per recorded hour.

## Conclusions / best practices

- Free second opinion first. Gemini 3.5 Transcribe is the paid upgrade if errors pile up; there, custom vocabulary cannot be combined with diarization or word timestamps, and one request takes 1 h of audio (30 min with those features).
