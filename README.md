# camera\_android\_camerax

The Android implementation of [`camera`][1] built with the [CameraX library][2].

*Note*: If any of [the limitations](#limitations) prevent you from using
using `camera_android_camerax` or if you run into any problems, please report
these issues under [`flutter/flutter`][5] with `[camerax]` in the title.
You may also opt back into the [`camera_android`][9] implementation if you need.

## Usage

As of `camera: ^0.11.0`, this package is [endorsed][3], which means you can
simply use `camera` normally. This package will be automatically be included
in your app when you do, so you do not need to add it to your `pubspec.yaml`.

However, if you `import` this package to use any of its APIs directly, you
should add it to your `pubspec.yaml` as usual.

## Limitations

### 240p resolution configuration for video recording

240p resolution configuration for video recording is unsupported by CameraX, and thus,
the plugin will fall back to target 480p (`ResolutionPreset.medium`) if configured with
`ResolutionPreset.low`.

### Setting stream options for video capture

Calling `startVideoCapturing` with `VideoCaptureOptions` configured with
`streamOptions` is currently unsupported do to
limitations of the platform interface,
and thus that parameter will silently be ignored.

## What requires Android permissions

### Writing to external storage to save image files

In order to save captured images and videos to files on Android 10 and below, CameraX
requires specifying the `WRITE_EXTERNAL_STORAGE` permission (see [the CameraX documentation][10]).
This is already done in the plugin, so no further action is required on your end.

To understand the privacy impact of specifying the `WRITE_EXTERNAL_STORAGE` permission, see the
[`WRITE_EXTERNAL_STORAGE` documentation][11]. We have seen apps also have the [`READ_EXTERNAL_STORAGE`][13]
permission automatically added to the merged Android manifest; it appears to be implied from
`WRITE_EXTERNAL_STORAGE`. If you do not want the `READ_EXTERNAL_STORAGE` permission to be included
in the merged Android manifest of your app, then take the following steps to remove it:

1. Ensure that your app nor any of the plugins that it depends on require the `READ_EXTERNAL_STORAGE` permission.
2. Add the following to your app's `your_app/android/app/src/main/AndroidManifest.xml`:

```xml
  <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    tools:node="remove" />
```

### Notes on video capture

#### Custom Video Recording Path

If you wish to record a video to a custom file path, you may specify `videoOutputPath` when calling `startVideoRecording()`. Although it is possible to use an absolute path like `/storage/emulated/0/Download/video.mp4`, this is a fragile practice and may fail on many devices or Android versions due to **Scoped Storage** restrictions.

- **Best Practice:** Always use the [path_provider](https://pub.dev/packages/path_provider) package to fetch a safe, writable directory.
- **Recommended Directory:** Use `getTemporaryDirectory()` or `getApplicationDocumentsDirectory()`.

#### Setting description while recording
To avoid cancelling any active recording when calling `setDescriptionWhileRecording`,
you must start the recording with `startVideoCapturing` with `enablePersistentRecording` set to `true`.


### Notes on image streaming

#### Allowing image streaming in the background

As of Android 14, to allow for background image streaming, you will need to specify the foreground
[`TYPE_CAMERA`][12] foreground service permission in your app's manifest. Specifically, in
`your_app/android/app/src/main/AndroidManifest.xml` add the following:

```xml
<manifest ...>
  <uses-permission android:name="android.permission.FOREGROUND_SERVICE_CAMERA" />
  ...
</manifest>
```

#### Configuring NV21 image format

If you initialize a `CameraController` with `ImageFormatGroup.nv21`, then streamed images will
still have the `ImageFormatGroup.yuv420` format, but their image data will be formatted in NV21.
See https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis#OUTPUT_IMAGE_FORMAT_NV21().

## Contributing

For more information on contributing to this plugin, see [`CONTRIBUTING.md`](CONTRIBUTING.md).

<!-- Links -->

[1]: https://pub.dev/packages/camera
[2]: https://developer.android.com/training/camerax
[3]: https://flutter.dev/to/endorsed-federated-plugin
[4]: https://pub.dev/packages/camera_android
[5]: https://github.com/flutter/flutter/issues/new/choose
[6]: https://developer.android.com/media/camera/camerax/architecture#combine-use-cases
[7]: https://developer.android.com/reference/android/hardware/camera2/CameraMetadata#INFO_SUPPORTED_HARDWARE_LEVEL_3
[8]: https://developer.android.com/reference/android/hardware/camera2/CameraMetadata#INFO_SUPPORTED_HARDWARE_LEVEL_LIMITED
[9]: https://pub.dev/packages/camera_android#usage
[10]: https://developer.android.com/media/camera/camerax/architecture#permissions
[11]: https://developer.android.com/reference/android/Manifest.permission#WRITE_EXTERNAL_STORAGE
[12]: https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE_CAMERA
[13]: https://developer.android.com/reference/android/Manifest.permission#READ_EXTERNAL_STORAGE
[148013]: https://github.com/flutter/flutter/issues/148013

---

## Fork notes (xcc3641)

Patched copy of `camera_android_camerax` used by CocoCut (flutter_yige).

**Why:** upstream binds the `VideoCapture` use case inside `startVideoCapturing`
and unbinds it again in `stopVideoRecording`, so every shutter press
reconfigures the CameraX capture session and the preview visibly stalls.
Measured on a Pixel 8 Pro (Android 17), `recording_start_ms` was 436–511 ms and
did not improve on repeat presses. With `VideoCapture` bound from camera
start-up it is 33–60 ms.

Five commits sit on top of the pristine import, and all five have to survive an
upgrade: one is the Dart shutter patch, three are Java fixes for a preview
surface lifetime crash, and one slims what camera start-up asks of the HAL.

**Patch 1 — shutter stall** (`9c8776c`, one file,
`lib/src/android_camera_camerax.dart`):

1. `createCameraWithSettings` binds `VideoCapture` instead of `ImageAnalysis` as
   the third use case, with a fallback to upstream's layout for LEGACY devices
   that cannot do Preview + ImageCapture + VideoCapture.
2. `stopVideoRecording` no longer unbinds `VideoCapture`.
3. `_configureImageAnalysis` unbinds `VideoCapture` first, so image streaming
   still only ever asks CameraX for three concurrent use cases.

Point 3 matters: asking for four use cases makes CameraX re-solve the stream
configuration and the preview/recording rotation comes back wrong.

**Patches 2–4 — preview surface lifetime** (`ed5e233`, `7fb39cd`, `8d6294a`).
When the activity finishes or is killed with the preview open and Dart never
reaches `releaseSurfaceProvider`, CameraX keeps feeding frames into a live
`SurfaceProducer`. Once the engine has detached, Flutter schedules an engine
frame per image and the main thread throws `FlutterJNI is not attached to
native`, killing the app. The three commits, in order:

1. `ed5e233` — `CameraAndroidCameraxPlugin.onDetachedFromEngine` calls
   `releasePreviewSurfaces()`, which detaches every `Preview` from its producer
   and releases it. `PreviewProxyApi.releaseAllSurfaceProducers` does the work.
2. `7fb39cd` — a `requestSurface` posted before that release can still land
   afterwards; it is now declined with `willNotProvideSurface()` instead of
   building an ImageReader nobody closes.
3. `8d6294a` — the producer is tracked in `surfaceProducers` *before* the
   provider is handed to CameraX, otherwise the first request trips the check
   added in `7fb39cd` and the preview never gets a surface.

**Patch 5 — faster camera start** (`616afa0`; `lib/src/android_camera_camerax.dart`,
`PreviewProxyApi`, `VideoCaptureProxyApi`, `pigeons/camerax_library.dart` and both
generated files). Aimed at a `capture_ready` median of 1 s or less on a Galaxy
S25 Ultra: start-up configured a heavier session than CocoCut needs, then
reconfigured it right after for stabilization.

1. `initializeCamera` binds Preview + VideoCapture only. `ImageCapture` (a JPEG
   stream CocoCut never uses) is created and bound on the first `takePicture`,
   which makes the documented Preview + VideoCapture + ImageCapture trio. This
   replaces patch 1's start-up layout; the fallback is Preview alone.
   `lockCaptureOrientation` and the streaming paths no longer force-unwrap
   `imageCapture` / `imageAnalysis`; a use case created later picks up the
   locked rotation.
2. Video stabilization is set on the Preview and VideoCapture builders through
   `Camera2Interop.Extender` (new `videoStabilizationMode` constructor
   argument), so the session is created with it. Before, `camera` applied it
   after binding with `Camera2CameraControl.addCaptureRequestOptions`, and
   Samsung/Qualcomm HALs reconfigure the session for that key.
3. **Stabilization never changes on a running session.** The app sets
   `videoStabilizationForNextSession` on the platform instance before creating
   the camera; the builders get that mode or its best supported fallback (OFF
   is always 0, the others fall back level3 → level2 → level1 → OFF; nothing
   set means level1). `setVideoStabilizationMode` checks the mode and stores
   it there for the next session; it never calls
   `Camera2CameraControl.addCaptureRequestOptions`. Pushing a different mode
   restarts the CameraX session, and on a Pixel 8 Pro that restart left the
   camera stuck initializing or failing to close. To change stabilization,
   create the camera again. CocoCut's four levels end as: off → OFF; standard,
   cinematic and cinematic extended → ON (the plugin only maps OFF and ON).
4. The supported stabilization modes are read once per camera, reusing the
   `Camera2CameraInfo` from `availableCameras` (`camera` asks for them twice
   per `setVideoStabilizationMode`), and ImageCapture's
   `getDefaultDisplayRotation` call at start-up went with it.
5. **First-frame signal.** Every Preview carries a session capture callback
   (`Camera2Interop.Extender.setSessionCaptureCallback`) that flips a flag on
   the first completed capture; `AndroidCameraCameraX.hasStreamedFrame(id)`
   reads it (pigeon `Preview.hasStreamedFrame`). It is false for a camera a
   later `createCamera` replaced: the plugin keeps one `preview`, one
   `processCameraProvider` and `dispose` unbinds everything, so two cameras
   alive at once leave one black. CocoCut waits for this flag before calling
   the camera ready.

`setDescriptionWhileRecording` carries the old camera's builder value to the
new one. The Pigeon outputs were
edited by hand; regenerating outside flutter/packages reformats ~8k lines.

**Upstream status:** `main` still has the shutter behaviour. flutter/flutter#143049
reports the same symptom and was closed without a root cause. The surface
lifetime crash is ours to keep until it is reported upstream.

**Upgrading:**

1. Replace the tree with the new pub.dev release and commit it as
   `Import camera_android_camerax <version> from pub.dev (pristine)`, the way
   `9ce70c7` did for 0.7.6+1.
2. `git cherry-pick 9c8776c ed5e233 7fb39cd 8d6294a 616afa0` — all five, in
   that order. The Java ones sit on `PreviewProxyApi`, `ProxyApiRegistrar` and
   `CameraAndroidCameraxPlugin`, whose Pigeon-generated signatures move between
   releases, so expect conflicts; resolve them keeping the behaviour described
   above rather than dropping a commit. For `616afa0`, re-add the
   `videoStabilizationMode` arguments in `pigeons/camerax_library.dart` and run
   `dart run pigeon --input pigeons/camerax_library.dart`. Keep
   `videoStabilizationForNextSession` and the no-push rule.
3. Bump `ref:` to the new commit in `Flutter/flutter_cococut/pubspec.yaml` and
   `Flutter/flutter_cococut-mock/pubspec.yaml`, then `flutter pub get` and check
   the new `resolved-ref` in `pubspec.lock`.
4. On device: `recording_start_ms` should stay at 33–60 ms across repeated
   presses, and opening the camera then finishing the activity must not raise
   `FlutterJNI is not attached to native`. Each stabilization level should
   match the previous build, and `capture_ready` should not regress.
