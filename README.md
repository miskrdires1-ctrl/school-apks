# School APKs — Android builds for schools

Installable Android APKs built for schools in the Student Bridge family: **StudentCore / Warka Academy**, **YMS Academy** (Kidane, Asrat and Tibebu campuses), **SOA branch builds** (Balcha, Molla Maru, Geja, Awash, Bisrat, Police), **Sena Yerosen Academy** and **SchoolLink**.

Every APK is attached to a [GitHub Release](../../releases) (so downloads are direct and fast) and listed below with its application label, package name, version, build date, size and SHA-256 checksum. A machine-readable index is in [`apks.json`](apks.json).

**Contents:** 54 unique builds · 1732.7 MB · deduplicated from 111 APK files found across the build machines.

## How to install

1. Open the release link for the school/app you need and download the `.apk` file.
2. On the Android device, allow **Install unknown apps** for the browser/file manager when prompted.
3. Open the downloaded file and install. If an older version with a *different* package name is installed, it installs side by side; the same package name updates in place (older builds with lower `versionCode` cannot be installed over newer ones).
4. Verify the download with the SHA-256 checksum listed below if needed (Windows: `certutil -hashfile <file> SHA256`).

> Note: `Warka.apk` dated 2026-10-06 (78 MB) is corrupt (invalid ZIP / extraneous bytes) and is intentionally not published. Duplicate copies found on disk were published once.

## Releases

### [StudentCore / QR Attendance Manager — early builds (v1.0 – v2.2.1, Sep–Oct 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/studentcore-v2.2.1)

`studentcore-v2.2.1` · 9 APKs · 405.8 MB

Early StudentCore builds (originally launched as QR Attendance Manager / SiliconLabs). Package `com.example.qrattendancemanager`. Includes v1.0, v2.1 (two builds) and three v2.2.1 "Warka" builds.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|
| [QR_Attendance_Manager.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/QR_Attendance_Manager.apk) | SiliconLabs | `com.example.qrattendancemanager` | 1.0 / 1 | 2026-09-26 22:14 | 43.8 MB | `d8db01777f508737302c137d786191ade3eff21a508ca86c58286d72eace6c17` | 2026-09-26 first build; app label "SiliconLabs" |
| [SiliconLabs.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/SiliconLabs.apk) | StudentCore | `com.example.qrattendancemanager` | 1.0 / 1 | 2026-09-27 12:36 | 44.2 MB | `67e47b8ad85d17f29488ca8f1ed6be4928538239d3eb3d7d9ff4a3f245b6d74b` | 2026-09-27; app label "StudentCore" |
| [StudentCore.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore.apk) | StudentCore | `com.example.qrattendancemanager` | 1.0 / 1 | 2026-10-03 19:57 | 47.4 MB | `2106c45790e20e19baa8964ed6cd59839a545b802744703c923087440430f6e1` | v1.0, versionCode 1 |
| [StudentCore1.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore1.apk) | StudentCore1 | `com.example.qrattendancemanager` | 1.0 / 1 | 2026-10-03 21:28 | 47.4 MB | `0c3defce0e70832c6be2c2b47fcafd2ef5dace06b5453be60ae3faaf4ac417ef` | v1.0, versionCode 1; label "StudentCore1" |
| [StudentCore2.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore2.apk) | StudentCore2 | `com.example.qrattendancemanager` | 2.1 / 3 | 2026-10-04 17:38 | 44.3 MB | `960becedbf393651574f469ea3b60de7a0c31fb19e7ee963ba6fa3b53c78e41a` | v2.1, versionCode 3; label "StudentCore2" |
| [studentcore-2.1.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/studentcore-2.1.apk) | StudentCore 2.1 | `com.example.qrattendancemanager` | 2.1 / 4 | 2026-10-04 18:41 | 44.3 MB | `56e5a0903184549bedc9ead905f2ec1641dee52e0a50a59fc4a567311aa389a9` | v2.1, versionCode 4; label "StudentCore 2.1" (original file "studentcore 2.1.apk") |
| [StudentCore-2.2.1-Warka-build1.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore-2.2.1-Warka-build1.apk) | StudentCore 2.2 — Warka | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-05 09:54 | 44.4 MB | `1e94ced89d5734a2414a3e83e6b0bd4abcbd8d65a93e51ec36ac61cafc81894b` | v2.2.1, versionCode 6, built 09:54; label "StudentCore 2.2 — Warka" |
| [StudentCore-2.2.1-Warka-build2.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore-2.2.1-Warka-build2.apk) | StudentCore 2.2 — Warka | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-05 10:48 | 44.6 MB | `85f15ef5a9c5887860b0f66fdf7bb48d91fafc3544e9f03340cc0b3b3f35a835` | v2.2.1, versionCode 6, built 10:48; label "StudentCore 2.2 — Warka" (original file StudentCore.apk) |
| [StudentCore-2.2.1-Warka-build3.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/studentcore-v2.2.1/StudentCore-2.2.1-Warka-build3.apk) | Warka | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-05 11:37 | 45.4 MB | `7508e1e31cf84054a72f528805b0b10560fead1bb13c3b49cdca727a6c9bd252` | v2.2.1, versionCode 6, built 11:37; app label "Warka" |

### [Warka Academy — builds v1.1.0 – v2.2.5 (Oct 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/warka-academy-v2.2.5)

`warka-academy-v2.2.5` · 10 APKs · 380.5 MB

Warka Academy attendance app builds. Package `com.example.qrattendancemanager` (older versions). Note: the 78 MB `Warka.apk` dated 2026-10-06 is corrupt (invalid ZIP) and is not published.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|
| [Warka_Academies.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academies.apk) | Warka Academy | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-07 17:48 | 41.7 MB | `926c16cffbdc99dbb261178b4bf8cd38c28874901ff6742c26e77bf0af2b3728` | v2.2.1, versionCode 6; label "Warka Academy" |
| [Warka_Academies_patched.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academies_patched.apk) | Warka Academy | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-07 19:08 | 41.9 MB | `21f389844d97f5cfe8f74c9314e5379ac21c35fc7a5001e3b417a1e7c17911a2` | v2.2.1, versionCode 6; patched build (original "Warka Academies_patched.apk") |
| [Warka_Academy_1.1.0.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_1.1.0.apk) | Warka Academy | `com.example.qrattendancemanager` | 1.1.0 / 7 | 2026-10-15 22:58 | 34.6 MB | `c7418dc6eabaad5fe5c0081382a4aad67724a3f9366eded864ad392e2e680abd` | v1.1.0, versionCode 7 |
| [warka1.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/warka1.apk) | Warka Academy | `com.example.qrattendancemanager.debug` | 1.1.0 / 7 | 2026-10-16 08:47 | 41.9 MB | `7d1200408aeb5411bf42de234044016298d80a285795b378512ef995b95f8e21` | v1.1.0, versionCode 7; debug package com.example.qrattendancemanager.debug |
| [warka-updated.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/warka-updated.apk) | Warka Academy | `com.example.qrattendancemanager` | 1.1.1 / 8 | 2026-10-25 22:35 | 35.0 MB | `39d558100dea64ec29e8614718973a8a09ffa51fa9e5529b7e9d52ef52f16ce6` | v1.1.1, versionCode 8 |
| [Warka_Academy_2.2.2_build1.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_2.2.2_build1.apk) | Warka | `com.example.qrattendancemanager` | 2.2.2 / 7 | 2026-10-26 00:07 | 37.0 MB | `e827c11e48dc7e6d43365017199fdc38e3a635933298ffddd6fb2791643197bd` | v2.2.2, versionCode 7, built 00:21; label "Warka" (original "warka12 (2).apk") |
| [Warka_Academy_2.2.2_build2.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_2.2.2_build2.apk) | Warka | `com.example.qrattendancemanager` | 2.2.2 / 7 | 2026-10-26 03:31 | 37.0 MB | `55c98ee4d806286c61d6ddb2288e58308fc49fb57134f2a6e97ed093490d596a` | v2.2.2, versionCode 7, built 03:31; label "Warka" (original "warka12 (3).apk") |
| [Warka_Academy_2.2.3.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_2.2.3.apk) | Warka | `com.example.qrattendancemanager` | 2.2.3 / 8 | 2026-10-26 05:33 | 37.0 MB | `ed760b2c416ff413fdfe80a668661cb0f5d02bbe4392af605bb72b2cb1883da5` | v2.2.3, versionCode 8 |
| [Warka_Academy_2.2.4.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_2.2.4.apk) | Warka | `com.example.qrattendancemanager` | 2.2.4 / 9 | 2026-10-26 06:15 | 37.1 MB | `0a0ed8ad60fbd94f77c222980e54e0ed42ca3516344314aa70c7eda5682fdf9d` | v2.2.4, versionCode 9 |
| [Warka_Academy_2.2.5.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/warka-academy-v2.2.5/Warka_Academy_2.2.5.apk) | Warka | `com.example.qrattendancemanager` | 2.2.5 / 10 | 2026-10-26 07:22 | 37.4 MB | `fdb89b640db8cf10ff20379e92addf999851da08422f4d426bf0decc28a139a9` | v2.2.5, versionCode 10 |

### [YMS Academy — builds v2.3 – v2.8 (Oct–Dec 2026), incl. Kidane, Asrat & Tibebu campuses](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/yms-academy-v2.8)

`yms-academy-v2.8` · 9 APKs · 355.7 MB

YMS Academy attendance app builds, from the earliest 2.2.1 build labeled "YMS Academy" through the per-campus v2.8 builds (Kidane, Asrat, Tibebu). Packages: `com.example.qrattendancemanager` (2.2.1–2.4), `com.yms.academy` (2.5, Asrat), `com.yms.academy.yms1` (Kidane), `com.yms.academy.yms2` (Tibebu), `com.ymsacademy.attendance` (2.3.0).

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|
| [YMS_Academy_2.2.1_2026-10-17.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_2.2.1_2026-10-17.apk) | YMS Academy | `com.example.qrattendancemanager` | 2.2.1 / 6 | 2026-10-17 13:53 | 45.5 MB | `76358fd94440b9d3203217514f8d685be6ef03fa4f546279887fa148c8ac4536` | v2.2.1, versionCode 6; first build labeled "YMS Academy" (original file warka12.apk) |
| [YMS_Academy_2.3.0.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_2.3.0.apk) | YMS Academy | `com.ymsacademy.attendance` | 2.3.0 / 7 | 2026-10-17 14:01 | 45.1 MB | `0dd85f09c2e100fb4222254675f36a1b35cc95a7ff501478d3a5fcae0ffef0eb` | v2.3.0, versionCode 7, package com.ymsacademy.attendance (original "YMS Academy.apk") |
| [YMS_Academy_2.3.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_2.3.apk) | YMS Academy | `com.example.qrattendancemanager` | 2.3 / 15 | 2026-11-02 10:35 | 37.6 MB | `2737e4e0db0505e7052cdd921251bf0c56b7bb740c70e750e0b1d8800849a530` | v2.3, versionCode 15 (original "yms 2.3.apk") |
| [YMS_Academy_2.4.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_2.4.apk) | YMS Academy | `com.example.qrattendancemanager` | 2.4 / 16 | 2026-11-03 14:28 | 37.7 MB | `6e8296120d34aabb0ef61a0a0764fd788c7f1e03ce7083312aeaa813a2312f86` | v2.4, versionCode 16 |
| [YMS_Academy_2.5.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_2.5.apk) | YMS Academy | `com.yms.academy` | 2.5 / 17 | 2026-11-04 07:18 | 37.7 MB | `2608d894e3ca51b249ea03c2273332e382fd541c1f44d4737a889bacfd7e4296` | v2.5, versionCode 17, package com.yms.academy |
| [YMS_Academy_Kidane_Campus_v2.8_2026-11-17.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_Kidane_Campus_v2.8_2026-11-17.apk) | YMS Academy Kidane Campus | `com.yms.academy.yms1` | 2.8 / 20 | 2026-11-17 09:35 | 38.0 MB | `726e24bab8c9fcc81539e357cf6d66aa517a9cc7b558beb7c0d3762ac60b5689` | v2.8, versionCode 20, package com.yms.academy.yms1; earlier Kidane build from 2026-11-17 |
| [YMS_Academy_Kidane_Campus_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_Kidane_Campus_v2.8.apk) | YMS Academy Kidane Campus | `com.yms.academy.yms1` | 2.8 / 20 | 2026-12-02 06:35 | 38.1 MB | `271a3907f31bb2e3dcf644de9ebae8cb14ed974d8b1c02b7e5ad352c2cfedd9e` | v2.8, versionCode 20, package com.yms.academy.yms1; 2026-12-02 delivery build |
| [YMS_Academy_Asrat_Campus_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_Asrat_Campus_v2.8.apk) | YMS Academy Asrat Campus | `com.yms.academy` | 2.8 / 20 | 2026-12-02 06:35 | 38.1 MB | `39be45b3f8f804bf62d3c3296d9f4230b3239235afd37856cae1108d2771ebe8` | v2.8, versionCode 20, package com.yms.academy; 2026-12-02 delivery build |
| [YMS_Academy_Tibebu_Campus_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/yms-academy-v2.8/YMS_Academy_Tibebu_Campus_v2.8.apk) | YMS Academy Tibebu Campus | `com.yms.academy.yms2` | 2.8 / 20 | 2026-12-02 06:35 | 38.1 MB | `7d1556ec3a9ee886da31f54f6f5fd0bf7781fe8272490b144b98c1e1aa1878dc` | v2.8, versionCode 20, package com.yms.academy.yms2; 2026-12-02 delivery build |

### [SOA campuses & Sena Yerosen Academy — v2.8 (Dec 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/soa-campuses-v2.8)

`soa-campuses-v2.8` · 7 APKs · 266.8 MB

Per-branch v2.8 delivery builds for the SOA campuses (each with its own application ID so branches install side by side) plus Sena Yerosen Academy.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|
| [Balcha_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Balcha_SOA_v2.8.apk) | Balcha SOA | `com.soa.branch1` | 2.8 / 23 | 2026-12-04 13:18 | 37.9 MB | `eb97f98747394ee5ec33b8417a15483d41d59cef015db3b79c3435ea755af5bc` | Balcha SOA, package com.soa.branch1, versionCode 23 |
| [Molla_Maru_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Molla_Maru_SOA_v2.8.apk) | MOLLA MARU SOA | `com.soa.branch2` | 2.8 / 23 | 2026-12-04 13:18 | 37.9 MB | `731441caf19ac468c11e57c8b7fd0ff99e9c20c38984139f30cdccdbc1910741` | MOLLA MARU SOA, package com.soa.branch2, versionCode 23 |
| [Geja_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Geja_SOA_v2.8.apk) | GEJA SOA | `com.soa.branch3` | 2.8 / 23 | 2026-12-04 13:19 | 37.9 MB | `4fba5b3105f010dbfa530a3c484068e1a3989ecbc58e53f6780d83595723dbbb` | GEJA SOA, package com.soa.branch3, versionCode 23 |
| [Awash_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Awash_SOA_v2.8.apk) | AWASH SOA | `com.soa.branch4` | 2.8 / 23 | 2026-12-04 13:20 | 37.9 MB | `45140f9703756dd31142e872c3609cd22bd8acb0eff22c60a23acedb93cb23a7` | AWASH SOA, package com.soa.branch4, versionCode 23 |
| [Bisrat_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Bisrat_SOA_v2.8.apk) | BISRAT SOA | `com.soa.branch5` | 2.8 / 23 | 2026-12-04 13:22 | 37.9 MB | `ab7804327abd87fe62b7b44b9324451beb07d251143a97eb9176b1e0ac3c4b0a` | BISRAT SOA, package com.soa.branch5, versionCode 23 |
| [Police_SOA_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Police_SOA_v2.8.apk) | POLICE SOA | `com.soa.branch6` | 2.8 / 23 | 2026-12-04 13:23 | 37.9 MB | `4dee6f4f6ff5e4b87bd62486d7149da84d4ca07364b21192bd984b99f1a80139` | POLICE SOA, package com.soa.branch6, versionCode 23 |
| [Sena_Yerosen_Academy_v2.8.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/soa-campuses-v2.8/Sena_Yerosen_Academy_v2.8.apk) | Sena Yerosen Academy | `com.senayerosen.academy` | 2.8 / 20 | 2026-12-02 11:39 | 39.4 MB | `8f74fd5589be519fffe8174c56e22470e3afb4cc6f5a709d066d9a8ee407647e` | Sena Yerosen Academy, package com.senayerosen.academy, versionCode 20 |

### [SchoolLink — Android releases v1.1.0 – v2.7.0 (Nov–Dec 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/schoollink-v2.7.0)

`schoollink-v2.7.0` · 19 APKs · 323.9 MB

SchoolLink staff app release APKs, package `com.schoollink.commbook`, versionCode 2–21. Every build produced between 2026-11-17 and 2026-12-02. Note: no 2.3.0 build exists (versionCode 17 was skipped).

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|
| [SchoolLink-1.1.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.1.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.1.0 / 2 | 2026-11-17 08:27 | 16.7 MB | `d977abd4dd0a17d255113886ed7948f1220ad191d59cc9d6162af95ab8922301` | SchoolLink v1.1.0, versionCode 2 |
| [SchoolLink-1.2.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.2.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.2.0 / 3 | 2026-11-17 10:56 | 16.7 MB | `9f09b37f87b54c70ae495823febd1f793f9839139ebdfea804c00788cd65875e` | SchoolLink v1.2.0, versionCode 3 |
| [SchoolLink-1.3.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.3.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.3.0 / 4 | 2026-11-22 20:44 | 16.7 MB | `fdc71fde7ac445c48fae141a5cd8a5ffa54cd51384355a4e447ddebab4aa73a3` | SchoolLink v1.3.0, versionCode 4 |
| [SchoolLink-1.4.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.4.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.4.0 / 5 | 2026-11-22 21:42 | 16.8 MB | `33a9904169bd8ce86af1122bcb386ea54230031c18e1752e99ef1bc833d4fbd3` | SchoolLink v1.4.0, versionCode 5 |
| [SchoolLink-1.5.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.5.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.5.0 / 6 | 2026-11-22 22:35 | 16.9 MB | `e098fb0fe2203a4a7493d16292933d0908dcc9976bc2081089c59520d1034e1a` | SchoolLink v1.5.0, versionCode 6 |
| [SchoolLink-1.6.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.6.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.6.0 / 7 | 2026-11-24 19:43 | 16.9 MB | `4e1910166ec6a2be9106c1cd7edea71b5679f5ccd362a3f88c80c9f51616cf88` | SchoolLink v1.6.0, versionCode 7 |
| [SchoolLink-1.7.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.7.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.7.0 / 8 | 2026-11-27 08:42 | 16.9 MB | `b29016168251b47ae90c587275434b4864f4974a7eaeb5363aaa48a2a2893b7d` | SchoolLink v1.7.0, versionCode 8 |
| [SchoolLink-1.7.1-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.7.1-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.7.1 / 9 | 2026-11-27 10:04 | 16.9 MB | `49cfee123a3519546bc231ad538e55074d644f5a9dd975e5f714ce6056b6d596` | SchoolLink v1.7.1, versionCode 9 |
| [SchoolLink-1.7.2-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.7.2-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.7.2 / 10 | 2026-11-27 12:38 | 16.9 MB | `d2453fb57f01351cb299cd9d52e6117da03f5d4b7f3f3e5e038b4461fbef6eff` | SchoolLink v1.7.2, versionCode 10 |
| [SchoolLink-1.8.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.8.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.8.0 / 11 | 2026-11-28 08:39 | 17.0 MB | `e8dbf572925bd0240f37cdf48ad51c9f464138014528c7f1a3621ac4a61092ca` | SchoolLink v1.8.0, versionCode 11 |
| [SchoolLink-1.8.1-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.8.1-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.8.1 / 12 | 2026-11-28 09:01 | 17.0 MB | `48e3a371e63923b0531c5b57cf17978d9ec9118e0913c3692b719382b950c7b3` | SchoolLink v1.8.1, versionCode 12 |
| [SchoolLink-1.9.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-1.9.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 1.9.0 / 13 | 2026-11-29 20:20 | 17.0 MB | `7feff2dbb3482c4ebe669cb93dbbce0446afa3fad0686bfa793bcb42abfcbc4b` | SchoolLink v1.9.0, versionCode 13 |
| [SchoolLink-2.0.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.0.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.0.0 / 14 | 2026-11-30 05:35 | 17.2 MB | `7885aa524d43b923d3380554db1d3eae21902735bfe11a55fc251cae254f7075` | SchoolLink v2.0.0, versionCode 14 |
| [SchoolLink-2.1.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.1.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.1.0 / 15 | 2026-11-30 06:33 | 17.2 MB | `975c242bd67f218962bcc312a33736cb88429640efa54b35189b706b78ee086d` | SchoolLink v2.1.0, versionCode 15 |
| [SchoolLink-2.2.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.2.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.2.0 / 16 | 2026-11-30 08:11 | 17.2 MB | `6fa55c9b9cf503d15d271f9ad24bc80e218fc43bc0de0db28f12ea79e08f5424` | SchoolLink v2.2.0, versionCode 16 |
| [SchoolLink-2.4.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.4.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.4.0 / 18 | 2026-12-01 08:44 | 17.3 MB | `a4046111ffd3a540983ac59cbc7b3fe0ec580d85fd30863242f4f3481c8dd20f` | SchoolLink v2.4.0, versionCode 18 |
| [SchoolLink-2.5.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.5.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.5.0 / 19 | 2026-12-01 11:28 | 17.3 MB | `66fe735c5daebae06ad32608cca23935430240e99afceda97f3dc800d45c20ff` | SchoolLink v2.5.0, versionCode 19 |
| [SchoolLink-2.6.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.6.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.6.0 / 20 | 2026-12-01 12:15 | 17.3 MB | `08bda4673e93f88d1e70fe700d9aa0f25f687476e79e0aaae3ba21821aa4f30b` | SchoolLink v2.6.0, versionCode 20 |
| [SchoolLink-2.7.0-release.apk](https://github.com/miskrdires1-ctrl/school-apks/releases/download/schoollink-v2.7.0/SchoolLink-2.7.0-release.apk) | SchoolLink | `com.schoollink.commbook` | 2.7.0 / 21 | 2026-12-02 06:13 | 17.8 MB | `afda62e2247ce2f12c58522b8c1a1ef41ac67902c3a0ab01ec48c97d04f98a1e` | SchoolLink v2.7.0, versionCode 21 |

## Related repositories

- [student-bridge](https://github.com/miskrdires1-ctrl/student-bridge) — Student Bridge platform source (ID card production & student data transfer).
- [my-projects](https://github.com/miskrdires1-ctrl/my-projects) — earlier Student Bridge project work.
- [schoollink-admin](https://github.com/miskrdires1-ctrl/schoollink-admin) — SchoolLink administrator console.
- [aurevia](https://github.com/miskrdires1-ctrl/aurevia) — AUREVIA hotel & restaurant platform (separate product).
