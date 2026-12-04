# =============================================================================
# Image: dotnet-buildtools/prereqs:azurelinux-3.0-llvm-22.1.8-cross-loongarch64-lns8
#
# Slim cross-compilation toolchain for building C/C++ code (for example SQLite)
# for LoongArch64 on Loongnix Server 8.4 (lns8, "old world" ABI, glibc 2.28).
#
# This image is a strict subset of
#   azurelinux-3.0-net10.0-cross-loongarch64-lns8
# The compiler, linker and sysroot are copied verbatim from that image, so
# binaries built here are byte-for-byte identical to binaries built with the
# full .NET cross image. The .NET/CI tooling (azure-cli, PowerShell, dotnet,
# node, the full LLVM install) is deliberately left out, which takes the image
# from ~6.3 GB down to the toolchain + sysroot only.
#
# The LLVM version in the tag refers to the Loongson LLVM fork, which is the
# only toolchain that can target the old-world ABI; upstream LLVM produces
# new-world binaries only. Use the lns23/musl images for the new-world ABI.
#
# Usage:
#   docker run --rm --user "$(id -u):$(id -g)" \
#       -v "$PWD:/work" -w /work \
#       <image> clang --target=loongarch64-linux-gnu \
#       --sysroot=/crossrootfs/loongarch64 ...
# =============================================================================

ARG ROOTFS_DIR=/crossrootfs/loongarch64

# ── Stage 1: file source only ────────────────────────────────────────────────
# BuildKit pulls the full .NET cross image, but none of its layers end up in
# the final image - only the paths copied below are taken from it.
FROM mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net10.0-cross-loongarch64-lns8 AS toolchain

# ── Stage 2: final slim image ────────────────────────────────────────────────
FROM mcr.microsoft.com/azurelinux/base/core:3.0

ARG ROOTFS_DIR

# Host-side tools needed by typical cross builds and by verification scripts:
#   bash/coreutils/findutils/grep/sed/awk - build and verification scripts
#   binutils                              - readelf/objdump/nm/strings/ar
#   tar/gzip/xz                           - source archives
#   make/patch/diffutils                  - Makefile-based third-party builds
#   autoconf/automake/libtool/m4          - autotools-based third-party builds
#   pkgconf                               - configure scripts using pkg-config
RUN tdnf update -y && \
    tdnf install -y \
        bash \
        coreutils \
        findutils \
        grep \
        sed \
        gawk \
        tar \
        gzip \
        xz \
        binutils \
        make \
        patch \
        diffutils \
        autoconf \
        automake \
        libtool \
        m4 \
        pkgconf && \
    tdnf clean all

# Same compiler binaries and clang resource directory as the full image.
# clang and lld are statically linked against LLVM, so libLLVM/libclang-cpp
# are deliberately not copied.
COPY --from=toolchain /usr/local/bin/clang-22 /usr/local/bin/clang-22
COPY --from=toolchain /usr/local/bin/lld /usr/local/bin/lld
COPY --from=toolchain /usr/local/lib/clang/22 /usr/local/lib/clang/22

# Same target sysroot as the full image (headers, glibc, GCC crt/libgcc,
# libc++ and the target-side runtime libraries).
COPY --from=toolchain $ROOTFS_DIR $ROOTFS_DIR

RUN ln -s clang-22 /usr/local/bin/clang && \
    ln -s clang /usr/local/bin/clang++ && \
    ln -s lld /usr/local/bin/ld.lld

ENV ROOTFS_DIR=$ROOTFS_DIR \
    GLIBC_EXPECTED=2.28 \
    PKG_CONFIG_PATH=$ROOTFS_DIR/usr/lib64/pkgconfig:$ROOTFS_DIR/usr/share/pkgconfig \
    PKG_CONFIG_SYSROOT_DIR=$ROOTFS_DIR
