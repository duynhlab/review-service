# AGENTS.md

`review-service` owns product reviews and star ratings, one per product per
user. It is the only writer of the `reviews` table and serves reads to the
storefront and `product-service`. Reviews are write-once, with no update or
delete path. Products belong to `product-service`, identity and token issuance
to `auth-service` and `user-service`. This service computes no rating averages.
This file holds what is true of this repository; the shared Go rules live in
the [duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/review.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/review.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

`go.mod` pins Go 1.27 and `GOTOOLCHAIN=auto` selects it. CI runs these
commands, with `go-check` running lint on every PR using the v2 config in
`.golangci.yml`.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

For a local coverage profile, run `go test -race -coverprofile=coverage.out ./...`.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` for public
HTTP reads and private writes, `internal/grpc/v1/` for east-west reads) →
logic (`internal/logic/v1/`, with sentinel errors in
`internal/logic/v1/errors.go`) → core (`internal/core/` for the domain model,
repository interface and Postgres implementation over `reviews`).

Both transports always run. The init container reuses the app image with
`args: ["migrate"]`. The `seed` subcommand loads development-only demo data.

## Invariants

Rules an implementer can violate at the keyboard.

- **Identity comes from the JWT, never the request body.** The handler overwrites
  `req.UserID` with `c.GetString("user_id")`, and the request struct deliberately
  leaves that field non-required so it *can* be overwritten. Accepting a user id
  from the body would let anyone review as anyone.
- **`user_id` is the OIDC token subject — an opaque string, never an integer**
  (ADR-042). The insert used to run it through `strconv.Atoi` and discard the
  error, silently storing `0` for every non-numeric subject; the conversion is
  gone and a regression test pins the round-trip. Do not reintroduce a parse.
- **The database is the uniqueness authority, not the pre-check.** One review per
  (product, user) is enforced by a unique constraint; the pre-check is a nicety
  that a concurrent insert can slip past. The repository maps SQLSTATE `23505` to
  a duplicate error, which becomes a 409.
- **Both duplicate paths must record the same metric.** The rejection counter is
  called from the pre-check *and* from the constraint-violation path. A third
  rejection path added without it silently breaks the signal.
- **Rating is validated three times on purpose** — binding tag, logic guard, and a
  `CHECK` constraint. The metric histogram assumes a bounded 1–5 value, so
  loosening any one of the three puts values in undefined buckets.
- **`seed` is development-only** and refuses to run in production. It is invoked
  explicitly — never from `migrate` or the serve path — and it must not use
  golang-migrate: seeds are idempotent `ON CONFLICT` statements and must not share
  the `schema_migrations` version table.
- **Pooler-safe database settings live in `pkg/dbx`, not here.** Simple protocol
  and disabled statement caches are required by the pooler in front of Postgres.
  Do not re-add local pgx tuning.
- **One DSN builder for the app and for migrations.** `BuildDSN()` is the single
  source; pool sizing is applied to the parsed config, never to the DSN string,
  because the stdlib driver used by migrations rejects `pool_*` parameters.
  `migrate`/`seed` and the server may receive different `DB_USER`/`DB_PASSWORD`.
- **The platform owns database roles and grants.** Migrations create schema
  objects only: never `GRANT`, `ALTER DEFAULT PRIVILEGES`, `SET ROLE` or a role
  name. Ownership and runtime access are applied outside this repo.
- **Graceful-shutdown ordering is load-bearing:** flag not-ready → readiness drain
  delay → HTTP shutdown → gRPC `GracefulStop` → pool close → OTel shutdown last,
  so pending spans, metrics and logs still flush.
- **The gRPC read is capped at 10,000 reviews** because the proto has no
  pagination fields. Truncation must log and increment its counter. The counter
  knowingly over-counts the exact-cap case — a full page is indistinguishable from
  a truncated one — and that is preferred to under-reporting truncation.
- **Metrics carry no labels.** No ids, no free-form text. A label added here
  becomes cardinality in the platform's metric store.
- **Probe suppression is one contract across logs and traces.** Successful
  `/health` and `/ready` requests are excluded from spans *and* from access logs
  through the same skip list; a **failing** probe is still recorded. Changing one
  side without the other breaks the contract silently. 4xx logs at warn, 5xx at
  error.

## Repository map

- `cmd/main.go` — wiring, subcommand dispatch, HTTP + gRPC bootstrap, graceful shutdown
- `config/config.go` — env config, `Validate()`, `BuildDSN()`
- `db/migrations/` — forward-only golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded
- `internal/web/v1/` — HTTP adapter
- `internal/grpc/v1/` — gRPC adapter, including the read cap and truncation counter
- `internal/logic/v1/` — business rules, sentinel errors, metrics
- `internal/core/` — database wiring, domain model, repository interface and Postgres implementation
- `middleware/` — tracing and logging only

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
