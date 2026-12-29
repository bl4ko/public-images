FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine3.25@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS build
ARG WIREPROXY_COMMIT=e00074911d2e8b23bac6b74703fa1a2b522cff2b
ADD --checksum=${WIREPROXY_COMMIT} https://github.com/windtf/wireproxy.git?ref=${WIREPROXY_COMMIT} /src
WORKDIR /src
ENV GOFLAGS=-mod=mod GOTOOLCHAIN=local CGO_ENABLED=0
ARG TARGETOS TARGETARCH
RUN go get golang.org/x/net@v0.64.0 && \
    go test ./... && \
    GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -trimpath \
      -ldflags "-s -w -X main.version=${WIREPROXY_COMMIT}" \
      -o /out/wireproxy ./cmd/wireproxy && \
    go version -m /out/wireproxy

FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
LABEL org.opencontainers.image.source=https://github.com/bl4ko/public-images
COPY --from=build /out/wireproxy /usr/bin/wireproxy
ENTRYPOINT ["/usr/bin/wireproxy"]
CMD ["--config", "/etc/wireproxy/config"]
