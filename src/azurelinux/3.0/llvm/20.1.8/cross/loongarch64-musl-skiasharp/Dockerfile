# =============================================================================
# Image: dotnet-buildtools/prereqs:azurelinux-3.0-llvm-20.1.8-cross-loongarch64-musl-skiasharp
#
# SkiaSharp build image for the LoongArch musl target. It is an additive tag
# derived from the existing slim musl toolchain image; the slim tag itself is
# not modified.
#
# The .NET SDK is deliberately NOT installed here; the SkiaSharp workflow
# installs the version from the target source's global.json.
# =============================================================================

FROM ghcr.io/chenguohui/dotnet-buildtools-prereqs-docker:azurelinux-3.0-llvm-20.1.8-cross-loongarch64-musl

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

ARG ROOTFS_DIR=/crossrootfs/loongarch64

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

COPY fix-sysroot-symlinks.py /tmp/skiasharp/
COPY startup.sh /usr/local/bin/skiasharp-startup.sh
RUN chmod +x /usr/local/bin/skiasharp-startup.sh

# Add fontconfig-dev to the Alpine musl sysroot. The sysroot is Alpine 3.21.
ARG APK_STATIC_VERSION=2.14.13-r0
ARG APK_STATIC_SHA256=7c9a784c1c2544e71e3de83b6be62a6e2c3ae7749248425ff8561dfdbece3b08
ARG ALPINE_VERSION=3.21
RUN set -euo pipefail; \
    APK_DIR="$(mktemp -d)"; \
    curl -fSL --retry 5 --retry-delay 10 --retry-all-errors \
        --connect-timeout 20 --max-time 120 \
        -o "$APK_DIR/apk-tools-static.apk" \
        "https://dl-cdn.alpinelinux.org/alpine/v${ALPINE_VERSION}/main/x86_64/apk-tools-static-${APK_STATIC_VERSION}.apk"; \
    echo "${APK_STATIC_SHA256}  $APK_DIR/apk-tools-static.apk" | sha256sum -c -; \
    tar -xzf "$APK_DIR/apk-tools-static.apk" -C "$APK_DIR" sbin/apk.static; \
    chmod +x "$APK_DIR/sbin/apk.static"; \
    curl -fsSL -o "$ROOTFS_DIR/etc/apk/keys/alpine-devel@lists.alpinelinux.org-6165ee59.rsa.pub" \
        "https://alpinelinux.org/keys/alpine-devel@lists.alpinelinux.org-6165ee59.rsa.pub"; \
    curl -fsSL -o "$ROOTFS_DIR/etc/apk/keys/alpine-devel@lists.alpinelinux.org-61666e3f.rsa.pub" \
        "https://alpinelinux.org/keys/alpine-devel@lists.alpinelinux.org-61666e3f.rsa.pub"; \
    SSL_CERT_FILE=/etc/pki/tls/certs/ca-bundle.crt "$APK_DIR/sbin/apk.static" \
        -X "https://dl-cdn.alpinelinux.org/alpine/v${ALPINE_VERSION}/main" \
        -X "https://dl-cdn.alpinelinux.org/alpine/v${ALPINE_VERSION}/community" \
        --no-cache --root "$ROOTFS_DIR" --arch loongarch64 --no-scripts \
        add fontconfig-dev; \
    python3 /tmp/skiasharp/fix-sysroot-symlinks.py "$ROOTFS_DIR"; \
    rm -rf /tmp/skiasharp "$APK_DIR"

RUN set -euo pipefail; \
    CXX_VER=$(ls "$ROOTFS_DIR/usr/include/c++" | grep -E '^[0-9]' | sort -V | tail -1); \
    test -n "$CXX_VER"; \
    ln -sfn "$CXX_VER" "$ROOTFS_DIR/usr/include/c++/current"; \
    GCC_DIR=$(find "$ROOTFS_DIR/usr/lib/gcc" -maxdepth 3 -name crtbeginS.o -exec dirname {} \; | sort -V | tail -1); \
    test -n "$GCC_DIR"; \
    ACTUAL_TRIPLE=$(basename "$(dirname "$GCC_DIR")"); \
    if [ ! -e "$ROOTFS_DIR/usr/include/c++/current/loongarch64-alpine-linux-musl" ] \
       && [ -d "$ROOTFS_DIR/usr/include/c++/current/$ACTUAL_TRIPLE" ]; then \
        ln -s "$ACTUAL_TRIPLE" "$ROOTFS_DIR/usr/include/c++/current/loongarch64-alpine-linux-musl"; \
    fi; \
    test -f "$ROOTFS_DIR/usr/include/fontconfig/fontconfig.h"; \
    cat > /etc/skia-env <<EOF
export TOOLCHAIN_ARCH=loongarch64-alpine-linux-musl
export TOOLCHAIN_ARCH_SHORT=loong64
export TOOLCHAIN_ARCH_TARGET=loongarch64-alpine-linux-musl
export SYSROOT_PATH=$ROOTFS_DIR/usr
export SYSROOT_ROOT=$ROOTFS_DIR
export GCC_LIB_DIR=$GCC_DIR
export CC=clang
export CXX=clang++
EOF

WORKDIR /work

ENTRYPOINT [ "/usr/local/bin/skiasharp-startup.sh" ]
