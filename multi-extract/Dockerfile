# The upstream image plus pending Debian security updates, the sidecar and init
# scripts, and supercronic for the sidecar's schedule. All three services run
# it. b1tw153-multiregion.yml passes OVERPASS_IMAGE as a build arg, so one
# variable picks the base for every service.
ARG OVERPASS_IMAGE=b1tw153/overpass-api:0.7.62.11-r22
FROM ${OVERPASS_IMAGE}

ARG SUPERCRONIC_VERSION=v0.2.52
ARG SUPERCRONIC_SHA1=ceb24d8f00dd413eae87e7ff0b3b10d065acbf98
USER root
# The upstream image lags Debian's security updates. Docker caches this layer,
# so new fixes arrive with a rebuild without the cache or a new OVERPASS_IMAGE.
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL --retry 5 -o /usr/local/bin/supercronic \
      "https://github.com/aptible/supercronic/releases/download/${SUPERCRONIC_VERSION}/supercronic-linux-amd64" \
 && echo "${SUPERCRONIC_SHA1}  /usr/local/bin/supercronic" | sha1sum -c - \
 && chmod +x /usr/local/bin/supercronic
USER overpass

COPY sidecar/ /scripts/
