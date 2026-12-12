# Image Walker

Open `https://gallery.${TRAEFIK_ACME_DOMAIN}`. The app has no authentication of
its own, so the router is exposed without a login prompt — the hostname must not
be shared publicly.

ComfyUI outputs are mounted read-only at `/media`; the SQLite index,
generation metadata, and thumbnail cache live in `${DATA_DIR}`. A refresh
on the next browse request picks up new, moved, and deleted files.

The image is published from the
[upstream repository](https://github.com/delfianto/image-walker) as
`ghcr.io/delfianto/image-walker` on `v*` release tags and `latest`. `.env`
defaults to `latest`; set `IMAGE_TAG` to a release tag to pin a specific
version.
