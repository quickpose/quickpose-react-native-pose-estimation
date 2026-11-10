# Changelog

All notable changes to `@quickpose/react-native` will be documented in this file.

## [0.7.3] - 2026-11-10

### Fixed
- `fitness.frontPushUps` counts push-ups filmed head-on from above.

## [0.7.1] - 2026-08-26

### Changed
- Android core bumped to `ai.quickpose:quickpose-core:0.25` — frame pipelining (FlowLimiter `max_in_queue: 1`), graph input downscaled to a 720 px long edge, hand tracking now explicit via `ModelConfig(detailedHandTracking)` (default on — behaviour unchanged for RN apps)
- iOS pods bumped to QuickPoseCore 1.7.0 — same pipelining change in the bundled MediaPipe graph

## [0.7.0] - 2026-08-19

### Added
- Six new fitness exercises: `skipping`, `burpees`, `shoulderTaps`, `highKneeTaps`, `mountainClimbers`, `boxing` (e.g. `fitness.burpees`)
- `relativePointSize` style option — scales the landmark dots drawn by the points feature (0.3 draws points at 30% of the default size)

### Changed
- Android core bumped to `ai.quickpose:quickpose-core:0.24`; iOS pods resolve QuickPoseCore 1.6.0
- Pushups now count when filmed head-on (front-facing) as well as side-on (from the native SDKs)

## [0.6.1] - 2026-08-12

### Changed
- Android core bumped to `ai.quickpose:quickpose-core:0.23` — ONNX Runtime removed (pure-Kotlin tree-ensemble classifiers). Consuming apps drop ~90 MB of `onnxruntime-android` native `.so` libs. **Predictions are unchanged.** iOS unaffected.

## [0.6.0] - 2026-07-16

### Added
- Overlay styling on `QuickPoseStyle` (via the `featureStyles` prop), matching the native iOS 1.3.0 / Android 0.22 SDKs:
  - `lineCap` (`round` / `butt` / `square`) and `linePattern` (`solid` / `dashed` / `dotted`).
  - `shadow` (`color`, `radius`, `offsetX`, `offsetY`) — a zero-offset shadow in the line's own colour renders as a glow.
  - `outline` (`color`, `relativeWidth`) — a contrasting border behind lines and points.
  - `imageFill` — an image revealed through the overlay's lines, points and labels (the skeleton acts as a mask). Pass a bundled asset URI via `Image.resolveAssetSource(require('./flames.png')).uri` or a `file://` path.
  - `fontName` and `letterSpacing` for measurement labels.
- `fitness.frontPushUps` exercise.
- `example`: styling picker demonstrating every new option, plus bundled `galaxy.jpg` / `orange-glow.png` imageFill assets and the Bungee font.

### Changed
- Native SDK dependencies bumped to iOS `1.3.0` (pods) and Android `ai.quickpose:quickpose-core:0.22`.

## [0.5.1] - 2026-04-20

### Changed
- `onUpdate` event now exposes results and feedback as feature-keyed maps, matching the native iOS/Android SDK shape.
  - `nativeEvent.results`: `Record<featureKey, number>` (was `Array<{feature, value}>`).
  - `nativeEvent.feedbacks`: `Record<featureKey, string>` (new — replaces the flattened `feedback: string`). Only non-empty feedback entries are included.
- `example-counter` now subscribes to `inside.wholeBody` (red/green bounding box) and demonstrates selective gating: counting is blocked only by `feedbacks['fitness.pushUps']`, while `inside.wholeBody` feedback is informational. Before this change, any feedback source (including `inside`) paused counting, which caused rep resets as the user drifted near the frame edge.

### Type changes
- Removed: `QuickPoseResult` (array-element type).
- Added: `QuickPoseResults`, `QuickPoseFeedbacks` (keyed record types).

## [0.5.0] - 2026-04-20

### Added
- `fps` field on the `QuickPoseView` onUpdate event (iOS + Android).
- iOS `captureFrame()` — on-demand composite of latest camera + skeleton overlay, rendered once per call via `UIGraphicsImageRenderer`. No per-frame compositing pressure on the live pipeline.
- `example-counter`: FPS HUD + Snapshot button + preview modal.

### Fixed
- iOS: live view no longer flipped sides when a body entered frame. Bridge no longer appends `.overlayHasCameraAsBackground` to the live feature list; the composite was mirrored while the underlying live camera layer is not, so the overlay appearing over the camera produced a visible flip. Requires `QuickPoseCore` ≥ `1.2.14`.

## [0.4.1] - 2026-04-17

### Changed
- Android `captureFrame()` uses `QuickPoseCameraSwitchView.captureFrame()` from core 0.21. No companion statics or view tags — resolves the switch view from the view hierarchy and calls it directly.
- Bumped `ai.quickpose:quickpose-core` from 0.20 to 0.21.

## [0.4.0] - 2026-04-17

### Changed
- Android `captureFrame()` now uses `QuickPose.captureFrame()` from core 0.20 — composites camera + overlay SurfaceViews via PixelCopy + Canvas. Fixes orientation, stretching, and missing overlay issues from 0.3.x.
- Android output format changed from PNG to JPEG.
- Bumped `ai.quickpose:quickpose-core` from 0.19 to 0.20.
- Removed `androidx.exifinterface` dependency (no longer needed).

## [0.3.7] - 2026-04-16

### Fixed
- Android `captureFrame()` now forces a landscape dest bitmap matching the camera's native buffer aspect, preventing the PixelCopy stretch that distorted 0.3.4/0.3.5 captures. Result is then rotated to display orientation.

## [0.3.6] - 2026-04-16

### Fixed
- Android `captureFrame()` stretching when the Surface buffer aspect differed from the view. Now uses Window-based `PixelCopy` to capture the composited displayed content, which handles rotation and scaling consistently.

## [0.3.5] - 2026-04-16

### Fixed
- Android `captureFrame()` orientation — camera buffer is now rotated to match the display orientation (portrait apps no longer get sideways captures).

## [0.3.4] - 2026-04-16

### Fixed
- Android `captureFrame()` cropping — bitmap now sized to the Surface's buffer, not the view bounds.

## [0.3.3] - 2026-04-16

### Fixed
- Android autolinking in Expo projects. Previously caused *"Can't find view manager QuickPoseView"* at runtime; no manual `MainApplication.kt` registration needed anymore.

## [0.3.2] - 2026-04-15

### Added
- `captureFrame()` and `shareFrame(title?)` imperative methods on `QuickPoseView` via ref. `captureFrame()` returns a platform-local URI (`file://` iOS, `content://` Android) to a PNG of the current camera + overlay composite. `shareFrame()` opens the native share sheet in one call. The `example/` app now includes a "Share Screenshot" button.
- `QuickPoseViewRef` type exported for `useRef<QuickPoseViewRef>(null)`.

### Fixed
- Android camera preview is composited with the overlay on a single `SurfaceView`, so `react-native-view-shot` can't capture it. The new native path uses `PixelCopy` + a plugin-scoped `FileProvider`, so apps on Expo / bare RN can share screenshots without a third-party dep.

## [0.3.1] - 2026-04-15

### Added
- `QuickPoseThresholdCounter` and `FixedSizeRingBuffer` — JS utilities ported 1:1 from the iOS / Android SDKs so sample code reads the same across platforms.
- New `example-counter/` sample app demonstrating pose-gated rep counting: counting is paused while the SDK emits pose-check feedback (user not yet in position), so false reps during setup are avoided. Includes a live horizontal progress bar of the fitness measure.

## [0.3.0] - 2026-04-15

### Added
- `inside` feature (camera-edge limb containment detection) and `overlayHasCameraAsBackground` feature
- `head` and `wholeBodyAndHead` landmark groups (matches iOS/Android SDK)
- `hidden` and `edgeInsets` style keys
- Exported helper types: `ParsedFeature`, `Side`, `LandmarksGroup`, `ROMJoint`, `FitnessExercise`, `QuickPoseEdgeInsets`
- Exported `parseFeatureString` for consumers who want to pre-parse features

### Changed
- Feature parsing moved from native code to JS — native modules now receive structured `ParsedFeature` objects instead of strings + separate `stylesJson`. Simplifies adding new feature types.
- Android: bumped `ai.quickpose:quickpose-core` to `0.19`
- **Breaking:** `QuickPoseConditionalColor.min` / `max` are now optional (`?: number`) instead of `number | null`. Consumers passing `null` should switch to omitting the field or passing `undefined`.

### Removed
- `QuickPoseBasicView` (iOS) — folded into the main `QuickPoseView`
- `stylesJson` prop — styles are now embedded in the feature object

## [0.2.6] - 2026-03-09

### Added
- `featureStyles` prop for per-feature styling with color, line width, font size, arc size, corner radius, and conditional colors
- New exported types: `QuickPoseStyle`, `QuickPoseConditionalColor`

### Removed
- Removed `example-picker` app

## [0.2.5] - 2026-03-09

### Fixed
- Version bump for npm publish

## [0.2.4] - 2026-03-09

### Fixed
- Podspec: read repository URL from object instead of string

## [0.2.3] - 2026-03-09

### Fixed
- Publish workflow: upgrade npm for OIDC trusted publishing support

## [0.2.2] - 2026-03-09

### Fixed
- Publish workflow: remove registry-url to enable OIDC trusted publishing

## [0.2.1] - 2026-03-09

### Added
- Full React Native plugin with iOS and Android native modules
- `QuickPoseView` component with `sdkKey`, `features`, `useFrontCamera`, and `onUpdate` props
- Feature string parsing for overlays, range of motion, fitness, and input features
- Example app with feature picker UI
- GitHub Actions publish workflow with OIDC provenance
- TypeScript types for `QuickPoseViewProps`, `QuickPoseUpdateEvent`, `QuickPoseResult`

## [0.1.0] - 2023-10-16

### Added
- Initial React Native demo app with QuickPose pose estimation running on iOS
- Android native view manager support (2023-11-05)
