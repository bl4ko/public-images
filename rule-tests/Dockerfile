FROM docker.io/prom/prometheus:v3.16.0@sha256:e04987641b57704f408e31f6373ba4138ecf27cb4a165d24aabb6c38fddd0f06 AS prometheus
FROM docker.io/prom/alertmanager:v0.35.1@sha256:4e3d029e69c7f61dd53a2b31a3dc427a2b81736cffca185c0854075e07969e36 AS alertmanager
FROM docker.io/grafana/loki:3.7.11@sha256:4c86f2ad5003304c8da84d29da2279b04eb999d716f8089c88e4fa4a44b0781e AS loki
FROM docker.io/grafana/alloy:v1.22.1@sha256:74a1164f67d9ca7aa08e2d83cbe757bfcc1347376f89b90ac41ab1b668881ee9 AS alloy

FROM ghcr.io/bl4ko/ci-tools:v1.22.7@sha256:a31324f9434c3a548573e6ef37cb9fc0073ac0e3de977deb0fbae22d8a49ecea
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3-yaml \
 && rm -rf /var/lib/apt/lists/*
COPY --from=prometheus /bin/promtool /usr/local/bin/
COPY --from=alertmanager /bin/alertmanager /bin/amtool /usr/local/bin/
COPY --from=loki /usr/bin/loki /usr/local/bin/
COPY --from=alloy /usr/bin/alloy /usr/local/bin/
RUN promtool --version \
 && alertmanager --version \
 && amtool --version \
 && loki -version \
 && alloy --version \
 && python3 -I -c 'import yaml'
USER 1001
