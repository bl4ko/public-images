FROM docker.io/clickhouse/clickhouse-server:26.12.11.7@sha256:b9d66949963a8cee6384a1f2640d96b6de44db53307a69475f790efc08bdc1bb AS clickhouse

FROM gcr.io/distroless/base-nossl-debian13:nonroot@sha256:a6d287ece9070d33e24682f426e24c95f3ee30ca5a5ffc0826d6be87aba0441b AS base

FROM --platform=$BUILDPLATFORM docker.io/library/golang:1.27.5-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS build
ARG TARGETARCH
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 GOOS=linux GOARCH=$TARGETARCH go build -trimpath -ldflags='-s -w' -o /out/usr/local/bin/clickhouse .
COPY --from=base /etc/passwd /etc/group /out/etc/
COPY --from=clickhouse /etc/clickhouse-server/config.xml /etc/clickhouse-server/users.xml /out/etc/clickhouse-server/
COPY --from=clickhouse /etc/clickhouse-client/config.xml /out/etc/clickhouse-client/
RUN echo 'clickhouse:x:101:101:clickhouse:/var/lib/clickhouse:/sbin/nologin' >> /out/etc/passwd \
 && echo 'clickhouse:x:101:' >> /out/etc/group \
 && mkdir -p /out/etc/clickhouse-server/config.d /out/etc/clickhouse-server/users.d /out/var/lib/clickhouse \
 && chown 0:0 /out/etc/clickhouse-server/*.xml && chmod 0644 /out/etc/clickhouse-server/*.xml /out/etc/clickhouse-client/config.xml \
 && chown 101:101 /out/var/lib/clickhouse && chmod 0750 /out/var/lib/clickhouse

FROM base
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
COPY --from=build /out/ /
COPY --from=clickhouse /usr/bin/clickhouse /usr/bin/clickhouse
ENV TZ=UTC
USER 101:101
WORKDIR /
EXPOSE 8123 9000
VOLUME /var/lib/clickhouse
ENTRYPOINT ["/usr/local/bin/clickhouse"]
CMD ["server", "--config-file=/etc/clickhouse-server/config.xml"]
