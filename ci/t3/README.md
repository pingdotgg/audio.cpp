# T3 Code builds

T3 Code downloads the C API library from this fork's releases for local speech synthesis.
Upstream's release builds do not fit it:

- Linux builds run on `ubuntu-latest`, so they need the newest glibc (2.43 as of v0.9.4) and
  fail to load on Ubuntu 24.04, Debian 12, and older.
- The Windows Vulkan build links `vulkan-1.dll`, so it fails to load on machines without a GPU
  driver instead of falling back to the CPU.
- OpenMP adds `libgomp`, which minimal Linux installs lack.

The `T3 release` workflow builds the library the way transcribe.cpp builds its own:

- Linux x64 and arm64 inside `manylinux_2_28`, so the library loads on glibc 2.28 and newer.
  `build-linux-lib.sh` fails the build if any library needs a newer glibc, or links
  `libgomp` or `libatomic`.
- Linux and Windows x64 with `ENGINE_ENABLE_CPU_ALL_VARIANTS`, which builds ggml's Vulkan backend
  and one CPU backend per CPU generation as plugins. Hosts without a Vulkan loader or GPU skip
  the Vulkan plugin and run on the CPU.
- Windows ARM64 with clang, which ggml requires for ARM CPU kernels. ggml has no Windows ARM
  variant list, so the fork's `ENGINE_ENABLE_BACKEND_PLUGINS` option keeps Vulkan a plugin with one
  CPU backend targeting `armv8.2-a+dotprod+fp16`, which every Windows 11 ARM CPU supports.
- OpenMP off everywhere.
- eSpeak-ng linked in (`AUDIOCPP_STATIC_ESPEAK`) for the families that phonemize with it, such as
  Kokoro, Piper, and Kitten TTS. Its data package and source archive are published once per
  release; T3 Code downloads the data with those models and points
  `AUDIOCPP_ESPEAK_DATA` and `AUDIOCPP_ESPEAK_CACHE` at its own state directory. Windows ARM64
  builds eSpeak with MSVC, since eSpeak's static build is only validated with it on Windows.

To update from upstream, merge `upstream/main` into a branch off `t3/portable-builds` and open it as a pull request
here, so every commit T3 Code has shipped stays on the branch. Build the macOS library locally and run T3 Code's
local voices against it before releasing.

To release, in this order. Nothing is uploaded by hand, and each step checks the provenance of the files it takes from
the one before:

1. Merge the change into `t3/portable-builds` with a merge commit and run `T3 release` there with a tag such as
   `t3-2026.11.15`. It builds all six platforms and publishes them as a prerelease, with unsigned Windows libraries.
2. In T3 Code, pin the tag, the source commit and both Windows digests in `.github/workflows/sign-audio-cpp.yml`, merge,
   and run `Sign audio.cpp for Windows`. Windows Smart App Control can block unsigned DLLs, and the Azure signing
   secrets exist only there.
3. Run `T3 signed release` here with the tag and the id of the signing run. It publishes `<tag>-signed`.

Then pin the `-signed` archives and their SHA-256 hashes in T3 Code's `packages/audio-cpp/src/runtime.ts`; its CI
accepts only files this repository's `T3 signed release` published. Releases stay published, since older T3 Code builds
download the ones they pin.

To try a Linux build locally:

```sh
docker run --rm -v "$PWD":/src -w /src quay.io/pypa/manylinux_2_28_aarch64 \
  bash ci/t3/build-linux-lib.sh 0.0.0-local audio-local-lib-linux-arm64-vulkan.tar.gz
```
