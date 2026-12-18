<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android#fr-android"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/FaceOnLive"><b>Try live demos</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android"><b>Talk to us</b></a>
</p>

# FaceOnLive — Face Recognition, Liveness & Attribute SDK for Android

On-device face detection, **face liveness (anti-spoofing)**, 1:1 / 1:N face matching, **and facial attribute analysis** (age, gender, emotion, and more) for Android. All processing runs locally.

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android) on-premises biometric SDK suite.

<!-- faceonlive-seo:start -->
## Face recognition & liveness on Android: FAQ

**What is a face recognition SDK for Android?**
A library you embed to detect faces, match two faces (1:1) and identify people against enrolled faces (1:N). This SDK also includes passive liveness detection to reject printed photos, screen replays and masks, and it runs on the phone with no cloud calls.

**How does liveness detection stop spoofing in an eKYC flow?**
Run it on the selfie before you trust the face match. Combine it with a check that the ID document is genuine, and keep a manual review path for borderline scores.

**Does it work offline? Where does biometric data go?**
It works offline. Images and biometric data stay on the device; nothing is sent to FaceOnLive.

**Can it estimate age, gender and emotion?**
Yes. In addition to recognition and liveness this SDK returns facial attributes: age, gender and expression.

**Can I use it for face attendance, access control or customer identification?**
Yes. Enrol people once, then identify them against the gallery (1:N), or match a selfie to a single ID portrait (1:1) for eKYC.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android). License keys are bound to your Android `applicationId`.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| Face recognition + liveness (Android) | [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) |
| Face liveness / anti-spoofing (Android) | [Face-Liveness-Detection-SDK-Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) |
| ID card, passport & driver license OCR (with document liveness) (Android) | [ID-Card-Passport-Recognition-SDK-Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) |
| Face attendance system (open source) | [face-attendance-system](https://github.com/FaceOnLive/face-attendance-system) |
| Face access control (open source) | [face-access-control](https://github.com/FaceOnLive/face-access-control) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Android docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android#fr-android) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android).

<!-- faceonlive-seo:end -->

## Features
- Face detection with landmarks and a **liveness score**.
- Face template extraction and similarity comparison.
- **Facial attributes**: age, gender, and expression estimation.
- Fully on-device and offline.

## Requirements
| | |
|---|---|
| Min Android SDK | 24 (Android 7.0) |
| Compile / Target SDK | 34 |
| Language | Kotlin / Java |
| Permissions | `CAMERA` |

## Setup
1. Open the project in **Android Studio**.
2. Get a license key — free trial at **https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android**.
3. This demo reads the key from `app/src/main/assets/license`. Replace the `<YOUR_LICENSE_KEY>` placeholder in that file with your key.
4. Build and run on a device.

## Quick start
```kotlin
import com.bio.facesdk.FaceSDK

val license = assets.open("license").bufferedReader().use { it.readText() }
if (FaceSDK.setActivation(license) == FaceSDK.SDK_SUCCESS) {
    FaceSDK.init(assets)
}

val faces = FaceSDK.faceDetection(bitmap)   // includes liveness + attributes
```

## API reference
| Method | Description | Returns |
|---|---|---|
| `setActivation(license)` | Activate with your license key. | `SDK_SUCCESS` or error |
| `init(assets)` | Load the face + attribute models. | `SDK_SUCCESS` or error |
| `faceDetection(bitmap)` | Detect faces with landmarks, liveness score, and attributes. | list of faces |
| `templateExtraction(bitmap, face)` | Extract a face's feature template. | template |
| `similarityCalculation(t1, t2)` | Compare two templates. | `0.0–1.0` |

**Status codes:** `SDK_SUCCESS`, `SDK_LICENSE_KEY_ERROR`, `SDK_LICENSE_APPID_ERROR`, `SDK_LICENSE_EXPIRED`, `SDK_NO_ACTIVATED`, `SDK_INIT_ERROR`.

## License & support
Requires a valid license key — get one at **[faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-Attribute-SDK-Android)**. Never commit your key or the `license` asset with a real key. Questions: contact@faceonlive.com

## 📦 Full SDK download
This repository contains the source/demo code only. Download the complete SDK — engine libraries and models, with full project structure — from the [Releases](../../releases) page and extract it over this project.
