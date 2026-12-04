# Slim LoongArch64 cross toolchain images

These images provide a C/C++ cross-compilation toolchain for LoongArch64 on top of an
Azure Linux 3.0 base. They are derived from the full .NET cross images
(`azurelinux-3.0-net10.0-cross-loongarch64-*`) but contain only:

- `clang`/`clang++` and `lld` (the same binaries as the full image),
- the clang resource directory (`/usr/local/lib/clang/<version>`),
- the target sysroot (`/crossrootfs/loongarch64`),
- the host tools needed by a typical `configure`/`make` build (`binutils`, `make`, `patch`,
  `autoconf`/`automake`/`libtool`/`m4`, `grep`/`sed`/`awk`, `findutils`, `tar`/`gzip`/`xz`,
  `pkgconf`, ...).

There is no .NET SDK/runtime, Azure CLI, PowerShell, Node.js or full LLVM installation.
They are intended for projects such as SQLitePCLRaw that cross-compile a native library on
linux-x64 and do not need the .NET build environment.

## Images

| Tag | Derived from | Compiler | Target | glibc baseline | Size |
|---|---|---|---|---|---|
| `azurelinux-3.0-llvm-22.1.8-cross-loongarch64-lns8` | `azurelinux-3.0-net10.0-cross-loongarch64-lns8` | Loongson LLVM fork 22.1.8 (`clang-22`) | lns8, old-world ABI | 2.28 | 963 MB |
| `azurelinux-3.0-llvm-20.1.8-cross-loongarch64-lns23` | `azurelinux-3.0-net10.0-cross-loongarch64-lns23` | upstream LLVM 20.1.8 (`clang-20`) | lns23, new-world ABI | 2.38 | 1.17 GB |
| `azurelinux-3.0-llvm-20.1.8-cross-loongarch64-musl` | `azurelinux-3.0-net10.0-cross-loongarch64-musl` | upstream LLVM 20.1.8 (`clang-20`) | musl, new-world ABI | n/a | 1.46 GB |

For reference, the full parent images are 6.3-6.6 GB each.

The full cross images remain the source of truth for the toolchain version. The slim images
copy `/usr/local/bin/clang-<version>`, `/usr/local/bin/lld`,
`/usr/local/lib/clang/<version>` and `/crossrootfs/loongarch64` verbatim, so a binary built
with a slim image is byte-for-byte identical to one built with the corresponding full image.

Note that the two ABI lines use different toolchains and are not interchangeable:

- the **old-world ABI** (lns8) can only be targeted by the Loongson LLVM fork;
- the **new-world ABI** (lns23, musl) can only be targeted by upstream LLVM.

## Building locally

The Dockerfiles use the full cross image as a build stage, so that tag must be available
locally under the `mcr.microsoft.com/dotnet-buildtools/prereqs` name used by the `FROM`
line. The lns8/lns23/musl tags are published to GHCR by this fork:

```bash
docker pull ghcr.io/chenguohui/dotnet-buildtools-prereqs-docker:azurelinux-3.0-net10.0-cross-loongarch64-lns23
docker tag  ghcr.io/chenguohui/dotnet-buildtools-prereqs-docker:azurelinux-3.0-net10.0-cross-loongarch64-lns23 \
            mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net10.0-cross-loongarch64-lns23

docker build \
    -f src/azurelinux/3.0/llvm/20.1.8/cross/loongarch64-lns23/Dockerfile \
    -t azurelinux-3.0-llvm-20.1.8-cross-loongarch64-lns23 \
    src/azurelinux/3.0/llvm/20.1.8/cross/loongarch64-lns23
```

The other two images are built the same way (`22.1.8/...loongarch64-lns8`,
`20.1.8/...loongarch64-musl`).

In CI, `.github/workflows/ghcr-publish.yml` builds these images after the full cross images
and rewrites the parent's `mcr.microsoft.com/dotnet-buildtools/prereqs` name to
`ghcr.io/<owner>/<repo>` via ImageBuilder's `--base-override-*` options, so the parents are
consumed from GHCR.

Building a slim image pulls the full parent (6.3-6.6 GB) even though only ~0.6-1.1 GB of it
is copied into the final image: Docker does not lazily fetch paths from another image.

## Verification

The images were checked against their full counterparts by building SQLite 3.54.0 with
`loongarch/build-so.sh` and hashing the resulting `libe_sqlite3.so`. The hashes match the
full-image builds exactly, and `verify-so.sh` reports the expected ABI flags, glibc baseline,
source id, stubs and compile options:

| Variant | `libe_sqlite3.so` SHA256 (full = slim) | ELF flags | libc |
|---|---|---|---|
| abi1 (lns8) | `7cc4a7b3bbd64c3d981caabd7c0b3518c31f07715530899970432a261f04bc59` | `0x3, OBJ-v0` | `libc.so.6` |
| abi2 (lns23) | `85892af684ec35a2089411bf305a4cfbfc8c37034f3fb1b94d4c5b849235692d` | `0x43, OBJ-v1` | `libc.so.6` |
| musl | `e934bc1bb3453c90121f82e00f60a2ad6ec98570506fa38662e4c7cc8c2bd6f2` | `0x43, OBJ-v1` | `libc.musl-loongarch64.so.1` |

To re-run the comparison, build the same source with the full image and the slim image and
compare `sha256sum libe_sqlite3.so`.

## Usage

The environment matches the full cross images: `ROOTFS_DIR=/crossrootfs/loongarch64` and
`clang`/`clang++`/`ld.lld` on `PATH`. SQLitePCLRaw's `loongarch/build-so.sh` works unchanged;
only point `IMAGE` in `loongarch/versions*.json` at the slim tag.

```bash
docker run --rm --user "$(id -u):$(id -g)" \
    -v "$PWD:/work" -w /work \
    -v "$PWD/.artifacts:/artifacts" \
    azurelinux-3.0-llvm-20.1.8-cross-loongarch64-lns23 \
    bash loongarch/build-so.sh 3.54.0 abi2 /artifacts/work
```

The old-world image needs the large code model for hand-written code
(`-mcmodel=large`, as documented in the full lns8 image); the target triple is
`loongarch64-linux-gnu` and the default ABI is `lp64`. The musl image uses
`loongarch64-linux-musl`; use `loongarch64-alpine-linux-musl` when the Alpine libc naming is
required by the build system.

## Versioning notes

- The LLVM version in the tag records the compiler inside the image. Do not move a tag to a
  different compiler version; add a new image/tag instead.
- The parent image tags are rebuilt continuously. Rebuilding a slim image after the parent
  changes can produce different binaries; pin the parent by digest if reproducibility
  across rebuilds matters.
- These images are not a replacement for the .NET cross images. .NET source builds still
  need the full images (cmake, python, node, azure-cli, ...).
