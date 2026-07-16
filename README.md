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

Consumed by `services/realtime/Dockerfile` in the saidtrack monorepo. The model
is exported from the upstream checkpoint via `tools/voiceprint-export/` there.
