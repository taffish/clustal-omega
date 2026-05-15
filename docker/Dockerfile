ARG CLUSTAL_OMEGA_VERSION=1.2.4
ARG DEBIAN_CLUSTALO_VERSION=1.2.4-7

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG CLUSTAL_OMEGA_VERSION
ARG DEBIAN_CLUSTALO_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            clustalo="${DEBIAN_CLUSTALO_VERSION}"; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    command -v clustalo >/dev/null; \
    clustalo --version | grep -Fx "${CLUSTAL_OMEGA_VERSION}" >/dev/null; \
    clustalo --help 2>&1 | grep -F "Usage: clustalo" >/dev/null; \
    ldd "$(command -v clustalo)" | grep -F "libargtable2" >/dev/null; \
    ldd "$(command -v clustalo)" | grep -F "libgomp" >/dev/null

RUN set -eux; \
    mkdir -p /tmp/clustalo-test; \
    cd /tmp/clustalo-test; \
    printf ">seq1\nMKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQANN\n>seq2\nMKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQANL\n>seq3\nGKTAYIAKQRQISFVKSHFSRQLDERVGLIEVQANN\n" > proteins.fa; \
    clustalo -i proteins.fa -o proteins.clu --outfmt=clu --force --threads=1 >/dev/null; \
    grep -F "CLUSTAL O(${CLUSTAL_OMEGA_VERSION})" proteins.clu >/dev/null; \
    grep -F "seq1" proteins.clu >/dev/null; \
    clustalo -i proteins.fa -o proteins.sto --outfmt=st --guidetree-out=proteins.dnd --distmat-out=proteins.dist --full --force --threads=1 >/dev/null; \
    grep -F "# STOCKHOLM" proteins.sto >/dev/null; \
    test -s proteins.dnd; \
    test -s proteins.dist; \
    cd /; \
    rm -rf /tmp/clustalo-test

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=clustal-omega
