FROM ghcr.io/astral-sh/uv:0.13.10@sha256:a3ea1357342c1a4bf9a0c53a3deb1b55379aefa037338d8113d5771efa01774f AS uv

FROM docker.io/library/ubuntu:24.04@sha256:541f4bc68ba6724c7bbf055e3f8e9fd1be134f690a5521a22e7904249ed82f09
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
ARG DEBIAN_FRONTEND=noninteractive
ARG PLAYWRIGHT_VERSION=1.64.1
COPY --from=uv /uv /uvx /usr/local/bin/
RUN apt-get update -q \
 && apt-get install -y -q --no-install-recommends \
      postgresql-16 postgresql-16-postgis-3 \
      tesseract-ocr tesseract-ocr-slv \
      python3.12 python3.12-dev python3-venv \
      build-essential libpq-dev git ca-certificates curl locales \
      libasound2t64 libatk-bridge2.0-0t64 libatk1.0-0t64 libatspi2.0-0t64 \
      libcairo2 libcups2t64 libdbus-1-3 libdrm2 libgbm1 libglib2.0-0t64 \
      libnspr4 libnss3 libpango-1.0-0 libx11-6 libxcb1 libxcomposite1 \
      libxdamage1 libxext6 libxfixes3 libxkbcommon0 libxrandr2 \
      fonts-liberation fonts-dejavu-core \
 && rm -rf /var/lib/apt/lists/* \
 && groupadd -g 65532 nonroot \
 && useradd -u 65532 -g 65532 -M -d /tmp -s /bin/sh nonroot \
 && mkdir -p /opt/playwright /work \
 && PLAYWRIGHT_BROWSERS_PATH=/opt/playwright uvx --python python3.12 --from "playwright==${PLAYWRIGHT_VERSION}" playwright install chromium \
 && printf '%s' "${PLAYWRIGHT_VERSION}" > /opt/playwright/.pw-ver \
 && chmod -R a+rX /opt/playwright \
 && chown -R 65532:65532 /opt/playwright /work
ENV PATH="/usr/lib/postgresql/16/bin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
    PLAYWRIGHT_BROWSERS_PATH="/opt/playwright" \
    HOME="/tmp" \
    LC_ALL="C.UTF-8" \
    LANG="C.UTF-8"
USER 65532:65532
WORKDIR /work
