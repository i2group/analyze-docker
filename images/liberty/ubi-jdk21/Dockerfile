# syntax=docker/dockerfile:1.3
# i2, i2 Group, the i2 Group logo, and i2group.com are trademarks of N.Harris Computer Corporation.
# © N.Harris Computer Corporation (2022-2024)
#
# SPDX short identifier: MIT

# Dynamic labels passed at build time into global-scope
# revision = CI build number or 'dev' for local builds
ARG revision
# version = image version = name of the directory this Dockerfile is in
ARG version

# Inspired by: https://github.com/OpenLiberty/ci.docker
# Original copyright:
## Copyright 2022-2024 IBM Corporation and others
## This product includes software developed at
## The Open Liberty Project (https://openliberty.io/).

# Semeru 21.0.13 (OpenJ9 0.63.0), which the Open Liberty image ships, crashes Liberty with a fatal
# JIT inliner assertion, and no fixed Semeru has been released. Liberty runs on Eclipse Temurin
# (HotSpot) instead, which has the same Java security fixes without the OpenJ9 JIT.
FROM eclipse-temurin:21-jre-ubi9-minimal AS jre

FROM icr.io/appcafe/open-liberty:full-java21-openj9-ubi-minimal

# Bring global-scope args into the build stage
ARG revision
ARG version

LABEL maintainer="i2 Group" \
  version="${version}" \
  name="Open Liberty" \
  summary="Image for Open Liberty with Eclipse Temurin JDK 21 and Red Hat's UBI" \
  revision="${revision}" \
  description="This image contains the Open Liberty runtime with Eclipse Temurin JDK 21 and Red Hat's UBI as the base OS.  For more information on this image please see https://github.com/OpenLiberty/ci.docker#building-an-application-image" \
  license="MIT"

COPY --chmod=755 --chown=1001:0 docker-entrypoint.sh /opt/docker-entrypoint.sh
COPY --chmod=755 --chown=1001:0 environment.sh /opt/environment.sh
COPY --chmod=755 --chown=1001:0 cert_tools.sh /opt/cert_tools.sh

USER root

# Replace the base image's Semeru JRE and its OpenJ9 shared class cache. The base image's JVM
# options are OpenJ9-only; MaxRAMPercentage keeps OpenJ9's default heap of 75% of a container's
# memory limit (HotSpot's default is 25%).
RUN rm -rf /opt/java/openjdk /opt/java/.scc
COPY --from=jre /opt/java/openjdk /opt/java/openjdk
ENV JAVA_VERSION="" \
  JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75" \
  OPENJ9_JAVA_OPTIONS="" \
  OPENJ9_SCC="false"

RUN microdnf -y --refresh install \
    jq \
    rsync \
  && microdnf clean all

USER 1001

EXPOSE 9080 9443

ENTRYPOINT ["/opt/docker-entrypoint.sh"]
CMD ["/opt/ol/wlp/bin/server", "run", "defaultServer"]
