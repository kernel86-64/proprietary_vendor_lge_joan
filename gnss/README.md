# Standard Qualcomm GNSS integration

These twelve files come from the LineageOS 22.2 joan vendor image used for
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

On 2026-11-29 a subsequently built ZIP booted with this HAL registered as
IGnss/default (HIDL 1.0 through 2.1), and its QMI LOC backend loaded. The
modem advertises QRTR service 16, version 2. Initial testing exposed a
missing dynamically loaded dependency, `libdataitems.so`; it is now in the
extractor and copy rules. The library passed platform ELF dependency/symbol
checks and was tested through a temporary RAM overlay on `/vendor/lib64`.
Its `getConcreteDataItem` resolves and network-state DataItems are processed.
Init now also creates `/dev/socket/location` as gps:gps, mode 0770; the
HAL's socket_hal endpoint was verified after restart.

The modem accepts tracking requests and returns GNSS measurement indications.
During indoor testing those indications contained zero satellites; no valid
satellite position or TTFF was obtained. This is not a completed GNSS fix
validation. Errors about an unknown tracking session can occur during request
updates/stops; a missing library alone did not explain all observed symptoms.
The current phone has assisted GPS disabled, and this HAL exposes no framework
PSDS interface. The proprietary xtra-daemon/assistance path is not installed
and remains further work. Missing optional IZat, CDFW and diagnostic plugins
also log errors; they must not be mistaken for a proven tracking failure.

Source checks: donor hashes, libdataitems ELF symbol/dependency resolution,
init syntax and diff whitespace. No actual build was performed for this fix.
The RAM overlay contains only libdataitems.so, creates no scratch partition,
and disappears on reboot. Temporary DEBUG_LEVEL=5 was restored to the original
2; Android location was restored to enabled. No modem firmware, calibration,
security state or permanent vendor partition contents were changed.

Next validate satellite tracking and a real fix outdoors, then cold boot and
repeated start/stop behavior. Leave factory calibration and matching modem
firmware unchanged.
