# Image Walker

Open `https://gallery.${TRAEFIK_ACME_DOMAIN}` and sign in with the htpasswd
credentials that also guard the Traefik dashboard. The app has no
authentication of its own, so the router must keep the
`traefik-auth@docker` middleware.

ComfyUI outputs are mounted read-only at `/media`; the SQLite index,
generation metadata, and thumbnail cache live in `${DATA_DIR}`. A refresh
on the next browse request picks up new, moved, and deleted files.

The image is published from the
[upstream repository](https://github.com/delfianto/image-walker) as
`ghcr.io/delfianto/image-walker` on `v*` release tags. Set `IMAGE_TAG` in
`.env` to the release to run.
