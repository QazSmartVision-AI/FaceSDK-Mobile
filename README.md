<div align="center">

<img src="https://raw.githubusercontent.com/QazSmartVision-AI/FaceDemo-Android/3873f947be69381008c5ede9001c272928a2fc51/docs/qazsmartvision-logo.png" alt="QazSmartVision.ai" width="360">

# QazSmartVision Face SDK — Mobile

**Face detection, passive liveness and face recognition for Android.**<br>
**Face SDK Pro** adds face attribute analysis. Everything runs on the device, with no network connection.

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?logo=android&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

[SDK highlights](#sdk-highlights) · [What's here](#whats-here) · [SDK editions](#sdk-editions) · [Requirements](#requirements) · [Get started](#get-started) · [Sample apps](#sample-apps) · [Licenses](#licenses)

</div>

## SDK highlights

- 🎯 **High accuracy.** Dedicated models for detection, landmarks, liveness and recognition.
  Passive liveness works from a single image, so users don't have to blink or turn their head,
  and it catches screen attacks, such as a face shown on an **iPhone screen**.
- ⚡ **Fast.** Models load once, in a few hundred milliseconds. After that, each call runs in
  real time on the phone, fast enough for the live camera.
- 📦 **Small footprint.** All of Face SDK's models together are less than **30 MB**. Face SDK Pro
  adds the face attribute models.
- 🔒 **Private and offline.** Images and face templates never leave the device. There's no
  server to run and no network connection to depend on.
- 🧩 **Easy to integrate.** One AAR with no other dependencies, a small API that you call from
  Kotlin or Java, and thread-safe calls.
- 📱 **Wide device support.** Android 6.0 (API 23) or later, on 64-bit and 32-bit ARM devices.

## What's here

| Path | Contents |
| --- | --- |
| `qsvface-basic-release.aar` | Face SDK for Android |
| `qsvface-pro-release.aar` | Face SDK Pro for Android |
| `FaceDemo-Android/` | Android sample apps, as a Git submodule of [FaceDemo-Android](https://github.com/QazSmartVision-AI/FaceDemo-Android) |

## SDK editions

| | Face SDK | Face SDK Pro |
| --- | :---: | :---: |
| Face detection with bounding boxes | ✓ | ✓ |
| Face sharpness score (OFIQ, 0–100) | ✓ | ✓ |
| Passive liveness (anti-spoofing) score | ✓ | ✓ |
| Face templates, 1:1 verification and 1:N identification | ✓ | ✓ |
| Face attributes: head pose (yaw, pitch, roll), estimated age, gender, mask, glasses, eye state, facial expression | — | ✓ |
| Library | `qsvface-basic-release.aar` | `qsvface-pro-release.aar` |

## Requirements

- Android Studio with JDK 17 and Android SDK 34
- An Android 6.0 (API 23) or later device or emulator image with an **ARM** CPU
  (`arm64-v8a` or `armeabi-v7a`)

> [!NOTE]
> The SDK has no x86 libraries, so it can't run on standard x86_64 emulator images. Use a
> real device or an ARM emulator image. If you need x86 or x86_64 libraries,
> [contact us](#licenses) and we can provide them.

## Get started

1. Copy the AAR for your edition into your app, for example into `libs/`, and add it as a
   dependency. The AAR needs no other libraries, and you can call it from Kotlin or Java. The
   SDK runs on ARM devices only, so limit your app to the ARM ABIs:

   ```groovy
   android {
       defaultConfig {
           minSdk 23
           ndk { abiFilters 'arm64-v8a', 'armeabi-v7a' }
       }
   }
   dependencies {
       implementation files('libs/qsvface-pro-release.aar')
   }
   ```

2. Create one `QsvFace`, reuse it, and call it off the main thread:

   ```kotlin
   val qsv = QsvFace.create(context, license)            // throws FaceException

   val face = qsv.detect(bitmap)[0]                      // largest face first
   val sharpness = face.sharpness                        // 0..100, higher is sharper
   val live = qsv.checkLiveness(bitmap, face).score >= 0.5f

   val template = qsv.extractTemplate(bitmap, face)
   val samePerson = FaceTemplate.verify(template, enrolledTemplate) >= 0.80f
   ```

   The SDK returns scores, and your app chooses the thresholds. The values above are the ones
   the sample apps use.

The [FaceDemo-Android README](https://github.com/QazSmartVision-AI/FaceDemo-Android#readme)
covers the rest of the API, including face attributes, storing templates and the license errors.

## Sample apps

Clone with the submodule to get the Android samples:

```sh
git clone --recurse-submodules https://github.com/QazSmartVision-AI/FaceSDK-Mobile.git
```

If you already cloned without it, run `git submodule update --init`.

`FaceDemo-Android/` contains two Kotlin projects, each with a Basic and a Pro app:

- **Quickstart:** walks through the SDK calls for 1:1 verification and 1:N identification.
  Start here to learn the API.
- **Face Demo:** a product-style app for enrolling faces and identifying people from photos or
  the live camera. The live camera can stop as soon as an enrolled person is recognized and
  show the camera face next to the enrolled photo.

See its [README](https://github.com/QazSmartVision-AI/FaceDemo-Android#readme) for build steps
and requirements.

## Licenses

The SDK needs a license to run. Pass it to `QsvFace.create(context, license)` as a string that
starts with `QSVL1.`. Each license covers one SDK edition (Face SDK or Face SDK Pro) and your
app's application ID. The sample apps include development licenses, so they run as soon as you
build them.

> [!IMPORTANT]
> **To get a license for your app, contact us.** Include your app's application ID and the
> edition you need (Face SDK or Face SDK Pro).
>
> - Email: [info@qazsmartvision.com](mailto:info@qazsmartvision.com)
> - WhatsApp: [+1 (840) 213-0884](https://wa.me/18402130884)
