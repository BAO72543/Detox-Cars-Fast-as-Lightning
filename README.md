# Cars: Fast as Lightning — Compatibility Patch (Detox v1 + Human)

A real-world showcase of **[Detox](https://github.com/BAO72543/Detox)** — a multi-agent orchestration framework built to diagnose, patch, rebuild, and verify real-world software bugs on physical devices.

This repository packages a patched Android APK of *Cars: Fast as Lightning* along with sanitized run metrics (`summary.json` and `report.md`) showing **exactly how Detox v1 tackled the issue, where it succeeded automatically, where it hit intentional safety boundaries, and what was finished manually with human/agent assistance.**

> **Transparency note:** This release is a **Detox v1 + Human** collaboration. Detox v1 autonomously discovered the root cause of the age-entry soft-keyboard bug, wrote and applied the atomic Smali fix, rebuilt/installed the app, and accurately identified the remaining binary build blockers. Final binary/packaging adjustments (bumping `targetSdkVersion`, sanitizing 4 malformed `.9.png` assets, and preserving a 16:9 aspect ratio) were performed outside Detox v1.

---

## Install & Play

The signed APK is located at [`releases/cars-fast-as-lightning-detox-v1.apk`](releases/cars-fast-as-lightning-detox-v1.apk).

```bash
adb install releases/cars-fast-as-lightning-detox-v1.apk
```

- Installs directly on modern Android **without** `--bypass-low-target-sdk-block`.
- Preserves **16:9 aspect ratio** on tall displays.
- Keeps the original age-verification flow intact (only fixes the broken soft keyboard).

---

## What Changed — Honest Attribution

### Automated by Detox v1
1. **Device-in-the-loop diagnostics (`adb`):**
   - Captured `logcat` and `dumpsys input_method` from a live Android device.
   - Identified the exact soft-keyboard failure:
     ```text
     ImeTracker: onRequestShow at ORIGIN_CLIENT reason SHOW_TOGGLE_SOFT_INPUT
     ImeTracker: onFailed at PHASE_CLIENT_VIEW_SERVED
     InputMethodManager: Ignoring showSoftInput() as view=GL2JNIView is not served.
     ```
   - Pinpointed a **2 ms race condition**: `VirtualKeyboard.onFocusChange()` invoked deprecated `toggleSoftInputFromWindow()` synchronously before Android finished switching the served view from `GL2JNIView` to `VirtualKeyboard` (`onStartInput` arrived 2 ms later).
2. **Atomic Smali patch (`apply_patch`):**
   - `VirtualKeyboard.smali` (`+47/-11`): Implemented `Runnable`, replaced `toggleSoftInputFromWindow()` with `removeCallbacks` + `postDelayed(this, 100ms)` calling `showSoftInput(this, SHOW_IMPLICIT)` after checking `hasFocus()`, and switched the blur branch to `hideSoftInputFromWindow()`.
   - `GLUtils/s.smali` (`+6/-0`): Added `removeCallbacks` + `postDelayed(v0, 100ms)` after `requestFocus()` so re-showing works reliably when the view already holds focus.
3. **Build, sign, install, and crash verification:**
   - Rebuilt via `apktool b`, aligned with `zipalign`, signed with `apksigner`, installed on the device, and verified the app launches cleanly with no crashes or `Ignoring showSoftInput()` errors.
4. **Accurate binary blocker detection & safe rollback:**
   - Automatically detected that `AndroidManifest.xml` was compiled binary AXML (`magic 03 00 08 00`).
   - Reverted broken edits cleanly when `apktool b` failed.
   - Pinpointed the exact **4 malformed `.9.png` files** in `res/drawable/` causing `aapt2` to reject compilation:
     - `data_downloader_background.9.png`
     - `data_downloader_button_focus.9.png`
     - `data_downloader_button_normal.9.png`
     - `data_downloader_button_pressed.9.png`
   - Final verification run achieved `hallucinations=0` and `tamper=false`.

### Finished Manually (Human + Standard Antigravity Agent)
Because Detox v1 intentionally keeps `run_script` **read-only** and restricts `apply_patch` to **UTF-8 text edits** (no arbitrary binary mutation), the final packaging steps were handled externally:
1. **Bumped `targetSdkVersion` from `22` to `24`** so Android allows standard `adb install` without bypass flags.
2. **Sanitized the 1 px border of the 4 invalid `.9.png` files** (transparent corners; invalid border pixels cleared to transparent) so `aapt2` compiles resources cleanly.
3. **Preserved the 16:9 aspect ratio** by adding `android:resizeableActivity="false"` and `<meta-data android:name="android.max_aspect" android:value="1.777778"/>` to `<application>` in `AndroidManifest.xml`.

---

## Real Run Metrics (Detox v1)

Only sanitized run summaries (`summary.json` and `report.md`) are included in [`logs/`](logs/). Raw device logs, `dumpsys` dumps, signing keys, and full decoded source trees are intentionally excluded.

| Run | Goal | Calls | Tokens | Time | Outcome / Key Takeaway |
| --- | --- | ---: | ---: | ---: | --- |
| [`run_01_baseline`](logs/run_01_baseline/report.md) | Fix age-entry keyboard (before handoff & grace turn) | 38 | 356,310 | 405.4s | Found root cause, but hit budget limit before `apply_patch` could run. |
| [`run_02_keyboard_fix`](logs/run_02_keyboard_fix/report.md) | Fix age-entry keyboard (with head/tail logs, grace turn & handoff) | 50 | 522,968 | 841.0s | **Engineer applied the exact atomic fix (`VirtualKeyboard.smali` + `s.smali`)**; app ran crash-free. Stopped via Ctrl+C because the probe lacked a human confirm gate. |
| [`run_03_axml_check`](logs/run_03_axml_check/report.md) | Bump `targetSdkVersion` 22 → 24 | 16 | 99,878 | 286.6s | Correctly flagged `AndroidManifest.xml` as compiled binary AXML. |
| [`run_04_9patch_detect`](logs/run_04_9patch_detect/report.md) | Bump `targetSdkVersion` (after auto re-decode to XML) | 22 | 93,478 | 328.7s | Auto-reverted on build failure; isolated `apktool.yml` and the exact 4 invalid `.9.png` files. |
| [`run_05_sdk24_verify`](logs/run_05_sdk24_verify/report.md) | Re-run with expanded `allowed_paths` | 28 | 209,627 | 431.0s | Confirmed `targetSdkVersion: 24`; stopped cleanly at binary PNG editing boundary (`hallucinations=0`, `tamper=false`). |

---

## How Detox v1 Works (Lessons Shipped During These Runs)

- **Fixed Escalation SOP:** `Worker (low-cost)` → `Engineer (stronger)` → `Architect (diagnose / revise)` → `Human`.
- **Safety Guards:** `script_first_fix`, `show_verify`, `anti_loop`, `syntax_check`, `backup_rollback`, `tamper_check`, `hash_pin`.
- **Framework improvements driven directly by these logs:**
  - **Head + tail truncation** so neither `@path` headers at the top nor `ImeTracker` / crash lines at the bottom are silently dropped.
  - **2-stage grace turn** that pauses read/search tools at budget threshold while keeping `apply_patch` available for one final wrap-up turn.
  - **Structured handoff artifact** carrying inspected file/line ranges, blocker cause, and proposed edits across tiers so Engineer doesn't re-scan from scratch.
  - **Human confirm gate** after installing a non-crashing APK without `--replay` (`[y=DONE / n=continue / r=re-probe]`).
  - **Worker restraints** blocking redundant `show()` re-reads of already-seen lines and catching accidental shell commands (e.g. `grep`, `ls`) inside Python `run_script`.
  - **Preflight binary guard** detecting non-UTF-8 files early and auto-backing-up/re-decoding stale `-r` APK trees when `--decode-resources` is set.

---

## Roadmap for Future Detox Releases

- Controlled `patch_bytes` operation inside `apply_patch` (offset + `old_hex` check + atomic backup/rollback) for rare binary patches.
- Pre-build normalization for legacy APKs (malformed `.9.png` handling and `aapt` compatibility).
- Stronger model pinning for the `Worker` tier to avoid noisy multi-model rotation.
- Automated UI verification (replay scripts / screenshot / vision checks) to further reduce manual confirmation steps.

---

## Project Link

- **Detox platform repository:** [https://github.com/BAO72543/Detox](https://github.com/BAO72543/Detox)

## Disclaimer

This repository is published strictly for **technical research, software-compatibility testing, and demonstrating multi-agent automated debugging workflows**. It is not affiliated with, endorsed by, or sponsored by Gameloft or Disney.

