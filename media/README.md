# Media services

Photo libraries, video streaming, and media cataloging. Application state and
source libraries have separate mounts so containers can be recreated without
moving or duplicating the media collection.

| Project | Purpose | Integration |
| --- | --- | --- |
| [Immich](immich/) | Photo/video backup, browsing, and machine-learning search | Server plus CUDA machine-learning container; PostgreSQL/VectorChord and Valkey |
| [Jellyfin](jellyfin/) | Open-source media streaming server | Intel Arc A310 Quick Sync transcoding; LAN ports 8096 and 7359 |
| [Lychee](lychee/) | Manga, comic, and image gallery reader | Traefik web route; secret-file key management; connects to library storage |
| [PhotoPrism](photoprism/) | Indexes and organizes an existing photo/video library | MariaDB storage; original files mounted read-only; separate writable application storage |
| [Plex + Tautulli](plex/) | Streams a media library and reports playback activity | Plex hardware transcoding plus Tautulli monitoring in one Compose project |
| [Stash](stash/) | Catalogs and organizes an adult-media library | Persistent metadata, generated previews, and caches; hardware-accelerated image |

## Data and library mounts

Review the project's path variables before starting. Immich distinguishes its
writable upload directory from the read-only external photo library. PhotoPrism
mounts originals read-only and writes indexing state elsewhere. Plex and Stash
use separate library paths alongside their persistent configuration and caches.
Read-only behavior comes from each mount's `:ro` setting, not the category name.

Back up uploads, metadata, and databases together where the application links
them. Image updates do not migrate your source collection to a new host path.

## Networks, databases, and GPUs

Web interfaces use Traefik on `proxy`; Plex and Jellyfin also publish direct streaming and
discovery ports. Immich and PhotoPrism join `database` for their storage services.
Immich requires `db-postgres` and `db-valkey`. PhotoPrism requires `db-mariadb`.

Jellyfin and Plex share the Intel Arc A310. Each maps the host render node
configured by `INTEL_RENDER_DEVICE` to `/dev/dri/renderD128` in its container.
Immich, PhotoPrism, and Stash use NVIDIA GPU 1 and share its VRAM with AI services.

[Repository guide](../README.md) · [Databases](../db/README.md) · [Traefik](../infra/README.md)
