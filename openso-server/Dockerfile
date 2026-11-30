FROM mcr.microsoft.com/dotnet/sdk:10.0.404-alpine3.24@sha256:0294f285d062afacc8b5f6d7febb0cd4ee879320e5585fa15f2f4ebf1feb9ba7 AS build
ARG OPENSO_VERSION=v0.4.3
ARG OPENSO_COMMIT=235f7f660d5c527aa36966f3e5c875d9051f14e0
ARG IMAGESHARP_VERSION=3.2.0
RUN apk add --no-cache git
WORKDIR /src
RUN git init -q . \
    && git fetch -q --depth 1 https://github.com/voicemxil/OpenSO.git "${OPENSO_COMMIT}" \
    && git checkout -q FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "${OPENSO_COMMIT}"
RUN csproj=TSOClient/FSO.Server.Core/FSO.Server.Core.csproj \
    && sed -i "s|Include=\"SixLabors.ImageSharp\" Version=\"3.1.11\"|Include=\"SixLabors.ImageSharp\" Version=\"${IMAGESHARP_VERSION}\"|" "$csproj" \
    && grep -q "Include=\"SixLabors.ImageSharp\" Version=\"${IMAGESHARP_VERSION}\"" "$csproj" \
    && dotnet restore "$csproj" -r linux-musl-x64 \
    && dotnet publish "$csproj" -c Release -r linux-musl-x64 --self-contained false --no-restore -o /app \
    && grep -q "\"SixLabors.ImageSharp/${IMAGESHARP_VERSION}\"" /app/FSO.Server.Core.deps.json \
    && printf '%s\n' "${OPENSO_VERSION}" > /app/version.txt \
    && chmod 0755 /app/FSO.Server.Core \
    && mkdir -p /app/log

FROM mcr.microsoft.com/dotnet/aspnet:10.0.15-alpine3.24@sha256:21c3f9798416cba4c0576a947c286231cb71ea2884896cb968253f5c9668f930
ENV DOTNET_ROOT=/usr/share/dotnet \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
RUN apk upgrade --no-cache \
    && apk add --no-cache bash cabextract coreutils curl icu-libs jq tzdata unzip \
    && addgroup -g 1000 openso \
    && adduser -u 1000 -G openso -h /app -H -D -s /sbin/nologin openso \
    && dotnet --list-runtimes | grep -q '^Microsoft.AspNetCore.App 10\.0\.15 ' \
    && dotnet --list-runtimes | grep -q '^Microsoft.NETCore.App 10\.0\.15 '
COPY --from=build --chown=1000:1000 /app /app
COPY --chmod=0755 entrypoint.sh /usr/local/bin/openso-entrypoint
COPY --chmod=0755 openso-fetch-tso /usr/local/bin/openso-fetch-tso
COPY config.template.json /etc/openso/config.template.json
RUN install -d -o 1000 -g 1000 /game /nfs
WORKDIR /app
USER 1000:1000
EXPOSE 9000 33101 34101 35101
ENTRYPOINT ["/usr/local/bin/openso-entrypoint"]
