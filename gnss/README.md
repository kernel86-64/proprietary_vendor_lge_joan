# Standard Qualcomm GNSS integration

These eleven files come from the LineageOS 22.2 joan vendor image used for
the existing radio and TrustZone blobs. `SHA256SUMS` records their contents.
Regenerate them with `python3 device/lge/joan/extract-gnss.py vendor.img`.
The image is read without mounting it. Android HIDL interface libraries are
selected as platform-built vendor variants in `device.mk`; QMI libraries
and `libqti_vndfwk_detect.vendor` come from the existing radio integration.

The standard GNSS 2.1 implementation, its LocationAPI/core libraries, QMI LOC
backend, batching and geofencing libraries are included. The proprietary
IZat/QTI 4.0 extension and network location services are not included. The
donor service attempts to load its optional QTI extension after registering
the standard IGnss interface; that optional library is intentionally absent.
Init and the standard GNSS manifest fragment live in `device/lge/joan/configs/gnss`.

On 2026-11-29 the modem advertised QRTR service 16, version 2 (Location).
The daemon's direct ELF dependency closure, donor checksums, init syntax
and the merged vendor VINTF manifest were checked. A temporary copy of the
daemon also passed a dynamic-linker dependency check on the phone. This does
not validate passthrough HAL loading, symbol compatibility of every plugin,
registration, modem initialization or a satellite fix. No GNSS service has
been installed on the running phone and no build was performed for this port.

After a normal build, verify `gnss_service` registers IGnss/default, check
LocationAPI/QMI initialization logs, and test satellite tracking and a real
fix outdoors. Leave the modem firmware and factory calibration unchanged.
