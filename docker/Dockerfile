# Shared Go builder base for openserbia services (linux/amd64 and linux/arm64).
#
# Every service Dockerfile starts from this image:
#
#   FROM ghcr.io/openserbia/go-builder:latest AS builder
#   COPY ci/devbox.json ci/devbox.lock /devbox/
#   RUN devbox install -c /devbox && devbox shellenv -c /devbox > /devbox/env.sh
#
# It pre-installs pinned devbox, single-user Nix, and the latest go-flake
# toolchain (go, golangci-lint, govulncheck) so consumer builds do not
# re-download the devbox launcher or re-provision Nix from scratch.
#
# Rolling nixpkgs packages (such as go-task or file) are deliberately omitted
# here: their store paths drift with every nixpkgs-unstable glibc update, so
# warming them here adds ~75 MiB (including a second glibc) for a near-zero
# cache hit rate. go-flake pins its own nixpkgs in flake.lock, so go-flake
# packages stay cache hits across consumer lock drift.
#
# It is a builder stage only. Runtime images stay distroless; nothing here
# is meant to be shipped.
FROM alpine:3.24.2@sha256:294b683cb724975bec92580e1e685676bd4b50bda910ddb8c51d4cabeaec77e6

ARG DEVBOX_VERSION=0.17.2
ARG TARGETARCH

# bash and ca-certificates are required by devbox and Nix; git stays the
# Alpine binary because Taskfiles call it outside the Nix profile and nixpkgs
# git pulls Python and Perl (~980 MiB). No C toolchain here: service images
# set CGO_ENABLED=0 and ship distroless static.
RUN apk add --no-cache bash ca-certificates git

# Pinned devbox from GitHub releases, not the launcher script: the launcher
# resolves "latest" against releases.jetify.com with no retry. Bump the ARG
# deliberately; the image tag carries it. curl is installed only for this layer.
RUN apk add --no-cache --virtual .dl curl \
 && curl -fsSL --retry 5 --retry-all-errors --retry-delay 3 \
      "https://github.com/jetify-com/devbox/releases/download/${DEVBOX_VERSION}/devbox_${DEVBOX_VERSION}_linux_${TARGETARCH:-amd64}.tar.gz" \
    | tar -xz -C /usr/local/bin devbox \
 && devbox version \
 && apk del --no-cache .dl

# Warm the Nix store with the go-flake toolchain every service shares. devbox
# installs single-user Nix on this first run. Go and the linters are the
# flake's unversioned attributes on purpose: they resolve to the newest
# release the flake mirrors, so when services bump their pinned version the
# base already holds it.
WORKDIR /warm
COPY devbox.json ./
# The warm step resolves the flake's unversioned attributes at build time,
# so its inputs (this file and devbox.json) do not change when the flake
# mirrors a new Go. docker.yml passes the go-flake commit, so each commit
# warms afresh.
ARG GO_FLAKE_REV=unset
# devbox install realises a stdenv, the upstream tarballs, and a nixpkgs
# checkout, then leaves build-only paths in the store. Pin the flake inputs
# actually fetched (go-flake's nixpkgs) so consumer evals do not re-download
# it, drop unreferenced paths, deduplicate the store with hardlinks, configure
# Nix for unprivileged multi-arch containers (sandbox + seccomp), and remove
# bootstrap-only packages (curl, xz) in the same layer.
RUN echo "go-flake ${GO_FLAKE_REV}" \
 && apk add --no-cache --virtual .nix-bootstrap curl xz \
 && devbox install \
 && devbox run -- go version \
 && devbox run -- golangci-lint version \
 && devbox run -- govulncheck -version \
 && export PATH="/nix/var/nix/profiles/default/bin:$PATH" \
 && mkdir -p /nix/var/nix/gcroots/warm /etc/nix \
 && printf 'sandbox = false\nfilter-syscalls = false\n' >> /etc/nix/nix.conf \
 && nix --extra-experimental-features 'nix-command flakes' flake archive --json --dry-run /warm/.devbox/gen/flake > /tmp/flake-archive.json \
 && i=0 \
 && for p in $(grep -o '/nix/store/[^"]*' /tmp/flake-archive.json); do \
      if [ -e "$p" ]; then ln -sfn "$p" "/nix/var/nix/gcroots/warm/input-$i"; i=$((i+1)); fi; \
    done \
 && nix-collect-garbage -d \
 && nix-store --optimise \
 && apk del --no-cache .nix-bootstrap \
 && rm -rf /root/.cache /tmp/* /var/cache/apk/* /warm/.devbox/.nix-print-dev-env-cache

WORKDIR /app
