# School APKs — Android builds for schools

Installable Android APKs built for schools in the Student Bridge family: **StudentCore / Warka Academy**, **YMS Academy** (Kidane, Asrat and Tibebu campuses), **SOA branch builds** (Balcha, Molla Maru, Geja, Awash, Bisrat, Police), **Sena Yerosen Academy** and **SchoolLink**.

Every APK is attached to a [GitHub Release](../../releases) (so downloads are direct and fast) and listed below with its application label, package name, version, build date, size and SHA-256 checksum. A machine-readable index is in [`apks.json`](apks.json).

**Contents:** 0 unique builds · 0.0 MB · deduplicated from 111 APK files found across the build machines.

## How to install

1. Open the release link for the school/app you need and download the `.apk` file.
2. On the Android device, allow **Install unknown apps** for the browser/file manager when prompted.
3. Open the downloaded file and install. If an older version with a *different* package name is installed, it installs side by side; the same package name updates in place (older builds with lower `versionCode` cannot be installed over newer ones).
4. Verify the download with the SHA-256 checksum listed below if needed (Windows: `certutil -hashfile <file> SHA256`).

> Note: `Warka.apk` dated 2026-10-06 (78 MB) is corrupt (invalid ZIP / extraneous bytes) and is intentionally not published. Duplicate copies found on disk were published once.

## Releases

### [StudentCore / QR Attendance Manager — early builds (v1.0 – v2.2.1, Sep–Oct 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/studentcore-v2.2.1)

`studentcore-v2.2.1` · 0 APKs · 0.0 MB

Early StudentCore builds (originally launched as QR Attendance Manager / SiliconLabs). Package `com.example.qrattendancemanager`. Includes v1.0, v2.1 (two builds) and three v2.2.1 "Warka" builds.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|

### [Warka Academy — builds v1.1.0 – v2.2.5 (Oct 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/warka-academy-v2.2.5)

`warka-academy-v2.2.5` · 0 APKs · 0.0 MB

Warka Academy attendance app builds. Package `com.example.qrattendancemanager` (older versions). Note: the 78 MB `Warka.apk` dated 2026-10-06 is corrupt (invalid ZIP) and is not published.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|

### [YMS Academy — builds v2.3 – v2.8 (Oct–Dec 2026), incl. Kidane, Asrat & Tibebu campuses](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/yms-academy-v2.8)

`yms-academy-v2.8` · 0 APKs · 0.0 MB

YMS Academy attendance app builds, from the earliest 2.2.1 build labeled "YMS Academy" through the per-campus v2.8 builds (Kidane, Asrat, Tibebu). Packages: `com.example.qrattendancemanager` (2.2.1–2.4), `com.yms.academy` (2.5, Asrat), `com.yms.academy.yms1` (Kidane), `com.yms.academy.yms2` (Tibebu), `com.ymsacademy.attendance` (2.3.0).

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|

### [SOA campuses & Sena Yerosen Academy — v2.8 (Dec 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/soa-campuses-v2.8)

`soa-campuses-v2.8` · 0 APKs · 0.0 MB

Per-branch v2.8 delivery builds for the SOA campuses (each with its own application ID so branches install side by side) plus Sena Yerosen Academy.

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|

### [SchoolLink — Android releases v1.1.0 – v2.7.0 (Nov–Dec 2026)](https://github.com/miskrdires1-ctrl/school-apks/releases/tag/schoollink-v2.7.0)

`schoollink-v2.7.0` · 0 APKs · 0.0 MB

SchoolLink staff app release APKs, package `com.schoollink.commbook`, versionCode 2–21. Every build produced between 2026-11-17 and 2026-12-02. Note: no 2.3.0 build exists (versionCode 17 was skipped).

| APK (direct download) | App label | Package | Version (name / code) | Built | Size | SHA-256 | Notes |
|---|---|---|---|---|---|---|---|

## Related repositories

- [student-bridge](https://github.com/miskrdires1-ctrl/student-bridge) — Student Bridge platform source (ID card production & student data transfer).
- [my-projects](https://github.com/miskrdires1-ctrl/my-projects) — earlier Student Bridge project work.
- [schoollink-admin](https://github.com/miskrdires1-ctrl/schoollink-admin) — SchoolLink administrator console.
- [aurevia](https://github.com/miskrdires1-ctrl/aurevia) — AUREVIA hotel & restaurant platform (separate product).
