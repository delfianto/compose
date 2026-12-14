# Fizgig

Compose project, service and container: `fizgig`. Source image project:
`/srv/project/github/container-builds/images/fizgig`, targeting `ghcr.io/delfianto/fizgig:latest`.
Compose contains deployment configuration only. Its image is fixed directly in
`compose.yaml` as `ghcr.io/delfianto/fizgig:latest`; there is no image environment
variable or local image override. The [source repository](https://github.com/delfianto/container-builds/tree/main/images/fizgig)
builds and publishes the image through GitHub Actions.

```sh
composectl start ai-fizgig --json
composectl stop ai-fizgig --json
composectl update ai-fizgig --json
```

UI: `https://fizgig.${TRAEFIK_ACME_DOMAIN}` or host-local
`http://127.0.0.1:8082`. The login uses the central `fizgig_password` secret.
No new HF token is required for local-only operation.

## MCP

The same image supervises the UI and an authenticated MCP companion, with isolated
Python dependencies. MCP is at `http://127.0.0.1:8083/mcp` for local agents or
`https://fizgig-mcp.${TRAEFIK_ACME_DOMAIN}/mcp` through Traefik. Send the existing
Fizgig password as bearer authentication on every request. The central secret is
reused; no credential is embedded in client configurations.

The [image's MCP guide](https://github.com/delfianto/container-builds/blob/main/images/fizgig/docs/mcp.md)
owns tool descriptions and queue semantics. Preparation does not start training;
adding to an active queue can. `/health` checks both processes. The MCP process
does not load models or reserve GPU memory. Training workers remain offline;
the companion calls only the UI's container loopback API.

## Training models

The host selection file at `${DATA_DIR}/config/models.json` maps each active
family to its training files. The default training library lives in
`${DATA_DIR}/models` on NVMe. Use an external root named `fizgig` with the
container path `/workspace/models`. The ComfyUI catalogue and weights remain
available read-only for deliberate overrides and LoRA imports.

Prefer the original training base for new LoRAs and fine-tunes. Use a community
fine-tune only when a specific job targets it. Keep preview models in their
preview slots. See [family requirements](MODELS.md) for the supported formats.

The host prepares weights and Hugging Face tokenizer files before startup.
The container runs offline. Compare each downloaded file's SHA-256 to its pinned
source before adding it. The startup check only verifies paths, recorded sizes,
headers and selected format restrictions. It does not run a training step.

```sh
docker exec fizgig python3 -m fizgig_local list
docker exec fizgig python3 -m fizgig_local validate
```

Validation without arguments checks every configured bundle. Startup checks
only the names in `active`, with one selection per family. Restart via
`composectl restart ai-fizgig` after changing the host selection. The resolver
reapplies active preferences and leaves unrelated settings in place.

## Storage and lifecycle

| Host | Container | Purpose |
| --- | --- | --- |
| `${DATA_DIR}/models` | `/workspace/models` | Read-only training weights |
| `${MODEL_CATALOG}` | `/etc/fizgig/models.json` | Read-only selection |
| `${COMFY_MANIFEST_DIR}` | `/catalog` | Read-only ComfyUI inventory |
| `${COMFY_MODELS_DIR}` | `/models` | Read-only ComfyUI assets |
| `${DATASETS_DIR}` | `/datasets` | Training data and captions on Exos |
| `${EXOS_DIR}/cache` | `/workspace/cache` | Latents, text embeddings and repair cache |
| `${EXOS_DIR}/output_loras` | `/workspace/output_loras` | Checkpoints, LoRAs, samples and loss logs |
| `${EXOS_DIR}/tmp` | `/tmp` | Temporary files, including compiler scratch space |
| `${DATA_DIR}` | `/workspace` | Settings, profiles and offline helper files on NVMe |

For a fresh host, verify the drive is mounted before creating directories.
The Exos binds use `create_host_path: false` so missing directories stop startup.

```sh
mountpoint -q /mnt/exos1 && mkdir -p /mnt/exos1/fizgig/{datasets,cache,output_loras,tmp}
```

Keep the training cache and output preferences at the container paths above.
Check free space with `df -h /mnt/exos1` before large jobs. Cache files can be
regenerated. Back up outputs independently. Import finished LoRAs into ComfyUI
only when selected.

Both GPUs are visible through CDI, following Toolkit. Visibility does not reserve
VRAM. `restart: "no"` leaves lifecycle to `compose@ai-fizgig.service`; boot enablement
is separate from creating this project. There are no service dependencies on
the ComfyUI process. Its mounted directories must exist.

The custom image bakes source/dependencies and uses its own entrypoint. Restarts
do not update application code or install packages. Python workers default to
offline mode; incoming browser requests work, outbound helpers are disabled.
No SSH or separate file manager is exposed.
