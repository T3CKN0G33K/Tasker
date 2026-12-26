# App versioning

Tasker uses two version values, both defined in `app/build.gradle.kts`:

- `versionName` is the user-facing semantic version: `MAJOR.MINOR.PATCH`.
- `versionCode` is the Android install/update number. Increase it by one for every distributed APK and never reuse or reset a value.

Increase the major number for a major compatibility change, the minor number for a feature release, and the patch number for a fix release. Every public release gets a new semantic version and a larger version code. A rebuild intended for users is a new release and gets both updated values.

Release filenames and notes use `Tasker_v<versionName>_Build<versionCode>.apk`. The APK metadata remains authoritative; keep release notes and GitHub release tags aligned with it. Prefix the GitHub tag and displayed version with `v` (for example, `v1.31.1`).
