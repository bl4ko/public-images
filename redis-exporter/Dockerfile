FROM docker.io/oliver006/redis_exporter:v1.101.0-alpine@sha256:74dea2ac021432be0642ab212613fd4fd3576987dc8137960779d3ab4d60d697 AS exporter

FROM docker.io/library/alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
RUN apk upgrade --no-cache
COPY --from=exporter /redis_exporter /redis_exporter
USER 59000:59000
EXPOSE 9121/tcp
ENTRYPOINT ["/redis_exporter"]
