# The upstream image plus pending Debian security updates and this deployment's
# scripts. Both services run it. b1tw153.yml passes OVERPASS_IMAGE as a build
# arg, so one variable picks the base for every service.
ARG OVERPASS_IMAGE=b1tw153/overpass-api:0.7.62.11-r22
FROM ${OVERPASS_IMAGE}

# The upstream image lags Debian's security updates. Docker caches this layer,
# so new fixes arrive with a rebuild without the cache or a new OVERPASS_IMAGE.
USER root
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*
USER overpass

COPY scripts/ /scripts/
