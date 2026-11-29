# LG V30 (joan) vendor files

Vendor inputs for the experimental
[LineageOS 24.0 / Android 17 mainline port](https://github.com/kernel86-64/android_device_lge_joan).
Status updated 2026-11-29; hardware validation is on H930DS with Linux 7.3.
This repository contains firmware and proprietary userspace, not kernel modules
or the source-built joan AIDL services.

## Contents and installation

| Path | Purpose |
|---|---|
| `proprietary/vendor/firmware` | Board firmware, including camera actuator and Wi-Fi inputs |
| `radio/` | Legacy Qualcomm radio userspace used by qcrild/netmgrd and QRTR |
| `adreno/` | Working Adreno 540 EGL/GLES/Vulkan/gralloc userspace for KGSL/ION |
| `proprietary/vendor/bin/qseecomd` and listener libraries | QSEE/RPMB/SSD/time/filesystem/GPFS/QISL/SPL/request-cancel listeners |
| `proprietary/vendor/lib64/hw/{gatekeeper,fingerprint}.msm8998.so` | Legacy TrustZone HALs wrapped by the device tree's AIDL services |

The device product includes `joan-vendor.mk`, `radio/radio-vendor.mk` and
`adreno/adreno-vendor.mk`. The Adreno `Android.bp` installs
`joan-legacy-gralloc.xml` into `/vendor/etc/vintf/manifest/`. It declares
allocator 2.0 and mapper 2.1 only once: **do not also merge this fragment into
`DEVICE_MANIFEST_FILE`**. Duplicate instances invalidate the entire device
manifest and break unrelated KeyMint, keystore and Power HAL registration.

KGSL, ION, QSEECom, FPC and SG modules are built from kernel/device/module
sources. Graphics/TZ boot scripts, init rules and the hardware Gatekeeper and
fingerprint AIDL wrappers belong to the device tree. Cameras use its
`camera.joan` source wrapper and supplied libcamera prebuilts.

## Current validation and limitations

The current test phone boots a complete incrementally built ZIP without
scratch/overlayfs. Adreno GLES/Vulkan, audio, cameras, Wi-Fi, modem registration,
QSEE listeners and hardware PIN verification have worked. GNSS and hardware
Android KeyMint/attestation are not completed ports; IMS/VoLTE, USB-C role
switching and long-term power/stability still need work. Random reboots remain
under investigation. Fingerprint hardware unavailable on contact is being
investigated on a handset with a known intermittent flex issue; it is not proof
of a bad blob or proof of a physical fault by itself.

The `gnss/` integration supplies the standard GNSS 2.1 HAL and backend
libraries. The installed HAL registers and receives QMI LOC measurement
indications. A missing libdataitems dependency and IPC directory were fixed
locally and tested with temporary RAM overrides; see
[gnss/README.md](gnss/README.md). No satellite fix was obtained indoors and
assistance/XTRA remains incomplete.
Camera and screen recording were confirmed in the current session after
selecting the framework AIDL input surface for Codec2. A separate camera
timestamp correction is source-only and still awaits runtime validation.
Widevine L1 is not integrated: the available donor CDM is a software L3
implementation and no hardware OEMCrypto library has been found.
The local [widevine/](widevine/README.md) integration now packages L3 and
its service/dependencies; static checks pass, but runtime registration,
provisioning and encrypted playback have not been tested.

Listener readiness matters: qseecomd drops to UID system before opening devices.
A failed listener startup once caused a correct PIN to be rejected; a daemon
restart restored it without editing credentials. The local device startup fix
sets node permissions through ueventd and waits for devices before launch; it
must be published with the device changes for a reproducible updated build.
See the device README for the difference between the running test build and
the pinned public source snapshot.

## Firmware sources and regeneration

Firmware and radio files were extracted from the official LineageOS 22.2 build
and the phone's matching H930DS firmware. TZ userspace and the two legacy HALs
were extracted unmodified from the donor vendor image (`vmax-vendor/vendor.img`).
These files remain the property of their respective owners, including LG,
Qualcomm and Fingerprint Cards.

`device/lge/joan/extract-firmware.sh` regenerates firmware inputs and clears
`proprietary`/rewrites `joan-vendor.mk`. It is not a complete TZ/graphics/radio
extractor: preserve and restore those separately maintained blobs and copy
rules when regenerating. Do not substitute a US998 modem image on H930DS.

Use the device tree's normal build graph, existing out and ccache for incremental
work. Do not manually combine cached images and treat CRC/signature checks as
proof of boot or of hardware functionality. Old overlayfs overrides can mask a
correct newly installed image; validate the actual mounted files and clean
baseline before diagnosing library or VINTF failures.
