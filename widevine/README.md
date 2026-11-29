# Widevine software L3

This integration installs the unmodified software L3 CDM and DRM 1.3 HIDL
service from the same LineageOS 22.2 joan vendor image as the radio/TZ blobs.
The four extracted files and their hashes are recorded in `SHA256SUMS`.
Regenerate them using `python3 device/lge/joan/extract-widevine.py vendor.img`.
They remain the property of their respective owners.

`device.mk` selects platform-built vendor variants of DRM HIDL 1.0–1.3,
HIDL memory, libhidlmemory, libbinder and libcrypto. The donor-specific
`libcrypto_shim.so` and `libprotobuf-cpp-lite-3.9.1.so` accompany `libwvhidl.so`.
The device tree supplies init and the single Widevine manifest fragment
from `configs/widevine/`. Its init creates `/data/vendor/mediadrm` as
media:mediadrm, mode 0770. The donor's obsolete migration helper and cgroup
writepid rule are not installed.

Validation on 2026-11-29: all four ELF files passed the platform
`check_elf_file` dependency and symbol-resolution checks against current
out libraries; a temporary copy passed linker dependency discovery on the
phone. Init syntax and the combined vendor VINTF manifest were checked.
The runtime dependency correction below subsequently confirmed HAL
registration and software L3 initialization. No build or permanent phone
installation was performed for that correction. Normal online provisioning,
license acquisition and encrypted playback still need end-to-end testing.

This is software L3, not a hardware L1 implementation. It does not read or
copy device-specific keys, alter provisioning state, or override the
reported security level. Hardware QSEE/Gatekeeper support is independent
of this CDM. Streaming-app availability and resolution depend on the
service's device and DRM policy and are not guaranteed by L3 alone.

## Runtime dependency correction (2026-11-29)

The installed test image omitted libcrypto_shim.so and
libprotobuf-cpp-lite-3.9.1.so from PRODUCT_COPY_FILES, even though both blobs
and the four-file extractor were already tracked. The service exited in the
linker with status 1. The copy rules now include both dependencies. With the
two libraries supplied through a temporary RAM overlay, the service remains
running, registers the Widevine DRM factory and creates CDM plugins. Its logs
confirm OEMCrypto 16.3 / software L3 initialization. This is not an L1 claim.

The platform RKPD worker asks for the newer provisioningModel property, which
this legacy CDM does not implement. That worker logs ERROR_DRM_CANNOT_HANDLE;
it does not by itself establish failure of an application's ordinary L3
provisioning/license flow. Browser license acquisition and encrypted playback
still require a separate end-to-end test.
