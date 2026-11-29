# android_vendor_jancar_ac8257_demo

*English: [README.en.md](README.en.md)*

**Branche `lineage-17.1`** : les mêmes fichiers pour **LineageOS 17.1** (Android 10, expérimentale ; arbre branche
`lineage-17.1`, guide `docs/LINEAGE-17.1.md` de l'arbre). Seule différence avec `lineage-16.0` : `autochips.jar` est
un module Soong (`Android.bp`, `dex_import`) et non plus Make, car Android 10 construit l'image de démarrage des
`PRODUCT_BOOT_JARS` dans Soong.

Fichiers propriétaires côté `/system` pour **LineageOS 16.0** sur l'autoradio Jancar **UJC201** (AC8257), à placer
dans `vendor/jancar/ac8257_demo` (arbre : [android_device_alps_ac8257_demo](https://github.com/LibreHU/android_device_alps_ac8257_demo),
branche `lineage-16.0`, guide `docs/BUILD.md`). Branche `lineage-16.0`. Makefiles écrits par `setup-makefiles.sh` de
l'arbre (`extract_utils.sh` de LineageOS 16.0).

La partition vendor stock entière (`vendor.img`, 2 Gio) se pose aussi dans ce dossier mais **n'est pas dans le dépôt**
(trop grosse, propre à chaque unité : `.gitignore`).

## Contenu

| Fichier | Source | Rôle |
|---|---|---|
| `proprietary/framework/autochips.jar` | ROM stock `UJC201-V1.151R6` : `system/framework/autochips.jar` (vide) + `boot-autochips.vdex` | jar du BOOTCLASSPATH (`PRODUCT_BOOT_JARS += autochips`) : `AtcMetazone`, `AtcLogo`, `BackCar`, `LocalBluetoothManager`, CarPlay / iAP2, DVR, AVM… (418 classes) |
| `proprietary/lib{,64}/vendor.autochips.hardware.*@*.so` (9 en 32 bits, 10 en 64 bits) | même ROM, `/system/lib{,64}` | interfaces HIDL des HAL Autochips du vendor (côté clients) |
| `proprietary/lib{,64}/lib{atcavm,atcvobsub,dvr,logo,metazone}_jni.so` | même ROM | bibliothèques JNI de `autochips.jar` |
| `proprietary/lib{,64}/libusbdvr.so` | même ROM | dépendance de `libdvr_jni.so` (enregistrement USB) |
| `proprietary/app/AtcWatermark/AtcWatermark.apk` | même ROM, `/system/app` | service watermark (`com.autochips.watermarkservice`, UID system, persistant) : sert `IWatermark/WatermarkService` (déclaré dans le manifeste du vendor stock) au HAL 360° (`avmhal`), qui incruste date, heure, GPS et vitesse dans les enregistrements du kit 360° ; envoie l'heure et la position GPS chaque seconde. Re-signé avec la clé plateforme (module `AtcWatermark`) |
| `proprietary/app/YGPS/YGPS.apk` | même ROM, `/system/app/YGPS` (APK sans code + `oat/arm64/YGPS.vdex`) | outil de test GNSS de MediaTek (`com.mediatek.ygps`) : satellites, position, redémarrage du moteur GNSS (froid / tiède / chaud), test TTFF, journal NMEA. Parle au démon GPS du vendor (`mnld`, `127.0.0.1` et socket `mtk_debugService2mnld`) et au HAL `vendor.mediatek.hardware.lbs@1.0`. UID `android.uid.phone` : re-signé avec la clé plateforme (module `YGPS`). **Aucune permission INTERNET** (localisation, commandes GNSS, stockage, wake lock, service au premier plan). Désodexé (voir plus bas), signature d'origine retirée |
| `proprietary/lib{,64}/libged_kpi.so` | même ROM, `/system/lib{,64}` | informations d'images pour le pilote GPU GED de MediaTek (GED KPI : fréquence du GPU et relance du CPU calées sur les images), enveloppe de `libged_sys.so` ; chargée par la `libgui` de la ROM (patch `librehuGedKpi` de l'arbre, `tools/lineage-patches/frameworks_native`) comme la `libgui` MediaTek du stock |
| `proprietary/lib{,64}/libwatermark{,_config,_impl,_jni,_service}.so` | même ROM | serveur natif du watermark (rendu Skia + FreeType, `/vendor/etc/atc_watermark_config.xml`) |
| `proprietary/bin/atcavm_server`, `proprietary/lib64/libmetazone.so` | même ROM | serveur 360° Autochips (affichage rapide et enregistrement du kit de caméras 360°, client « Record » du HAL `avmhal`) et sa dépendance non-AOSP ; lancé par `rootdir/etc/init/atcavm_server.rc` de l'arbre (sans les réglages de cpuset du stock) |
| `proprietary/lib{,64}/lib{dpframework_mtk,ged_sys,gralloc_extra_sys,graphics2d_ext,ion_mtk_sys,ion_ulit_sys,jpeg-alpha,pq_prot_mtk}.so`, `vendor.mediatek.hardware.{power,pq}@2.0.so` | même ROM | dépendances MediaTek du watermark (NEEDED, extraites par `stock_extract_vendor.sh` le 14/11/2026 ; sha1 vérifiés) |

Toutes les autres dépendances (`NEEDED`) de ces fichiers sont dans LineageOS 16.0 (`libhidltransport`,
`libmedia_omx`, `libstagefright_foundation`, `libstdc++`, `android.hidl.*`…). Liste et empreintes : relevé
`stock_extract_vendor.sh` (debugfs sur le `system.img` stock, lecture seule) ; même liste que `proprietary-files.txt`
de l'arbre. Autre firmware que V1.151R6 : `extract-files.sh ~/stock` reprend ces fichiers de votre `/system` (le jar,
épinglé, reste celui d'ici).

## Désodexage de autochips.jar

Le jar stock ne contient que son manifeste ; son code est un dex compact (`cdex001`) dans `boot-autochips.vdex`
(vdex 019). Refait comme `oat2dex()` d'`extract_utils.sh` (LineageOS 16.0), puis réécrit par d8 :

```bash
vdexExtractor -o out/ -i boot-autochips.vdex            # vendor/lineage/build/tools/Linux (sha256 e4c77a30…04cc)
compact_dex_converter out/boot-autochips_classes.cdex  # idem (sha256 9f74ccec…4771) -> dex 039
d8 --release --min-api 28 --output d8out classes.dex   # Android SDK build-tools 36.0.0
```

d8 est nécessaire : le dex de `compact_dex_converter` place un `annotation_set_item` sur une adresse non alignée
(`dexdump` : « Offset(393961) should be aligned by 4 for maplist item of type 4099 »), que le vérificateur d'ART
refuse. Le dex de d8 passe `dexdump -c` (somme et vérification) ; plus aucune instruction « quick ».
Le fichier est épinglé dans `proprietary-files.txt` de l'arbre (`-framework/autochips.jar|<sha1>`) : `extract-files.sh`
le garde au lieu de le refaire.

Empreintes : stock `autochips.jar` sha256 `364603c0…dec96`, `boot-autochips.vdex` sha256 `9fe6787f…cbef2d` ; jar
d'ici sha1 `18a76522…56fde3`.

Vérifié avant publication : aucune adresse MAC, numéro de série ni certificat (Apple MFi ou autre) dans ces fichiers.

## Désodexage de YGPS

`YGPS.apk` stock ne contient que ses ressources ; son code est un dex compact (`cdex001`) dans `oat/arm64/YGPS.vdex`
(vdex 019). Même méthode que pour `autochips.jar` (mêmes outils, mêmes empreintes) :

```bash
vdexExtractor -o out/ -i YGPS.vdex                       # -> out/YGPS_classes.cdex
compact_dex_converter out/YGPS_classes.cdex              # -> dex 039
d8 --release --min-api 28 --output d8out classes.dex     # r8 8.5.35 (Maven Google)
zip -0 YGPS.apk classes.dex && zip -d YGPS.apk 'META-INF/*'
```

Vérifié : plus aucune instruction « quick », 2 892 méthodes relues ; seuls accès réseau : `127.0.0.1` (démon `mnld`).
Empreintes : stock `YGPS.apk` sha256 `5e8828ec…65c3f7`, `YGPS.vdex` sha256 `b9337995…5b02e98` ; `classes.dex` sha256
`9f768b3b…ada06` ; APK d'ici sha1 `bb656da5…ba75c9bc4`.

Orientation : le manifeste d'origine impose le portrait (`android:screenOrientation="portrait"`), ce qui fait
tourner l'écran paysage de l'autoradio. Ici, cette seule valeur passe à `unspecified` (-1 : 4 octets à l'offset
2724 du `AndroidManifest.xml` binaire, attribut `0x0101001e`) ; le reste de l'APK est identique. La build le
re-signe avec la clé plate-forme. Avant ce changement : sha1 `e116fc47…a1dce2f`.

## Licence

Fichiers propriétaires de Jancar / Autochips, repris de la ROM stock de l'appareil pour construire LineageOS sur ce
même appareil. Les makefiles générés sont sous Apache-2.0 (en-tête LineageOS).
