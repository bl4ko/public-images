FROM docker.io/prom/prometheus:v3.17.0@sha256:a6f2ddb4d32d78318cb4b13444db5bc15121785be19b74599ae1067a9a20761c AS prometheus
FROM docker.io/prom/alertmanager:v0.35.1@sha256:4e3d029e69c7f61dd53a2b31a3dc427a2b81736cffca185c0854075e07969e36 AS alertmanager
FROM docker.io/grafana/loki:3.7.11@sha256:4c86f2ad5003304c8da84d29da2279b04eb999d716f8089c88e4fa4a44b0781e AS loki
FROM docker.io/grafana/alloy:v1.23.0@sha256:b209f37fad4426ba7ce4bc9911a5b4db3d369502543558845c7d3699fd48fb74 AS alloy

FROM ghcr.io/bl4ko/ci-tools:v1.23.7@sha256:02b882746ea56d6d19b5f3e704c08a1a54df8f72189bdb0c255d4a7ee055567f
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
