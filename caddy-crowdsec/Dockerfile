FROM caddy:2.11.9-builder-alpine@sha256:9b3b78b3c3217d80a9c3b1ed0bef225f88a08b13b6ab49d2acb9c25236ce2d8b AS builder

RUN xcaddy build \
    --with github.com/mholt/caddy-l4@v0.1.3 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/http@v0.15.2 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/appsec@v0.15.2

FROM caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
RUN apk upgrade --no-cache
