# MarkX Models

Whisper ggml model releases for [MarkX](https://github.com/asterzhang01/MarkX).

These files are **model data**, not executables. MarkX downloads them on demand,
verifies SHA256, and stores them under the app's `userData` directory.

## Releases

- `whisper-v1`
  - `ggml-tiny.bin`
  - `ggml-base.bin`
  - `ggml-small.bin`
  - `ggml-large-v3-turbo-q5_0.bin`
  - `manifest.json`
  - `SHA256SUMS`

## Sources and licenses

- `whisper.cpp`: <https://github.com/ggml-org/whisper.cpp> (MIT)
- Whisper model weights: <https://github.com/openai/whisper> (MIT)
- Converted ggml weights: <https://huggingface.co/ggerganov/whisper.cpp>

The model files are redistributed unchanged under the MIT license. See
`licenses/` in this repository for the full texts and notices.

## Manual install

If GitHub is unreachable from your network, download the `.bin` file from the
Release page and use MarkX's "导入模型文件" action. MarkX will verify the
SHA256 before installing it.
