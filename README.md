# saidtrack-assets

Public build-time assets for the saidtrack realtime service. Files here are
fetched anonymously during the Docker build; integrity is pinned by a SHA256
check in the consuming Dockerfile, so these assets need no access control.

## ERes2NetV2 speaker-embedding model (tag `eres2netv2-cn-200k-v1`)

ONNX export of 3D-Speaker's `iic/speech_eres2netv2_sv_zh-cn_16k-common`
(ERes2NetV2, Chinese CN-200k v1). See `LICENSE` and `NOTICE` for attribution.

| field | value |
|---|---|
| asset | `eres2netv2.onnx` |
| size | 71439064 bytes |
| SHA256 | `5fdf39ecf8442f885713cc66c314330810817b2dd5353efc96c3c27c6ee58d61` |
| input | `feature` `(B, T, 80)` float32 |
| output | `embedding` `(B, 192)` float32 |
| opset | 11 |
| license | Apache-2.0 |

Download URL:

```
https://github.com/prinsur/saidtrack-assets/releases/download/eres2netv2-cn-200k-v1/eres2netv2.onnx
```

Consumed by the saidtrack realtime service's Dockerfile, which fetches the
asset anonymously and verifies it against the SHA256 above.

### Reproducing the export

`NOTICE` states that this asset is an ONNX serialization of the upstream
PyTorch checkpoint, produced with the upstream export script. The facts needed
to reproduce it:

| field | value |
|---|---|
| upstream repo | https://github.com/modelscope/3D-Speaker |
| pinned commit | `065629c313eaf1a01c65c640c46d77e61e9607b4` |
| export script | `speakerlab/bin/export_speaker_embedding_onnx.py` |
| `--model_id` | `iic/speech_eres2netv2_sv_zh-cn_16k-common` |
| python | 3.11 |
| torch | `2.5.1` (constraint: `<2.6`) |

The torch constraint is load-bearing. From torch 2.6 onward the dynamo-based
exporter is the default for `torch.onnx.export`; it ignores the upstream
script's `opset_version=11` and `export_params=True` arguments and emits a
weights-stripped opset 18 graph of a few MB instead of the ~71 MB opset 11
artifact published here.

The wrapper that drives the above (venv setup, upstream pin, dependency
lockfile, ONNX I/O verification) lives in the private saidtrack monorepo under
`tools/voiceprint-export/`, but it is only convenience around the upstream
script: the table is sufficient to reproduce the artifact from upstream alone.
