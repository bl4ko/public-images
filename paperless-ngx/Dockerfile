FROM ghcr.io/paperless-ngx/paperless-ngx:2.20.13@sha256:4b05bcd28e6923768000b5d247cbf2c66fd49bdc3f3b05955bd4f6790a638b01

RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr-slv \
    && rm -rf /var/lib/apt/lists/*
