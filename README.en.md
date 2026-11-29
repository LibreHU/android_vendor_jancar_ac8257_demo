# android_vendor_jancar_ac8257_demo

*Français : [README.md](README.md)*

**Branch `lineage-17.1`**: the same files for **LineageOS 17.1** (Android 10, experimental; tree branch
`lineage-17.1`, guide `docs/LINEAGE-17.1.en.md` of the tree). Only difference with `lineage-16.0`: `autochips.jar`
is a Soong module (`Android.bp`, `dex_import`), no longer a Make one, as Android 10 builds the boot image of the
`PRODUCT_BOOT_JARS` in Soong.

Proprietary `/system` files for **LineageOS 16.0** on the Jancar **UJC201** head unit (AC8257), to be placed in
`vendor/jancar/ac8257_demo` (tree: [android_device_alps_ac8257_demo](https://github.com/LibreHU/android_device_alps_ac8257_demo),
branch `lineage-16.0`, guide `docs/BUILD.en.md`). Branch `lineage-16.0`. Makefiles written by the tree's
`setup-makefiles.sh` (LineageOS 16.0 `extract_utils.sh`).

The whole stock vendor partition (`vendor.img`, 2 GiB) goes in this folder too but is **not in the repository** (too
big, specific to each unit: `.gitignore`).

## Content

| File | Source | Role |
|---|---|---|
| `proprietary/framework/autochips.jar` | stock ROM `UJC201-V1.151R6`: `system/framework/autochips.jar` (empty) + `boot-autochips.vdex` | BOOTCLASSPATH jar (`PRODUCT_BOOT_JARS += autochips`): `AtcMetazone`, `AtcLogo`, `BackCar`, `LocalBluetoothManager`, CarPlay / iAP2, DVR, AVM… (418 classes) |
| `proprietary/lib{,64}/vendor.autochips.hardware.*@*.so` (9 in 32-bit, 10 in 64-bit) | same ROM, `/system/lib{,64}` | HIDL interfaces of the vendor's Autochips HALs (client side) |
| `proprietary/lib{,64}/lib{atcavm,atcvobsub,dvr,logo,metazone}_jni.so` | same ROM | JNI libraries of `autochips.jar` |
| `proprietary/lib{,64}/libusbdvr.so` | same ROM | needed by `libdvr_jni.so` (USB recording) |
| `proprietary/app/AtcWatermark/AtcWatermark.apk` | same ROM, `/system/app` | watermark service (`com.autochips.watermarkservice`, system UID, persistent): serves `IWatermark/WatermarkService` (declared in the stock vendor manifest) to the 360° HAL (`avmhal`), which stamps date, time, GPS and speed on the 360° kit recordings; sends the time and the GPS position every second. Re-signed with the platform key (module `AtcWatermark`) |
| `proprietary/app/YGPS/YGPS.apk` | same ROM, `/system/app/YGPS` (code-less APK + `oat/arm64/YGPS.vdex`) | MediaTek GNSS test tool (`com.mediatek.ygps`): satellites, position, GNSS engine restart (cold / warm / hot), TTFF test, NMEA log. Talks to the vendor GPS daemon (`mnld`, `127.0.0.1` and the `mtk_debugService2mnld` socket) and to the `vendor.mediatek.hardware.lbs@1.0` HAL. UID `android.uid.phone`: re-signed with the platform key (module `YGPS`). **No INTERNET permission** (location, GNSS commands, storage, wake lock, foreground service). Deodexed (see below), stock signature removed |
| `proprietary/lib{,64}/libged_kpi.so` | same ROM, `/system/lib{,64}` | frame information for the MediaTek GED GPU driver (GED KPI: GPU frequency and CPU boost driven by the frames), wrapper of `libged_sys.so`; loaded by the ROM's `libgui` (patch `librehuGedKpi` of the tree, `tools/lineage-patches/frameworks_native`) as the MediaTek `libgui` of the stock ROM does |
| `proprietary/lib{,64}/libwatermark{,_config,_impl,_jni,_service}.so` | same ROM | native watermark server (Skia + FreeType rendering, `/vendor/etc/atc_watermark_config.xml`) |
| `proprietary/bin/atcavm_server`, `proprietary/lib64/libmetazone.so` | same ROM | Autochips 360° server (fast display and recording of the 360° camera kit, "Record" client of the `avmhal` HAL) and its non-AOSP dependency; started by the tree's `rootdir/etc/init/atcavm_server.rc` (without the stock cpuset settings) |
| `proprietary/lib{,64}/lib{dpframework_mtk,ged_sys,gralloc_extra_sys,graphics2d_ext,ion_mtk_sys,ion_ulit_sys,jpeg-alpha,pq_prot_mtk}.so`, `vendor.mediatek.hardware.{power,pq}@2.0.so` | same ROM | MediaTek dependencies of the watermark (NEEDED, extracted by `stock_extract_vendor.sh` on 14/11/2026; sha1 checked) |

All the other dependencies (`NEEDED`) of these files are in LineageOS 16.0 (`libhidltransport`, `libmedia_omx`,
`libstagefright_foundation`, `libstdc++`, `android.hidl.*`…). List and checksums: `stock_extract_vendor.sh` report
(debugfs on the stock `system.img`, read only); same list as the tree's `proprietary-files.txt`. Firmware other than
V1.151R6: `extract-files.sh ~/stock` takes these files from your `/system` (the jar, pinned, stays the one here).

## Deodexing autochips.jar

The stock jar only holds its manifest; its code is a compact dex (`cdex001`) inside `boot-autochips.vdex` (vdex 019).
Done like `oat2dex()` of `extract_utils.sh` (LineageOS 16.0), then rewritten by d8:

```bash
vdexExtractor -o out/ -i boot-autochips.vdex            # vendor/lineage/build/tools/Linux (sha256 e4c77a30…04cc)
compact_dex_converter out/boot-autochips_classes.cdex  # same (sha256 9f74ccec…4771) -> dex 039
d8 --release --min-api 28 --output d8out classes.dex   # Android SDK build-tools 36.0.0
```

d8 is needed: the dex of `compact_dex_converter` puts an `annotation_set_item` at an unaligned address (`dexdump`:
"Offset(393961) should be aligned by 4 for maplist item of type 4099"), which ART's verifier refuses. The d8 dex passes
`dexdump -c` (checksum and verification); no "quick" instruction left. The file is pinned in the tree's
`proprietary-files.txt` (`-framework/autochips.jar|<sha1>`): `extract-files.sh` keeps it instead of redoing it.

Checksums: stock `autochips.jar` sha256 `364603c0…dec96`, `boot-autochips.vdex` sha256 `9fe6787f…cbef2d`; jar here
sha1 `18a76522…56fde3`.

Checked before publishing: no MAC address, serial number nor certificate (Apple MFi or other) in these files.

## Deodexing YGPS

The stock `YGPS.apk` only holds its resources; its code is a compact dex (`cdex001`) in `oat/arm64/YGPS.vdex`
(vdex 019). Same method as for `autochips.jar` (same tools, same hashes):

```bash
vdexExtractor -o out/ -i YGPS.vdex                       # -> out/YGPS_classes.cdex
compact_dex_converter out/YGPS_classes.cdex              # -> dex 039
d8 --release --min-api 28 --output d8out classes.dex     # r8 8.5.35 (Google Maven)
zip -0 YGPS.apk classes.dex && zip -d YGPS.apk 'META-INF/*'
```

Checked: no "quick" instruction left, 2,892 methods read back; only network access: `127.0.0.1` (`mnld` daemon).
Hashes: stock `YGPS.apk` sha256 `5e8828ec…65c3f7`, `YGPS.vdex` sha256 `b9337995…5b02e98`; `classes.dex` sha256
`9f768b3b…ada06`; APK here sha1 `bb656da5…ba75c9bc4`.

Orientation: the stock manifest forces portrait (`android:screenOrientation="portrait"`), which rotates the
landscape screen of the head unit. Here only that value is changed to `unspecified` (-1: 4 bytes at offset 2724
of the binary `AndroidManifest.xml`, attribute `0x0101001e`); the rest of the APK is identical. The build re-signs
it with the platform key. Before this change: sha1 `e116fc47…a1dce2f`.

## Licence

Proprietary files of Jancar / Autochips, taken from the device's stock ROM to build LineageOS for that same device.
The generated makefiles are under Apache-2.0 (LineageOS header).
