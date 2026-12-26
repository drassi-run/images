# syntax=docker/dockerfile:1
ARG VP_VERSION=1.12

FROM ghcr.io/voidzero-dev/vite-plus:$VP_VERSION AS builder
WORKDIR /build
SHELL ["/bin/bash", "-c"]

ARG NODE_VERSION=24
RUN vp env install "$NODE_VERSION"
RUN set -eux; \
  rm -rf $VP_HOME/js_runtime/node/*.lock; \
  mv $VP_HOME/js_runtime/node/$NODE_VERSION* ./node;

FROM scratch
COPY --from=builder /build/node /

### Smoke test ###
# docker run -it --rm --mount type=image,source=drassi/node:24,target=/opt/node,readonly -w /opt/node fedora:44 bash
# export PATH=/opt/node/bin:$PATH
# npm config set prefix ~/.npm/packages
# npm install -g <package>
