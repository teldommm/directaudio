# DirectAudio build

DirectAudio by The412Banner (https://github.com/The412Banner/directaudio)

On 2026-12-18 the driver and README were updated to use DIRECT_AUDIO_* in place of WINLITE_AUDIO_DIRECT_* for all 18 environment variables. No audio algorithms were changed. The driver is licensed under LGPL-2.1-or-later. See COPYING, NOTICE and AUTHORS.

The source bundle DirectAudio-source.zip contains the updated driver, both build workflows and the Wine 9 overlay.

- [DirectAudio sources](https://github.com/teldommm/directaudio/tree/3971f00de6f686b54152e94f735615679e0f8e2b)
- [Wine 9 sources](https://github.com/teldommm/wine/tree/6a57aded9ac5d1d4ed42dbc4fc098f36da4facbf)
- [Wine 11 sources](https://github.com/teldommm/proton-wine/tree/30f90311f05948439a4bce66ca3cef9384c38b8d)

Built with Android NDK r27d, API 28 and bylaws LLVM MinGW 20250920. Both builds use ARM64EC, AArch64 and i386. The Unix libraries link against ntdll.so from the corresponding Proton 9.0 and 11.0-2 ARM64EC packages. The linker uses -Wl,-z,max-page-size=16384. Both PE drivers and the Unix library were compiled from source and stripped with llvm-strip. The included CI workflows build the full dependencies from the Wine branches.

## SHA-256

- directaudio-wine11-arm64ec.zip `702d9d768fb8c9bf00fcff6ec637acd68bda71ccb1f51b27401137c48c116cad`

- directaudio-wine9-arm64ec.zip `04a4bce309ce8ec8c3c2a7b6398ae6e141fa22dee898beba2da2fcc97ceb1903`
