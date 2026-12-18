# ===========================================================================
# The storefront image: the production build served by Caddy. In production
# Caddy is also the front door: it terminates HTTPS and proxies /api to the API
# container. Its config (deploy/Caddyfile) is mounted at run time, so the same
# image serves every environment. See deploy/README.md.
# ===========================================================================

# --- Stage 1: build the static files ----------------------------------------
# Node 22, the version CI tests with. Every base image is pinned to a digest, which
# Dependabot updates when the tag moves. Runs on the building machine's own platform
# even when the image is built for another: the output is static files, the same
# on every platform, so it is built once instead of under emulation per target.
FROM --platform=$BUILDPLATFORM node:22-alpine@sha256:fe4f6d74e20370acb04ad889077d14d0f64a9c8ea6a42bc60cddf1e844699914 AS build
WORKDIR /app

# Dependencies first, so this layer is reused until the lockfile changes.
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
# Served from the same host as the API (Caddy proxies /api), so API calls stay
# relative and no CORS is involved.
ENV VITE_API_BASE_URL=
RUN npm run build

# --- Stage 2: Caddy, built with fixed dependencies (temporary) ---------------
# The Caddy in caddy:2-alpine (v2.11.9) was built with dependencies that have HIGH
# CVEs with fixes released:
#   CVE-2026-78661                   golang.org/x/net/html, fixed in x/net v0.62.0
#   CVE-2026-97044, CVE-2026-97047   golang.org/x/net, fixed in x/net v0.64.0
#   CVE-2026-116591                  klauspost/compress/zstd v1.20.1, fixed in v1.20.2
# No Caddy release includes the fixes yet, so this builds the same Caddy version
# the same way (standard modules, the official build tags and flags) with x/net
# v0.64.0 and klauspost/compress v1.20.2. Caddy v2.11.9 itself requires go-jose
# v4.1.6, which fixes CVE-2026-116587 (HIGH) in the v4.1.5 of v2.11.7, the version
# built here before. Every other dependency stays at the version Caddy v2.11.9
# requires, except the ones x/net v0.64.0 needs newer (x/crypto, x/sys, x/term,
# x/text), which Go's module resolution picks.
# It is built with Go 1.27.5 for the Go standard library CVEs: CVE-2026-78667,
# CVE-2026-97031, CVE-2026-78669 (fixed in Go 1.26.9), CVE-2026-111943 (1.26.10
# and 1.27.3), and CVE-2026-97044, CVE-2026-97047, CVE-2026-97048, CVE-2026-97049,
# CVE-2026-97053 (1.26.12 and 1.27.5).
# Remove this stage, and the COPY and RUN after the last FROM, once caddy:2-alpine
# ships a Caddy built with Go 1.26.12 or later (or 1.27.5 or later), x/net v0.64.0
# or later, klauspost/compress v1.20.2 or later and go-jose v4.1.6 or later (a
# release after v2.11.9): `caddy build-info` in the image shows all four.
# Cross-compiled on the building machine's platform, so no emulation is needed.
FROM --platform=$BUILDPLATFORM golang:1.27-alpine@sha256:5f45016684b61f62471a0fb44e9f5db16a4583df2cd2897c8e601123415c124d AS caddy
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
# Caddy's own cmd/caddy/main.go: the standard modules, nothing added.
RUN printf '%s\n' \
        'package main' \
        'import (' \
        '    caddycmd "github.com/caddyserver/caddy/v2/cmd"' \
        '    _ "github.com/caddyserver/caddy/v2/modules/standard"' \
        ')' \
        'func main() { caddycmd.Main() }' > main.go \
    && go mod init caddy \
    && go get github.com/caddyserver/caddy/v2@v2.11.9 golang.org/x/net@v0.64.0 \
       github.com/klauspost/compress@v1.20.2 \
    && go mod tidy \
    && CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
       go build -trimpath -tags nobadger,nomysql,nopgx -ldflags '-s -w' -o /out/caddy .

# --- Stage 3: Caddy with the built files ------------------------------------
FROM caddy:2-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
# Alpine's security fixes released since the pinned base image was built, as the
# API image does with Ubuntu's: the image scan fails the pipeline on a HIGH or
# CRITICAL one that has a fix, and caddy:2-alpine's rebuild (the Dependabot digest
# bump) can lag Alpine by weeks (busybox CVE-2026-140044, OpenSSL CVE-2026-107494
# and CVE-2026-124709, in December 2026). Upgrades only, no new packages. This
# layer reflects Alpine's repository at build time, not the digest alone.
RUN apk upgrade --no-cache
COPY --from=caddy /out/caddy /usr/bin/caddy
# As the official image does: lets Caddy bind ports 80 and 443 without root.
RUN setcap cap_net_bind_service=+ep /usr/bin/caddy && caddy version
COPY --from=build /app/dist /srv
