# =============================================================================
# Image: dotnet-buildtools/prereqs:azurelinux-3.0-llvm-22.1.8-cross-loongarch64-lns8-skiasharp
#
# SkiaSharp ABI1.0 build image. It is an additive tag derived from the existing
# slim lns8 toolchain image; the slim tag itself is not modified, so existing
# consumers are unaffected.
#
# Added on top of the slim image:
#   - host tools needed by Cake / Skia / HarfBuzz (which, ragel, gtk-doc,
#     gettext, ninja, python3, git, curl, archive tools)
#   - fontconfig/freetype/expat in the lns8 sysroot
#   - /etc/skia-env + a startup entrypoint
#
# The .NET SDK is deliberately NOT installed here; the SkiaSharp workflow
# installs the version from the target source's global.json.
# =============================================================================

FROM ghcr.io/chenguohui/dotnet-buildtools-prereqs-docker:azurelinux-3.0-llvm-22.1.8-cross-loongarch64-lns8

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

ARG ROOTFS_DIR=/crossrootfs/loongarch64

# The slim image already has autoconf/automake/libtool/m4/pkgconf.
# llvm provides llvm-strip: the host GNU binutils cannot parse LoongArch ELF,
# and the SkiaSharp build strips the target libraries before packaging.
RUN tdnf update -y && \
    tdnf install -y \
        which \
        gtk-doc \
        gettext \
        ragel \
        ninja-build \
        llvm \
        python3 \
        git \
        curl \
        libarchive \
        p7zip \
        zstd \
        cpio \
        ca-certificates && \
    tdnf clean all && \
    ln -sf /usr/bin/7za /usr/local/bin/7z

COPY install-rpms.py fix-sysroot-symlinks.py fontconfig-packages.txt /tmp/skiasharp/
COPY startup.sh /usr/local/bin/skiasharp-startup.sh
RUN chmod +x /usr/local/bin/skiasharp-startup.sh

# Add fontconfig (+ freetype/expat headers) to the lns8 sysroot.
RUN set -euo pipefail; \
    python3 /tmp/skiasharp/install-rpms.py \
        --repo "https://pkg.loongnix.cn/loongnix-server/8.4/BaseOS/loongarch64/release" \
        --repo "https://pkg.loongnix.cn/loongnix-server/8.4/AppStream/loongarch64/release" \
        --rootfsdir "$ROOTFS_DIR" \
        --packages $(grep -vE '^\s*(#|$)' /tmp/skiasharp/fontconfig-packages.txt) \
    && python3 /tmp/skiasharp/fix-sysroot-symlinks.py "$ROOTFS_DIR" \
    && rm -rf /tmp/skiasharp

# C++ header aliases, GCC_LIB_DIR and /etc/skia-env.
RUN set -euo pipefail; \
    CXX_VER=$(ls "$ROOTFS_DIR/usr/include/c++" | grep -E '^[0-9]' | sort -V | tail -1); \
    test -n "$CXX_VER"; \
    ln -sfn "$CXX_VER" "$ROOTFS_DIR/usr/include/c++/current"; \
    GCC_DIR=$(find "$ROOTFS_DIR/usr/lib/gcc" -maxdepth 3 -name crtbeginS.o -exec dirname {} \; | sort -V | tail -1); \
    test -n "$GCC_DIR"; \
    ACTUAL_TRIPLE=$(basename "$(dirname "$GCC_DIR")"); \
    if [ ! -e "$ROOTFS_DIR/usr/include/c++/current/loongarch64-linux-gnu" ] \
       && [ -d "$ROOTFS_DIR/usr/include/c++/current/$ACTUAL_TRIPLE" ]; then \
        ln -s "$ACTUAL_TRIPLE" "$ROOTFS_DIR/usr/include/c++/current/loongarch64-linux-gnu"; \
    fi; \
    test -f "$ROOTFS_DIR/usr/include/fontconfig/fontconfig.h"; \
    { test -e "$ROOTFS_DIR/usr/lib64/libfontconfig.so" || test -e "$ROOTFS_DIR/usr/lib/libfontconfig.so"; }; \
    cat > /etc/skia-env <<EOF
export TOOLCHAIN_ARCH=loongarch64-linux-gnu
export TOOLCHAIN_ARCH_SHORT=loong64
export TOOLCHAIN_ARCH_TARGET=loongarch64-linux-gnu
export SYSROOT_PATH=$ROOTFS_DIR/usr
export SYSROOT_ROOT=$ROOTFS_DIR
export GCC_LIB_DIR=$GCC_DIR
export CC=clang
export CXX=clang++
EOF

WORKDIR /work

ENTRYPOINT [ "/usr/local/bin/skiasharp-startup.sh" ]
