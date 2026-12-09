## Installation notes

### Windows (`gltron-windows-*.zip`)
- Unpack the ZIP and run `bin\gltron.exe`.
- This is a 32-bit (Win32) build. If Windows reports a missing `VCRUNTIME140.dll` or `MSVCP140.dll`, install the [Microsoft Visual C++ 2015-2022 Redistributable (x86)](https://aka.ms/vs/17/release/vc_redist.x86.exe).

### macOS (`gltron-macos-arm64-*.zip`)
- Apple Silicon (arm64) only; Intel Macs are not supported.
- The app is ad-hoc signed and **not notarized**, so Gatekeeper blocks it on first launch. Unzip it, then right-click `GLtron.app` and choose **Open**, and confirm. Alternatively run:
  ```sh
  xattr -dr com.apple.quarantine GLtron.app
  ```

### Linux (`gltron-linux-x86_64-*.tar.gz`)
- Built on Ubuntu 24.04 (x86_64, glibc 2.39). It runs on Ubuntu 24.04+, Debian 13 and similarly recent distributions; older systems need to build from source.
- The binary is dynamically linked against SDL 1.2, SDL_sound, libpng and OpenGL, so install them first. On Ubuntu 24.04+ / Debian 13:
  ```sh
  sudo apt install libsdl1.2debian libsdl-sound1.2 libpng16-16t64 libglu1-mesa
  ```
- Unpack and run from the extracted folder:
  ```sh
  tar xzf gltron-linux-x86_64-*.tar.gz
  cd gltron-linux-x86_64-*/
  ./gltron
  ```
- Other distributions may need to build from source; see [BUILDING.md](https://github.com/kubrick06010/gltron/blob/master/BUILDING.md).

### Verifying downloads
Checksums are in `SHA256SUMS.txt`:
```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```
