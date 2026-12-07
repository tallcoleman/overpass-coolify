# The upstream image plus the sidecar and init scripts, and supercronic for the
# sidecar's schedule. b1tw153-multiregion.yml passes OVERPASS_IMAGE as a build
# arg, so one variable picks the base for every service.
ARG OVERPASS_IMAGE=b1tw153/overpass-api:0.7.62.11-r22
FROM ${OVERPASS_IMAGE}

ARG SUPERCRONIC_VERSION=v0.2.52
ARG SUPERCRONIC_SHA1=ceb24d8f00dd413eae87e7ff0b3b10d065acbf98
USER root
RUN curl -fsSL --retry 5 -o /usr/local/bin/supercronic \
      "https://github.com/aptible/supercronic/releases/download/${SUPERCRONIC_VERSION}/supercronic-linux-amd64" \
 && echo "${SUPERCRONIC_SHA1}  /usr/local/bin/supercronic" | sha1sum -c - \
 && chmod +x /usr/local/bin/supercronic
USER overpass

COPY sidecar/ /scripts/
