# Pin the Caddy version for stability
# Dec 06 2026
ARG CADDY_VERSION=2.11.9

FROM caddy:${CADDY_VERSION}-builder AS builder

# renovate: datasource=github-releases depName=lucaslorentz/caddy-docker-proxy
ARG CADDYDOCKERPROXY_VERSION=v2.13.1
# Mar 23 2026 (no tagged release for latest commits)
ARG CLOUDFLAREDNS_VERSION=a8737d0
#ARG CROWDSECBOUNCERHTTP_VERSION=v0.10.1
# renovate: datasource=github-releases depName=porech/caddy-maxmind-geolocation
ARG MAXMINDGEOLOCATION_VERSION=v1.0.1

RUN xcaddy build \
    --with github.com/lucaslorentz/caddy-docker-proxy/v2@${CADDYDOCKERPROXY_VERSION} \
    --with github.com/caddy-dns/cloudflare@${CLOUDFLAREDNS_VERSION} \
#    --with github.com/hslatman/caddy-crowdsec-bouncer/http@${CROWDSECBOUNCERHTTP_VERSION} \
    --with github.com/porech/caddy-maxmind-geolocation@${MAXMINDGEOLOCATION_VERSION}

FROM caddy:${CADDY_VERSION}-alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

CMD ["caddy", "docker-proxy"]
