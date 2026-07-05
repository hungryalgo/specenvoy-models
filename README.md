# specenvoy-models

Model & large-asset hosting for [SpecEnvoy](https://www.specenvoy.com) web apps.
Files live as **release assets** (CORS-open, up to 2 GB each) and are fetched by the
browser on user opt-in, then cached client-side (Cache API). Nothing here runs on a
server — these power fully on-device features (speech-to-text, on-device LLMs).

| Release | What | Upstream / licence |
|---|---|---|
| `stt-zh-en-zipformer-1.13.3` | Bilingual 中英 streaming zipformer model package (emscripten `.data`, 192 MB) for in-browser STT | k2-fsa/sherpa-onnx v1.13.3 WASM bundle; icefall model — Apache-2.0 |

Conventions: one release per asset-set, tag `=<purpose>-<model>-<version>`; note the
upstream + licence in the release body; never delete a tag that a live site version
still fetches.
