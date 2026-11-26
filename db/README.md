# Databases

Shared persistence and cache services for the rest of the homelab. These
projects have no browser dashboard or Traefik HTTP router. Applications normally
reach them by container name over the external `database` network.

| Project | Purpose | Current integration |
| --- | --- | --- |
| [MariaDB](mariadb/) | MySQL-compatible relational storage | PhotoPrism database; persistent data and file-backed user/root credentials |
| [MongoDB](mongo/) | Document-oriented database | Available for document-backed applications; official entrypoint handles privilege dropping |
| [Valkey](valkey/) | Redis-compatible cache and key-value store | Bifrost and Immich dependencies; Infisical runtime config also references it |
| [PostgreSQL](postgres/) | PostgreSQL 19 with pgvector and PGSTY VectorChord | Bifrost, Open WebUI, Forgejo, Immich, and Infisical |

## Storage and access

Each project mounts its persistent data using `DATA_DIR`. Credentials use Compose
secrets where configured. PostgreSQL preloads VectorChord, and databases enable
it as needed with `CREATE EXTENSION vchord CASCADE`. Clients can connect to
`postgres` on the `database` network. Existing URLs using `vchord` resolve via
a network alias. The PostgreSQL 19 data directory is
`/srv/appdata/pgvector/postgres19`, mounted at `/var/lib/postgresql`.

These Compose files currently publish database ports to the host as well as
joining `database`: PostgreSQL `5432`, MariaDB `3306`, MongoDB `27017`, and Valkey
`6379`. The network's internal flag does not replace the access rules for those
host bindings. Per-project `default` networks are also present in these files.

## Application dependencies

The checked-in [dependency mirror](../service.toml)
records the configured Bifrost, Open WebUI, Forgejo, Immich, Infisical, and
PhotoPrism requirements. Cross-project
dependency management is explained in the [repository guide](../README.md#orchestration-with-compose-utils).

Read the [rootless ownership guidance](../README.md#rootless-docker-user-mapping)
before adjusting data permissions. An image's own privilege-dropping entrypoint
can require a different mapped owner from container root.

Back up persistent database contents using the database's supported backup
method before upgrades. Container recreation retains the bind mounts; deleting
the data directories does not.

[Repository guide](../README.md)
