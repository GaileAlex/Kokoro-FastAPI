# My Kokoro-FastAPI fork

Original: https://github.com/remsky/Kokoro-FastAPI (remote `upstream`).
My changes sit as commits on top of the `release` branch. There are two of them, and gaile.ee needs both.

## What the fork changes

1. **The build for the RTX 50 and the network of the site** (`docker/gpu/docker-compose.yml`,
   `docker/gpu/Dockerfile.optimized`, `docker-bake.hcl`): the image is built with the build args
   `GPU_EXTRA: gpu-cu128` and `CUDA_VERSION: 12.9.1` (the cu126 wheels of the default build have no kernels for
   Blackwell cards), the port is published on `127.0.0.1:8880` only, the container restarts by itself and joins the
   external network `kokoro-net`, where cv-app calls it as `kokoro-fastapi-gpu-kokoro-tts-1:8880`. The compose file
   also sets the log level INFO, a health check and a memory limit, and has no bind mount of `web/` (the image
   carries the same files). `pyproject.toml` and `uv.lock` are the upstream ones: the Dockerfile installs with
   `uv sync --frozen --extra gpu-cu128`, so the lock file alone decides the versions.
2. **`phonemes` in the word timestamps** (`api/src/inference/kokoro_v1.py`, `WordTimestamp` in
   `api/src/structures/schemas.py`, a test in `api/tests/test_kokoro_v1.py`): every word of the answer of
   `/dev/captioned_speech` carries the phonemes the model spoke. The talking avatar of the conversation on gaile.ee
   moves its lips by them (`SpeechProcessingService.getTimedAudioFromKokoro` of CV). Where the G2P gives no
   phonemes the field is left out and the answer is as upstream's.

## Image

The image is built locally under the fork's own name `gaile/kokoro-fastapi-gpu:cu128-phonemes`; it is in no
registry. Never run the upstream image `ghcr.io/remsky/kokoro-fastapi-gpu` for the site: it has no `phonemes` and
its default build does not run on the RTX 50.

```bash
# build and start (also a deploy after an update)
docker compose -f docker/gpu/docker-compose.yml up -d --build
```

## Smoke test

The voice `af_bella` with the word timestamps:

```bash
curl -s -H "Content-Type: application/json" \
     -d '{"input": "Hello world.", "voice": "af_bella", "response_format": "mp3", "stream": false, "return_timestamps": true}' \
     http://127.0.0.1:8880/dev/captioned_speech \
  | python -c "import json,sys; d=json.load(sys.stdin); print(len(d['audio']), d['timestamps'])"
```

It prints the length of the audio (base64, thousands of chars) and the words with `word`, `start_time`, `end_time`
and `phonemes`: every word must have its `phonemes`. `docker ps` shows the container
`kokoro-fastapi-gpu-kokoro-tts-1` as healthy.

## Updating to a new Kokoro release

Terminal:

```bash
git pull upstream release
git push
```

IntelliJ IDEA:

1. Git → Pull... → pick `upstream` in the remote list, branch `release` → Pull
2. Git → Push (Ctrl+Shift+K) → Push

On a conflict, keep my CUDA/cu128/network values, the image name and `phonemes`, and take everything else from the
new version. Then build and run the smoke test.
