# Build

This app keeps the Android build setup intentionally small because it is a single-module QR and barcode scanner app built through GitHub Actions.

## Gradle

The project keeps the simple root `build.gradle` and `settings.gradle` layout because the repository has only one app module.

The root `build.gradle` defines the Android and Kotlin build plugins plus the shared repositories. The app module owns the Android app settings, version, dependencies, signing config, and release build type. The project uses Android Gradle Plugin `8.10.1`, Kotlin `2.2.21`, and Gradle `8.11.1`, which are aligned for compiling and targeting Android 16 (API 36). The Kotlin Gradle plugin and Kotlin runtime BOM use the same `2.2.21` version.

The scanner dependency baseline uses CameraX `1.5.3` consistently across `camera-core`, `camera-camera2`, `camera-lifecycle`, and `camera-view`, plus bundled on-device ML Kit barcode scanning `17.3.0`.

The UI dependency baseline uses Material Components `1.14.0`. That release limits its legacy system-bar color setters to Android versions before API 35, keeping Material dialogs aligned with Android 15 and newer edge-to-edge behavior without using those deprecated window color APIs on affected versions.

The repository does not commit Gradle wrapper files. The GitHub Actions release workflow downloads Gradle 8.11.1 and generates the wrapper during each run, matching the current ThinApps utility app pattern.

## Release bundle

`.github/workflows/android-release.yml` builds a signed release AAB through a manual `workflow_dispatch` run.

The workflow lets `android-actions/setup-android` install only `platform-tools`, then installs the Android 36 platform and build tools `35.0.0` explicitly. Android Gradle Plugin 8.10 uses build tools 35.0.0 as its supported default while compiling against API 36. The workflow avoids the legacy SDK `tools` package because that can pull emulator packages that are not needed for a release bundle build.

Release signing is configured through repository secrets used by the workflow.

## 16 KB page-size compatibility

The project uses Android Gradle Plugin `8.10.1`, which is newer than the `8.5.1` baseline required for correct 16 KB ZIP alignment of uncompressed native libraries in app bundles. The bundled ML Kit barcode scanner dependency is `17.3.0` and includes native code, so 16 KB compatibility must be verified from the actual release artifact rather than inferred from the dependency version alone.

Source configuration is not treated as final proof for a release artifact. Before production promotion, verify the exact signed AAB from GitHub Actions in Google Play's Bundle Explorer or run:

```bash
bundletool dump config --bundle=<release-bundle>.aab | grep alignment
```

The expected result is `PAGE_ALIGNMENT_16K`. A production candidate should also complete Google Play internal testing and the pre-launch report without a 16 KB compatibility warning.

## R8 and ProGuard

Version 1.0.2 keeps Android Gradle Plugin (AGP) 8.10.1 and leaves minification and resource shrinking disabled to isolate the camera cleanup change. See the [production DEX measurements](performance.md#production-baseline-and-follow-up).

The proposed next step is to validate a compatible patched AGP 8.x release and its Gradle requirements in an internal build. Check [Google's R8 reporting guidance](https://developer.android.com/google/play/vitals/code-optimization) when selecting versions. Missing percentages do not indicate zero coverage.

Evaluate R8 code shrinking, optimization, and obfuscation in a separate signed internal build. Check the uploaded bundle's DEX size and available percentages, retain its mapping file, and exercise camera and picker scanning, history, and result actions. Add `app/proguard-rules.pro` only if specific keep rules are necessary.

## Potential focused tests

Automated unit tests are not required for the current production release, and the repository should avoid ceremonial test coverage that adds maintenance without protecting meaningful behavior.

A future reliability pass may extract the existing URL-validation and history-storage logic into small pure Kotlin helpers and add focused tests for accepted and rejected web links, history deduplication and move-to-top behavior, the 50-entry limit, and malformed saved history. These tests would verify behavior the app already provides and would not expand the product scope.