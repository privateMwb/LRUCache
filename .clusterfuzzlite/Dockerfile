# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:15b76a159feea3dd1e05f0b9e6ebdd3417728f0649646af68dc3bbb719388df1

COPY . $SRC/LRUCachePro
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/LRUCachePro
