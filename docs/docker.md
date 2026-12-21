# Docker deployment

The Compose deployment packages TauCetiWorker, Elan, GitHub CLI, Codex, Claude
Code, and the checksum-pinned Kiro CLI for an unattended Linux host. The Lean toolchain selected by TauCeti is downloaded
on first use and retained in a named volume.

The image is built from the current local checkout: the Dockerfile copies `tauceti`,
`tauceti_worker/`, `prompts/`, and `scripts/` from the build context and never clones
a remote TauCetiWorker repository. Building from a fork checkout therefore packages
that fork's exact checked-out revision, including uncommitted source changes.

## Requirements

- Docker with Compose v2, either as `docker compose` or the standalone `docker-compose`
- At least 8 GB of RAM for Lean builds
- Roughly 25 GB of free disk for the image, toolchain, and Mathlib cache
- GitHub access plus credentials for whichever of Codex, Claude, and Kiro you use

## Setup

Run these commands from the repository root. Follow the prompts from each login
command; the temporary setup containers are removed, while credentials remain in
named volumes. If `docker compose` is unavailable, replace it with `docker-compose`.

```bash
docker compose build
docker compose run --rm auth gh auth login --git-protocol https
docker compose run --rm auth codex login --device-auth
docker compose run --rm auth claude auth login
docker compose run --rm auth kiro-cli login
```

Start the worker and follow its logs:

```bash
docker compose up -d
docker compose logs -f tauceti claude-refresh codex-refresh
```

Starting the deployment also starts the credential refreshers. They copy access-only
credentials into the volumes mounted by the worker, so they must run before checking
the worker environment. Once they have started, an optional check is:

```bash
docker compose run --rm tauceti ./tauceti doctor
```

Codex, Claude, and Kiro credentials should report `[ok]` when configured. Missing `bubble`, `incus`, and `pi`
are expected for the standard host-mode deployment; they are only needed for Bubble
sandboxing or the DeepSeek and MiniMax agents.

## Rounds that need Mathlib

This deployment reviews; it runs no rounds that need Mathlib. Those rounds build
through [shared Mathlib](shared-mathlib.md), which needs Linux user namespaces and
bubblewrap overlays. The image includes bubblewrap, but Docker's default seccomp and
AppArmor profiles block the namespace operations it uses, so `tauceti doctor` reports
`shared Mathlib` as missing and such rounds stop before the agent starts. Relaxing
those profiles would apply to every agent command in the container, so the
deployment does not do it. To author, fix or rebase, run the worker natively on a
Linux VM or host instead.

## Worker options

Pass options to the long-running worker when starting it:

```bash
TAUCETI_WORKER_ARGS="--only review" docker compose up -d
```

To keep those options for future `docker compose up` commands, put the setting in
`.env` at the repository root instead:

```dotenv
TAUCETI_WORKER_ARGS=--only review
```

Then apply it normally:

```bash
docker compose up -d
```

The options are appended to `tauceti work --loop`. Edit or remove the line and run
`docker compose up -d` again to change or clear them; credentials, Lean toolchains,
and worker data are retained.

Several containers on one machine (or across machines) need no coordination
setup: each resolves the same claim namespace and they de-duplicate their work
automatically, so they will not all pick the same job. See
[the claim namespace](reference.md#the-claim-namespace) for how that is resolved
and when to override it with `CLAIM_REPO`. If you are running containers under
two different `gh` accounts and want them treated as one fleet, give them the
same `CLAIM_REPO=<a repo both accounts can push to>` in `.env`.

For headless Kiro auth, set `KIRO_API_KEY` in `.env` instead of running the Kiro
login command. Compose also forwards `OPENROUTER_API_KEY` and
`OPENROUTER_MANAGEMENT_KEY` from `.env` for credit telemetry (and for an
operator-installed `pi` runner). You can inspect either balance without sending
a model prompt:

```bash
docker compose run --rm tauceti ./tauceti usage --json
```

### Pacing

For a persistent custom quota curve, set `TAUCETI_PACE` in `.env`:

```dotenv
TAUCETI_PACE=0:10,100:90
```

Compose passes this directly to the worker. You can also put `--pace 0:10,100:90`
in `TAUCETI_WORKER_ARGS`; the command-line value wins if both are present. A blank or
unset `TAUCETI_PACE` keeps the default `60:40` curve.

To prioritize authoring for a focused worker, include `--roadmap-before-review`
alongside `--roadmap-only ReductiveGroups` in `TAUCETI_WORKER_ARGS`.

The bundled Compose service runs one worker loop directly because Docker already
provides supervision. It therefore does not read `workers.toml` or the legacy
`workers.conf`. Declarative workers do support `pace = "0:10,100:90"` in
`workers.toml`; `workers.conf` supports the equivalent `--pace` only as input to the
one-shot `tauceti workers import` migration. See [Persistent workers](workers.md).
## Operations

Stop the deployment while retaining all data:

```bash
docker compose down
```

Update the checkout and replace the image while retaining volumes:

```bash
git pull
docker compose up -d --build
```

This is also how a deployment picks up a moved agent client pin. The
Dockerfile installs fixed versions of Claude Code, Codex and Kiro at build time
and disables Claude Code's automatic updater. When a pin moves on main (for
example, a Claude Code release that a new model requires), run both commands
above to rebuild the image and recreate the containers; `docker compose restart`
alone does not pick up a new image or client pin.

After a successful replacement, reclaim stopped containers, unused images, and build
cache on a dedicated worker host. Run this only after `docker compose up -d` has
recreated the deployment and the long-lived services have been verified healthy and
running:

```bash
./scripts/docker-storage-prune
```

The command refuses to run if `tauceti` is stopped or if its image does not match the
currently tagged Compose image. This matters because it removes stopped containers
before unused images: running it after `docker compose stop` or `docker compose down`
could otherwise discard the image needed by the next start. It never prunes named
volumes or running containers. Do not use it on a shared Docker host unless every
unused image and stopped container is disposable.

Because the image copies the local checkout, inspect or switch to the intended fork
branch before rebuilding. `git pull` is only an example update policy; Docker does not
fetch or select a branch itself.

To erase credentials, checkouts, caches, logs, and worker state:

```bash
docker compose down -v
```

This is destructive and requires fresh logins and dependency downloads on the
next start.

With `--github-account` in `TAUCETI_WORKER_ARGS` (or `--forgejo` there and
`TAUCETI_FORGEJO_USER_ID` in the container's environment), an
[identity halt](workers.md#identity-halt) stops the worker, and Compose's
restart brings the container back. The entrypoint then finds the halt record,
logs it with the commands that clear it, and idles without contacting a forge,
so the container stays up and is not restarted again. Once the account is in
order:

```bash
docker compose exec tauceti ./tauceti work --worker-id docker --clear-halt
docker compose restart tauceti
```

## Persistent storage

| Volume | Contents |
|---|---|
| `claude`, `codex` | Provider credentials, writable only by setup and the corresponding refresher |
| `kiro` | Kiro browser-login database, writable by setup and snapshotted into the isolated worker home |
| `claude-worker` | Refresh-token-free Claude mirror plus the worker's shared quota-bootstrap ledger |
| `codex-worker` | Access-token mirror, writable by the refresher and mounted read-only by the worker |
| `gh` | GitHub CLI credentials |
| `uv-cache` | Downloaded Python tools and packages |
| `elan-toolchains` | Lean toolchains selected by each checkout's `lean-toolchain` file |
| `checkouts` | Worker repositories and incremental Lean build artifacts |
| `state` | Scheduler state and isolated worker home |
| `logs` | Per-round logs |

## Storage policy

The worker service relaxes Docker's seccomp filter so Codex can create its read-only
review sandbox. AppArmor, Docker's default capabilities, and host-wide security
settings remain unchanged. Check sandbox startup in the service with
`docker compose exec tauceti codex sandbox -- ls /`. The entrypoint runs this check
before starting the worker and refuses to start when it fails.

Compose uses Docker's rotating, compressed `local` logging driver for every service,
with three 10 MiB files per container. Completed TauCeti transcripts and explicitly
disposable Claude/Codex session histories and diagnostics share a 256 MiB budget. They
are retained for 14 days and then deleted at a round boundary; if they reach the budget
sooner, the oldest completed files are removed first. Cleanup never targets credentials,
configuration, Claude memory, or quota/ledger state, and the active TauCeti session log
is always preserved. Override these defaults in `.env` with
`TAUCETI_LOG_RETENTION_DAYS` and `TAUCETI_LOG_MAX_MIB`.

Compose enables `TAUCETI_CLEAN_ROUND_TMP=1` for its single worker. Each loop round gets
a private `TMPDIR` under `/tmp`, removed after the round and its background processes
have exited, including failed and timed-out rounds. Other temporary directories,
recovery jobs, and symlink targets are preserved. Temporary
review checkouts and lint drivers must not be used to store work needed by later rounds;
use the persistent checkout or state directory instead. Do not run a second worker or
unrelated temporary-file-producing work inside the same container.

When checkout filesystem space falls below `TAUCETI_MIN_FREE_GIB` (8 GiB by default),
the worker directly removes the root and dependency `.lake/build` directories at a
quiescent round boundary, then deletes `.lake/cache` and the worker's private
artifact store under `/opt/tauceti/checkouts/lake-cache`. Dependency source checkouts and
Mathlib's compressed download cache remain available after this cleanup, so the next authoring preflight
can restore Mathlib and TauCeti outputs without compiling everything from source.
The same cleanup covers idle recovery checkouts, keeping their saved source and Git history.
Recovery locks and live users protect active work. Cleanup never invokes Lean or Elan,
so it cannot download a toolchain. The same configured
reserve governs cleanup, admission and recovery from a low-space pause.
`TAUCETI_STORAGE_GUARD_PATH=/opt/tauceti/state` also checks the physical backing disk
when the checkout volume uses a sparse, compressed filesystem. Both filesystems must
remain above the reserve; free space inside a sparse image is not physical headroom.

For a storage-constrained host, the `checkouts` volume can be mounted on Btrfs with
`compress=zstd:3`. Keep the checkout, private Lake store and shared build cache on that
same mount so artifact hard links remain possible. Keep `state` on the backing disk.
The mount must be a prerequisite of Docker startup: Docker must not silently create
a fresh checkout on the underlying directory if the mount is unavailable.

The standalone loop runs recovery housekeeping every 30 seconds, in batches bounded by
two seconds, 16,384 entries and 1 GiB, including during quota waits.
Retained checkouts are collected after their users exit: generated caches
are discarded and unfinished sources are saved in recovery records before checkout removal.
Live readers, verification references and recovery locks prevent premature cleanup.

After restoring both caches, the worker measures space again and refuses to launch an
agent if less than the configured reserve remains. Cleanup logs the free space before
and after cleaning, and preflight logs it again after restoration. Cache downloads and
host authoring processes are also checked every second while running. If free space
falls below the reserve, their process group is stopped, without deleting source edits
or live build files. Normal cleanup runs at the next quiescent round boundary.

Overlap surveys retain the current source snapshot and any older versions leased by
live reader processes. Unused versions are removed on the next snapshot request.

The shared build cache lives at `/opt/tauceti/checkouts/build-cache`. It, the private
Lake cache, and checkout build outputs all use the same `checkouts` mount. Lake can
therefore hard-link binary artifacts instead of making duplicate copies; separate
Docker volume mounts prevent hard links even on the same host filesystem. All three
survive container replacement. Upstream's cache retention also
expires unused shared entries after 72 hours and reclaims caches under disk pressure;
see [cache retention](workers.md#shared-artifacts-and-storage-cleanup) for its thresholds and lifecycle.

On small disks, set `TAUCETI_SHARED_ARTIFACTS=0` in `.env` to disable eager expansion
of the shared artifact cache. Normal Lake downloads remain enabled; Lake decompresses
artifacts when needed instead of preparing the whole expanded cache in advance.

On a dedicated systemd host, install the bundled journal limits once:

```bash
sudo install -D -m 0644 deploy/tauceti-journald.conf /etc/systemd/journald.conf.d/tauceti-storage.conf
sudo systemctl restart systemd-journald
sudo journalctl --vacuum-size=250M
```

This caps the system journal at 250 MiB and asks journald to preserve 2 GiB of free
space. Docker's own logs are managed by its log driver, not by deleting files below
`/var/lib/docker`.

If space remains below the reserve after cache restoration, the restored working set
does not fit safely on the host. Increase the disk or remove other data rather than
repeatedly deleting and restoring the `checkouts` volume.

Claude and Codex use rotating, single-consumer refresh tokens. One refresher owns
each provider credential and publishes a refresh-token-free mirror; the worker never
mounts the source provider credentials. The Claude mirror is writable by the worker
only because its quota-bootstrap ledger lives beside it; the refresher republishes the
access-only credential every polling cycle.

Elan's executable and proxies remain image-owned, while only downloaded Lean toolchains
are persisted. This avoids baking a TauCeti version into the image, lets each checkout's
`lean-toolchain` file remain authoritative, and prevents container replacement from
re-downloading a multi-gigabyte toolchain. On this dedicated deployment, obsolete official
toolchains are removed once no current worker or materialized retryable recovery checkout
requests them and no process uses them. Archived recovery records preserve their
`lean-toolchain` selection, not an installed copy; restoring archived work can download
its toolchain again.

The refreshers check once a minute, renew within 90 minutes of expiry, avoid rotating
more than once per 10 minutes, and back off to 15 minutes after errors. Advanced
deployments can override these service environment variables:

- `TAUCETI_REFRESH_POLL_SECONDS`
- `TAUCETI_REFRESH_SKEW_SECONDS`
- `TAUCETI_REFRESH_MIN_INTERVAL_SECONDS`
- `TAUCETI_REFRESH_MAX_BACKOFF_SECONDS`

## Security

This deployment runs agents in host mode inside the worker container, not in a
Bubble round. Agents can access their provider access tokens and the GitHub credential
and have unrestricted network access. Use it only on a trusted, dedicated Docker host.

The deployment was adapted from
[eohjelle/TauCetiWorker-docker](https://github.com/eohjelle/TauCetiWorker-docker).
