FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine3.25@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS build
# renovate-commit: datasource=github-tags depName=glanceapp/glance
ARG GLANCE_VERSION=v0.8.8
ARG GLANCE_COMMIT=53aec7f392ca72143870dcb45526ec7c80a68f32
ADD --checksum=${GLANCE_COMMIT} https://github.com/glanceapp/glance.git?ref=${GLANCE_VERSION} /src
WORKDIR /src
ENV GOFLAGS=-mod=mod GOTOOLCHAIN=local CGO_ENABLED=0
ARG TARGETOS TARGETARCH
RUN go get golang.org/x/net@v0.64.0 github.com/andybalholm/brotli@v1.2.7 github.com/klauspost/compress@v1.20.5 && \
    GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -trimpath \
      -ldflags "-s -w -X github.com/glanceapp/glance/internal/glance.buildVersion=${GLANCE_VERSION}" \
      -o /out/glance . && \
    go version -m /out/glance

FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
WORKDIR /app
COPY --from=build /out/glance .
EXPOSE 8080/tcp
ENTRYPOINT ["/app/glance", "--config", "/app/config/glance.yml"]
