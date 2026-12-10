# The CI runner, with its toolset baked in.
#
# WHY THIS EXISTS
#
# The runner installs fifteen packages with `apk add` at container start, and downloads trivy from a release
# tarball. One long-lived pod pays that once (~30 s) and nobody notices. A pod per job pays it *per job*, which
# is why "ephemeral runners" was not worth doing before this image: the tool would have made CI slower than the
# thing it replaced.
#
# This image is therefore the prerequisite for the two changes after it:
#   1. `replicas: N` of `forgejo-runner one-job --ephemeral`, so a job starts in seconds and the pod disappears;
#   2. KEDA's gitea scaler to go 0 -> N on queued jobs and back to 0 when idle.
#
# It also removes a class of bug rather than a delay: `apk add` at start is a network dependency in the boot path
# of every job. A runner that cannot reach Alpine's mirror cannot run CI, which is a strange failure mode for the
# one pod that is supposed to tell you whether things work.
#
# Pinned base: the same digest the Deployment runs today (data.forgejo.org/forgejo/runner:13). A floating tag
# here would mean the toolchain under every job changes without a commit.
#
# 2026-11-29: brought up to the digest the Deployment pins (v13.2.2). The two had drifted --
# the Deployment was refreshed by the base-image wave and this line was not, which is exactly the
# skew the sentence above exists to prevent. A runner image built from an older base than the one
# running is a toolchain nobody declared.
FROM data.forgejo.org/forgejo/runner:13@sha256:a8543a45fe62bebef0534d5c223cf485d3294e6dd2e42a82dbcbfd40c54a6a22

# Build-time pin for trivy: the manifest used to fetch this at container start, which turned an unpinned scanner
# into a scan that fails on a day nobody changed this repository. Bump it here, in a pull request.
ARG TRIVY_VERSION=0.76.2

# Renovate, pinned. It is not in Alpine's repositories, and fetching it at job time would be the
# same mistake trivy's ARG above exists to prevent: a tool that changes on a day nobody changed
# this repository. Bump it here, in a pull request, like trivy.
ARG RENOVATE_VERSION=45.4.0

USER root

# The toolset, in the order the checks need it:
#   python3 + py3-yaml   yamllint, and every workflow's small scripts
#   go                   the checks are Go (ADR 0016) and one job builds them
#   nodejs + npm         actions/checkout and the other JS actions; npm is a SEPARATE Alpine
#                        package from nodejs, and its absence is what failed the first build of
#                        this image that tried `npm install -g renovate` (2026-11-29): the pod has
#                        node v24.22.3 and no npm at all, so the install died before renovate.
#   kustomize            `kubectl kustomize` is how the manifests are rendered before they are validated
#   hugo + pandoc        bismigel-site: org -> markdown -> site
#   kubectl              every check that reads the cluster
#   buildah + netavark   image builds, with --storage-driver vfs (overlay-on-overlay is refused in a container)
#   postgresql16         `scripts/ci-postgres.sh` starts a throwaway server on 127.0.0.1 for the DB tests
#   trivy                the image scan, fetched from its pinned release
#   renovate             the weekly dependency sweep (.forgejo/workflows/renovate.yml), from npm
#
# Deliberately NOT here, with the reason: kubeconform (no Alpine package; its half is the kustomize render), nix
# (a decision about what the runner's job is, not a package to add).
#
# PIPELINE UP TO PARITY (2026-12-10). The Deployment's entrypoint installs three packages this list did not have,
# because the two lists drifted: `postgresql-pgvector` (the RLS suite needs CREATE EXTENSION vector, and only a
# superuser with the extension's files can do that - the Alpine package pulls the postgresql18 server it was built
# against), `age` (the backup/restore canary skips itself without it, and a skipped canary reads as a passing one),
# and `tini` (the runner's PID 1 now, so a cancelled job's daemonised postgres is reaped and signalled instead of
# accumulating - 292 zombies were measured in one pod on 2026-12-09). Switching the Deployment to this image
# without these three would have silently lost the DB suite, the canary and the reaper.
#
# `postgresql18-pgvector` does NOT exist in any Alpine branch (checked with `apk search -x` in a live runner);
# `postgresql-pgvector` is the only name, and it is what brings the pg18 server.
RUN apk add --no-cache \
        python3 py3-yaml go nodejs npm yamllint curl jq kustomize hugo pandoc kubectl buildah netavark \
        postgresql16 postgresql-pgvector age tini \
 && curl -sfL "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" \
      | tar -xz -C /usr/local/bin trivy \
 && trivy --version \
 && npm install -g --no-audit --no-fund --omit=optional "renovate@${RENOVATE_VERSION}" \
 && renovate --version \
 && rm -rf /var/cache/apk/* /root/.npm

# A missing tool is a broken IMAGE, not a slow start - and an assertion that fails silently is worse than none.
# Version 1 of this asserted `test -x /usr/lib/postgresql/18/bin/pg_ctl`, which is the DEBIAN layout: on Alpine,
# pg_ctl is /usr/libexec/postgresql18/pg_ctl and psql is /usr/bin/psql. The `$(ls ...)` came back empty, `test -x ""`
# returned false, and the build died with no message at all - which cost a 2.5-minute build to discover.
# It now checks what actually matters (the pgvector files a migration needs) and says so when it fails.
RUN set -e; \
    for t in python3 go node npm yamllint curl jq kustomize hugo pandoc kubectl buildah age tini trivy renovate \
             pg_ctl psql; do \
      command -v "$t" >/dev/null || { echo "missing tool: $t" >&2; exit 1; }; \
    done; \
    ls /usr/share/postgresql*/extension/vector.control >/dev/null 2>&1 \
      || { echo "pgvector extension files missing: the RLS suite's CREATE EXTENSION vector would fail" >&2; exit 1; }; \
    echo "toolset complete: $(pg_ctl --version | head -1); pgvector files present"

LABEL org.opencontainers.image.title="bakuran CI runner" \
      org.opencontainers.image.description="forgejo-runner 13 + the estate's check toolset, baked in" \
      org.opencontainers.image.source="https://git.bismigel.dev/bismigel/bakuran-gitops" \
      bakuran.dev/trivy-version="${TRIVY_VERSION}" \
      bakuran.dev/renovate-version="${RENOVATE_VERSION}"

# The base image's entrypoint (`forgejo-runner`) is what both `daemon` and `one-job` are subcommands of.
# Nothing is overridden on purpose: the manifest decides which one runs.
