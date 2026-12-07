FROM docker.io/prom/prometheus:v3.16.0@sha256:e04987641b57704f408e31f6373ba4138ecf27cb4a165d24aabb6c38fddd0f06 AS prometheus
FROM docker.io/prom/alertmanager:v0.35.1@sha256:4e3d029e69c7f61dd53a2b31a3dc427a2b81736cffca185c0854075e07969e36 AS alertmanager
FROM docker.io/grafana/loki:3.7.11@sha256:4c86f2ad5003304c8da84d29da2279b04eb999d716f8089c88e4fa4a44b0781e AS loki
FROM docker.io/grafana/alloy:v1.22.0@sha256:9acc2529bc1edb7f5b2bd801dd8334ebc80c158e3a9e5526ecd7c9a273d43189 AS alloy

FROM ghcr.io/bl4ko/ci-tools:v1.22.4@sha256:56d29a6a62fbb59924b3015bb12a9bfd6d865acfcb34abe4e666c57d8c5adb4f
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
