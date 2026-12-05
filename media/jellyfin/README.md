# Jellyfin

Start with `composectl start media-jellyfin --json`. To start at boot, use
`composectl enable media-jellyfin --json`.

Open `http://<lan-ip>:8096` and complete the setup wizard. Create the admin
account there, then add libraries from `/media`. Media is mounted read-only;
configuration and cache live in `${DATA_DIR}`.

In Dashboard > Playback > Transcoding, select Intel Quick Sync (QSV) and use
`/dev/dri/renderD128` as the QSV device. Compose maps the host Intel Arc A310
render node from `INTEL_RENDER_DEVICE` in `.env` to this container path. If host
DRM numbering changes, check `/dev/dri/by-path/pci-0000:05:00.0-render` for
the Intel render node and update `INTEL_RENDER_DEVICE`. Enable hardware
decoding for H.264, HEVC, MPEG-2, VC-1, VP9, and AV1.

Traefik exposes `https://jellyfin.${TRAEFIK_ACME_DOMAIN}` and Homepage discovers
the service through labels. Android TV can connect directly to
`http://<lan-ip>:8096`. UDP 7359 is published for discovery; enter the address
manually if discovery does not work through rootless Docker.

There are no external service dependencies. Account credentials are created in
Jellyfin and persisted in its config directory; no credentials belong in env
files. Change the paths, LAN address, or port in `.env` as needed. The image tag
is set directly in `compose.yaml`.
