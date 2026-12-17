# Google Play Listing

This document records the canonical QR Code Scanner listing and tracks Google Play requirements and release checks separately below.

## App name

QR Code Scanner

## Category

Tools

## Short description

QR code and barcode reader with camera and image scanning, plus local history

## Full description

Scan QR codes and barcodes directly with your Android phone's camera, or read codes from screenshots, downloaded images, and other pictures stored on your device. Support for common retail, inventory, ticketing, and two-dimensional barcode formats makes it a convenient utility for everyday scanning tasks.

Live camera scanning includes tap-to-focus, pinch-to-zoom, and flashlight controls to help you read small, distant, or poorly illuminated codes. Scanned content can be reviewed before you choose to copy or share it, while supported web addresses can be opened following local link validation.

A private scan history stores up to 50 unique results with timestamps, making previously scanned codes easy to revisit without accumulating duplicate entries. All code recognition takes place directly on your device, allowing both camera and image scanning to work offline without requiring an account or Internet connection.

**QR Code & Barcode Scanning**

- **Live Camera Scanner:** Read supported QR codes and barcodes using your phone's rear camera, with detection filtering to help reduce unstable or repeated results.

- **Scan from Images:** Read codes from photos, screenshots, and downloaded images using Android's Photo Picker without granting broad access to your photo library.

- **Camera Controls:** Tap to focus, pinch to zoom, or activate the built-in flashlight when scanning small codes or working in darker environments.

- **Supported Barcode Formats:** Scan QR Code, EAN-13, EAN-8, UPC-A, UPC-E, Code 39, Code 93, Code 128, Codabar, ITF, PDF417, Aztec, and Data Matrix codes.

- **Scan Result Actions:** Review, copy, or share scanned content, open supported HTTP and HTTPS web addresses, or clear the current result without deleting saved history.

- **Web Link Validation:** Local checks help identify unsupported or malformed web addresses before enabling the Open action. These checks do not verify the trustworthiness of websites.

- **Local Scan History:** Revisit up to 50 unique scanned results with timestamps. Repeat scans move to the top of the history, and all saved results can be cleared at any time.

**Key Features**

- QR code scanner and multi-format barcode reader
- Live camera scanning and scanning from selected images
- Support for common linear and 2D barcode formats
- Tap-to-focus and pinch-to-zoom camera controls
- Built-in flashlight for low-light scanning
- Detection filtering for more stable scan results
- Private, on-device history for up to 50 unique results
- Copy, Open, Share, and Clear result actions
- Local web address validation
- Offline scanning without requiring an account
- Open source on GitHub

## Policy and compliance

Play Console review on December 17, 2026 covered production 1.0.1 (52), targeting API 36. The store listing above ends with Key Features.

Play Console reported support for 16 KB pages on this bundle. Device testing and verification of subsequent bundles remain separate checks. The 14.2 MB uncompressed DEX size and 1% reported obfuscation warrant follow-up before the February 2027 optimization deadline. See the [production baseline](performance.md#production-baseline-and-follow-up) for the remaining metrics. No measurements for 1.0.2 (53) are implied.

- **Camera and media.** The source manifest requests Camera for live scanning and requires rear camera hardware. Image scanning uses the system picker for one image without broad library access. Check the merged release manifest for dependency permissions and confirm picker access after camera denial. See [Permissions](permissions.md).
- **Data safety.** Recognition runs on the device using bundled ML Kit Barcode Scanning 17.3.0. The in-app privacy policy distinguishes scan content and local history from SDK diagnostics and usage analytics. Compare the merged release, [ML Kit disclosures](https://developers.google.com/ml-kit/android-data-disclosure), hosted policy, and [Data safety answers](https://support.google.com/googleplay/android-developer/answer/10787469). Include applicable SDK data even when scanning works offline. The scanner uses manual zoom. Reassess SDK disclosures if enabling auto zoom or changing dependencies.
- **Scope.** The current features do not require broad media access, all-files access, a foreground service, or app accounts. Sign-in restoration and account deletion are outside the current scope. Review the [policy calendar](https://support.google.com/googleplay/android-developer/table/12921780) when features or permissions change.

## Developer account requirements

Confirm [developer verification](https://developer.android.com/developer-verification/guides/google-play-console) and registration of `top.thinapps.qrcodescanner` under the correct signing identity. Existing developer accounts must complete the separate [trader status declaration](https://support.google.com/googleplay/android-developer/answer/17594752) by February 1, 2027. Verify both in Play Console.

## Upcoming requirements

| Effective date | Release check |
| --- | --- |
| February 1, 2027 | Updates targeting API 35 or later require [16 KB page support](https://developer.android.com/guide/practices/page-sizes) on 64-bit devices. Check the actual AAB and packaged native libraries, including those supplied by SDKs. Exercise live and selected-image recognition on a 16 KB device or emulator. |
| February 15, 2027 | Review Android vitals memory and bitmap thresholds and the conditional DEX requirements in [Performance](performance.md). Confirm measured values before deciding on release build changes. |
| April 2027 | Meet [Tier 3 foldable quality and screenshot requirements](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards). In addition to the two phone screenshots, prepare unfolded 1:1 and 4:3 screenshots and a folded 10:16 portrait screenshot for submissions, including listing updates. |
| August 2027 | New apps and updates must [target Android 17 (API 37)](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards). Review toolchain support and behavior changes before raising the target. The minimum SDK is a separate decision. |

For foldable checks, resize and rotate the live preview, fold and unfold with a result visible, and return from the picker and History. Check preview proportions, guide placement, torch access, readable results, scrolling, permission states, and action buttons in narrow windows. Record actual device or emulator results before claiming compliance.
