FROM python:3.12-alpine@sha256:6d43704baacd1bfbe7c295d7f13079d5d8104ed33568873133f8fc69980419df
ARG VCS_REF=unknown
LABEL org.opencontainers.image.source="https://github.com/sherzod-prostaleev/avtotestuz" \
      org.opencontainers.image.revision="$VCS_REF"

# Same bargain as frontend/Dockerfile: the digest pin above makes the build
# reproducible and also stops it picking up an Alpine security fix on its own.
# CVE-2026-14456 (HIGH, openssl 3.5.7-r0 -> 3.5.8-r0) failed the CVE gate on
# 2026-08-27 while python:3.12-alpine still resolved to this very digest, so
# the packages are upgraded here until upstream rebuilds the tag.
#
# libuuid joined the list on 2026-09-05, the same way and for the same reason:
# util-linux 2.42-r0 -> 2.42.3-r0 closes seven HIGH findings (CVE-2026-53612,
# -53613, -53614, -76642, -78408, -78409, -78410), all of them mount(8) and
# nsenter(1) TOCTOU and privilege issues. Nothing in this image ever runs those
# programs -- the watcher is one Python process -- but the gate scans what is
# installed, not what is reachable, and the whole point of a policy gate is
# that it does not take our word for reachability. Cheaper to upgrade than to
# argue with, and the same daily-Trivy-refresh mechanism will do this again.
#
# busybox, busybox-binsh, ssl_client, musl, musl-utils and zlib joined on
# 2026-12-04: CVE-2026-140044 (busybox 1.37.0-r31 -> r32), CVE-2026-107891
# (musl 1.2.6-r2 -> r3) and CVE-2026-85091 (zlib 1.3.2-r0, fixed in r1; the
# 3.24 repo now serves 1.4-r0), all HIGH,
# all on the same pinned Alpine 3.24.1 base in both runtime images.
# krb5-libs followed the same day, once the gate got past the web image and
# reached this one: 1.22.2-r1 -> 1.22.3-r0 closes 16 HIGH findings (KDC and
# kadmind DoS / memory leaks, CVE-2026-107364, -112315..-112323, -118380,
# -119079, -40355, -40356, -71199). The watcher never runs a KDC or kadmind;
# the gate scans what is installed, as above.
#
# sqlite-libs joined on 2026-12-19: 3.53.2-r0 -> 3.54.1-r1 closes four HIGH
# findings (CVE-2026-119373, -119374, -119379, -119586: heap overflow, FTS5 and
# session corruption, .recover). The watcher keeps its delivery queue in
# SQLite (HUMO_QUEUE_DB), so unlike krb5 this library is used at run time.
#
# Named packages, not a blanket upgrade, so nothing else the base ships moves
# without being asked for.
RUN apk upgrade --no-cache libcrypto3 libssl3 libuuid \
      busybox busybox-binsh ssl_client musl musl-utils zlib krb5-libs sqlite-libs

WORKDIR /app
COPY requirements.txt requirements.lock ./
RUN pip install --disable-pip-version-check --no-cache-dir \
      --require-hashes -r requirements.lock
COPY watcher.py healthcheck.py ./

RUN addgroup -g 10001 -S watcher \
 && adduser -u 10001 -S -D -H -s /sbin/nologin -G watcher watcher \
 && mkdir -p /data \
 && chown watcher:watcher /data

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV HUMO_QUEUE_DB=/data/humo-queue.sqlite3
ENV HUMO_HEALTH_PORT=8088
USER watcher:watcher
EXPOSE 8088
HEALTHCHECK --interval=15s --timeout=5s --start-period=20s --retries=4 CMD ["python", "/app/healthcheck.py"]
CMD ["python", "-u", "watcher.py"]
