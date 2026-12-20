# analytics

GDPR compliant analytics, lightweight and self-hostable

## bootstrap

```bash
./cli installuv
./cli devcompile
./cli setup
```

## serve

```bash
./cli serve
```

## secrets

Secrets are not stored in the repo. They live in Proton Pass and are resolved at run time by
[fnox](https://github.com/jdx/fnox) (see `fnox.toml`, which only holds names):

| env var | Proton Pass item (vault `Personal`) |
|---|---|
| `POSTGRES_PASSWORD` | `analytics - Postgres password` (note field) |

```bash
fnox exec -- ./cli docker-run-deps   # local postgres
fnox exec -- ./climote pgsql         # create the postgres container on the server
```

On the server, `devops pgsql` reads `POSTGRES_PASSWORD` from the environment or from stdin.
