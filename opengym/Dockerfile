ARG BUILD_FROM=ghcr.io/hassio-addons/base:21.1.1@sha256:862209aff748649e600fc995449849739edc9777e28ffd0b24cf37bc4f39e9fd

# Upstream OpenGym release to package. Keep this in sync with the first three
# parts of the app version in config.yaml (e.g. upstream 1.4.6 -> app 1.4.6.1).
# The digests pin the multi-arch manifests; Renovate updates both parts.
ARG OPEN_GYM_VERSION=1.4.7

# hadolint ignore=DL3006
FROM ghcr.io/duartesantos8/opengym-api:${OPEN_GYM_VERSION}@sha256:a3ce0f7d77d6b7f5a4bc4388b366094621eb22ada1c0c49b8611af750fe89fb7 AS api-src
# hadolint ignore=DL3006
FROM ghcr.io/duartesantos8/opengym-web:${OPEN_GYM_VERSION}@sha256:082c6734871eed56d9f870cc6184d7bbf40e0e790cf2d151912bf0139f6ea681 AS web-src
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Setup base
RUN \
    apk add --no-cache \
        nginx \
        jq \
        curl \
        nodejs-current

# Alpine 3.24 keeps Node 24 in `nodejs` and Node 26 in `nodejs-current`.
# Upstream builds its API with Node 26, so ship the same major version to stop
# drifting from what the API is actually tested against.

# Copy root filesystem (S6 services and nginx configuration only)
COPY rootfs /

# Copy the API and frontend data from the pinned upstream images. There is no
# local copy of the app, so the image cannot drift from OPEN_GYM_VERSION.
COPY --from=api-src /app /app
COPY --from=web-src /usr/share/nginx/html /usr/share/nginx/html

# The exercise stills and animations are licensed to OpenGym by Gym visual and
# are not AGPL. Keep the notice next to the media in the published image.
COPY MEDIA-NOTICE.md /usr/share/nginx/html/exercise-media/NOTICE.md

# Ensure the runtime data directory exists. /data itself is mounted by Home
# Assistant; everything the API persists lives below it.
RUN mkdir -p /data/uploads

# Health check - check API
HEALTHCHECK CMD ["curl", "--fail", "http://127.0.0.1:3000/api/health"]

# Build arguments
ARG BUILD_ARCH=amd64
ARG BUILD_DATE=unknown
ARG BUILD_DESCRIPTION="Self-hosted gym & body-weight tracker"
ARG BUILD_NAME="OpenGym"
ARG BUILD_REF=dev
ARG BUILD_REPOSITORY=giannello/opengym-ha
ARG BUILD_VERSION=dev

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="app" \
    io.hass.url="https://github.com/${BUILD_REPOSITORY}" \
    io.hass.version=${BUILD_VERSION} \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="OpenGym Apps" \
    org.opencontainers.image.authors="Giuseppe Iannello <giuseppe.iannello@brokenloop.net>" \
    org.opencontainers.image.licenses="AGPL-3.0-or-later" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.url="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/opengym/DOCS.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.ref.name="${BUILD_VERSION}" \
    org.opencontainers.image.version=${BUILD_VERSION}
