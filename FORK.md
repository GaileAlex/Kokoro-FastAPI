# My Kokoro-FastAPI fork

Original: https://github.com/remsky/Kokoro-FastAPI (remote `upstream`).
My changes sit as commits on top of the `release` branch. There are two of them, and gaile.ee needs both. The build files
of upstream (`docker/gpu/Dockerfile.optimized`, `docker-bake.hcl`, `pyproject.toml`, `uv.lock`) stay as they are there.

## What the fork changes

1. **The image and the network of the site** (`docker/gpu/Dockerfile.fork`, `docker/gpu/docker-compose.yml`): the image is
   the cu128 image the authors publish for the same release (the RTX 50 needs cu128, the wheels of their default image have
   no kernels for it) with `api/src` of this repository over it. The port is published on `127.0.0.1:8880` only, the
   container restarts by itself and joins the external network `kokoro-net`, where cv-app calls it as `kokoro-tts:8880`.
   The compose file also sets the log level INFO, a health check and a memory limit, and has no bind mount of `web/` (the
   image carries the same files).
2. **`phonemes` in the word timestamps** (`api/src/inference/kokoro_v1.py`, `WordTimestamp` in
   `api/src/structures/schemas.py`, a test in `api/tests/test_kokoro_v1.py`): every word of the answer of
   `/dev/captioned_speech` carries the phonemes the model spoke. The talking avatar of the conversation on gaile.ee
   moves its lips by them (`SpeechProcessingService.getTimedAudioFromKokoro` of CV). Where the G2P gives no
   phonemes the field is left out and the answer is as upstream's.

## Image

The image is built locally under the fork's own name `gaile/kokoro-fastapi-gpu:cu128-phonemes`; it is in no
registry. Never run the upstream image itself for the site: it has no `phonemes`.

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

1. Take the release. Terminal:

   ```bash
   git pull upstream release
   ```

   IntelliJ IDEA: Git → Pull... → pick `upstream` in the remote list, branch `release` → Pull.
   On a conflict, keep my network values, the image name and `phonemes`, and take everything else from the new version.
2. Set `KOKORO_VERSION` in `docker/gpu/docker-compose.yml` to the version in the file `VERSION`; the build stops while the
   two differ. The authors publish the image some 20 minutes after the commit of the release: "not found" means wait.
3. Keep the image in use for a way back, then build and start:

   ```bash
   docker tag gaile/kokoro-fastapi-gpu:cu128-phonemes gaile/kokoro-fastapi-gpu:before-update
   docker compose -f docker/gpu/docker-compose.yml up -d --build
   ```

4. Run the smoke test, commit the version and push.
