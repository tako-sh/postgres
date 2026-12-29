# Tako PostgreSQL

`ghcr.io/tako-sh/postgres` runs PostgreSQL 19, Patroni 5 and pgBackRest as `postgres` on Linux amd64 and arm64. Keep etcd, routing and pooling separate.

Keep the base digest and package versions pinned in `Dockerfile`. Run the failover and recovery tests with Docker Compose and Python 3.10+.

```sh
docker build --pull -t tako-postgres:test .
IMAGE=tako-postgres:test python3 integration.py
```

`example/` is the three-node test fixture. Restore into a fresh volume. Upgrade replicas first, switch writers, then upgrade the former writer.

Tag a tested `master` commit as `19.<minor>-r<revision>` only when image inputs change. Pin deployments to the GHCR digest from Actions.
