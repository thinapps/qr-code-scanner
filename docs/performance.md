# Performance

Use this guide alongside [Scanning](scanning.md), [History](history.md), and [Build](build.md). It describes source behavior and release checks. Production measurements require the uploaded bundle and Android vitals.

## Camera and selected images

CameraX binds the rear camera to the activity lifecycle. Image analysis uses a single-thread executor and `STRATEGY_KEEP_ONLY_LATEST` to avoid building a queue of stale frames. The scanner is initialized lazily and reused. An atomic busy flag coordinates live analysis with selected-image work. Result filtering limits repeated UI and history updates, while live analysis continues after a result appears.

The system picker supplies one image URI. The scanner reads it on the executor through `InputImage.fromFilePath`. Check peak memory with large photos, repeated selections, and returns from the picker. A single selected URI does not establish an upper bound on decoded memory. Preserve orientation and readability of dense codes when evaluating any decoding changes.

Activity destruction clears the pending URI, removes torch observation, requests torch shutdown, closes an initialized scanner, and shuts down the executor. Check transitions while work is in flight, including rotation, folding, backgrounding, and reopening the scanner.

## Review priorities

- **Frame cleanup.** Live frame conversion and task startup now share the same cleanup path for synchronous exceptions. Check that later frames and queued image selections can proceed after a failed frame. See [Scanning](scanning.md).
- **Scan history.** History is limited to 50 unique results. Recording an accepted value reads and rewrites the local JSON collection on the result path. Profile long values and a full history before changing storage or threading. Check that repeated scans, clearing, and previews preserve ordering.
- **Responsiveness.** Compare cold start to first preview, time to first result, prolonged live scanning, picker cancellation, and switching between History and the camera. Monitor user-perceived crashes and ANRs by release and device. Use sample codes and avoid logging scanned content.

## Google Play memory and DEX checks

From February 15, 2027, review phone and tablet memory usage (anonymous RSS plus swap) and bitmap usage against Google's [device and process-state thresholds](https://support.google.com/googleplay/android-developer/answer/18852573). Android vitals reports these metrics on Android 16 and later. Review daily P90 values over the rolling seven-day window across all versions with data. Pay particular attention to background and cached bitmap retention after camera and image scans. Missing samples do not establish compliance.

In App bundle explorer, check the DEX code size for each release. Above 10 MB of DEX code, the app must reach at least 25% coverage for each applicable optimization, shrinking, and obfuscation metric from February 15, 2027. Download size is a separate measure. Release minification and resource shrinking are disabled.

## Production baseline and follow-up

Play Console reported 14.2 MB of uncompressed DEX for production 1.0.1 (52) on December 17, 2026. The new-install download was 8.45 MB. Play rated code optimization Low and displayed 1% obfuscation. Optimization and shrinking were unreported. These figures describe the bundle and do not establish runtime memory use or a crash rate.

The reported DEX size exceeds the threshold and the displayed obfuscation score is below 25%. Evaluate updated build tooling and R8 separately as described in [Build](build.md#r8-and-proguard). Compare the next optimized internal bundle against this baseline and verify both scan sources, history, and result actions before rollout.
