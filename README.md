# suniye-models

Model files that the Suniye app downloads. Each release holds one model and never changes. A fixed build gets a new release with the next `-r<N>` suffix.

## Cohere Transcribe 2, int8 ONNX

| Release | Source | Source commit |
|---|---|---|
| `cohere-transcribe-2.0-int8-48365bd7-r1` | https://huggingface.co/CohereLabs/cohere-transcribe-2.0 | `48365bd792a8542f8a833ee468c261106a9dc80d` |
| `cohere-transcribe-2.0-nano-int8-5c711e69-r1` | https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano | `5c711e69110b7a9759876fe2e1ad4d831ab7bdc8` |

- Converted by `scripts/cohere_transcribe_export` in https://github.com/kishanhitk/suniye at commit `094cf0a6860ea4d2063cb662daaea4735c9209a4`. Its README has the steps and the parity check.
- Each release holds the ONNX files, `tokens.txt`, `LICENSE`, `NOTICE` and `SHA256SUMS`.

What the conversion changes:

- The audio front end is in the encoder graph: pre-emphasis, STFT, mel filter bank, log and normalization per mel band. It has no dither.
- Linear and kernel-1 convolution weights are stored as MatMul weights.
- The decoder self-attention cache has 512 slots. The encoder graph computes the cross-attention keys and values.
- MatMul weights and the token embedding are int8 (dynamic quantization). The front end, the other convolutions, the norms and the attention products stay float32.
- The encoder weights are split into files below 1.9 GB.

## License

The models are licensed under the Apache License 2.0, as are the source models. See `LICENSE` and `NOTICE`.
