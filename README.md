# Gapiring Edge v2, compressed for phones

Uzbek text-to-speech, 24 kHz, 68 MB in total. This is an unofficial, modified
copy of the Edge model of
[Gapiring](https://huggingface.co/islomov/gapi-uz-gapiring-v2).

The model files are in [Releases](../../releases).

## Credit and licence

Gapiring by Gapi (https://gapi.uz), an adaptation of Kyutai Pocket TTS
(https://huggingface.co/kyutai/pocket-tts), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The full text of the
original licence is in `LICENSE`.

## What was changed

- the main model and the token table are stored in 4 bits;
- the convolutions of the decoder are stored in 8 bits;
- the tokenizer is split into `vocab.json` and `scores.json`;
- the two voices, `f1` and `m1`, are stored as small ONNX graphs.

Nothing was retrained.
