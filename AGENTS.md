# `arc-seekbar`

Forked Android custom `View` library (`arc-seekbar/src/main/java/com/gcssloop/widget/ArcSeekBar.java`, `arc_*` attributes in `arc-seekbar/src/main/res/values/attrs.xml`). The reusable library lives in the `arc-seekbar/` subdirectory (`app/` is an unused legacy demo).

- **Consumers (blast radius):** `inspinia-app` (sibling checkout; Gradle project dir is `arc-seekbar/arc-seekbar`) and `skythings-mobile-app` (git submodule at `android/arc-seekbar-lib`).

## Backwards Compatibility

- **Public API & XML attrs:** Preserve `com.gcssloop.widget.ArcSeekBar`, its public methods, and `arc_*` attribute names/semantics — both `inspinia-app` and `skythings-mobile-app` depend on them directly.
- **No AndroidX (`minSdk 14`):** Targets plain `android.*` / legacy Support Library (`com.android.support:*`) for `inspinia-app` compatibility — do not introduce AndroidX imports or API >14 calls without version checks.

## Gotchas & Build

- **Geometry & gradient invariants:** The arc `Path` is unrotated while `Canvas` rotates by `mRotateAngle` (touch points are inverted via `mInvertMatrix`). Keep `getColor(float)` RGB interpolation in sync with `resetShaderColor()`'s `SweepGradient` stops. `mAllowTouchSkip` guards against circular 0.0/1.0 wraparound jumps. Dimension attrs are stored in px (`dp2px`).
- **No automated tests:** Verify via `inspinia-app` (`docker-gradle.sh . jdk11 :com.astrum.inspinia:assembleDebug`) and `skythings-mobile-app` Android build.
- **Git:** Branch off `dev`, PR into `dev`.
