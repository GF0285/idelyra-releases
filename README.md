# IDELYRA releases

Signed Android packages for [IDELYRA](https://idelyra.pages.dev), an offline app for preparing copies of identity documents on your device.

The app source is private. This repository holds built release packages only. It does not contain source code, keystores, signing keys or symbol files.

- Website and install guide: https://idelyra.pages.dev
- Privacy policy: https://idelyra.pages.dev/privacy/
- Current version: 1.0.0+1 (18 November 2026)

## Files in the v1.0.0 release

| File | Use |
| --- | --- |
| `idelyra-1.0.0+1-arm64-v8a.apk` | Almost every phone and tablet from the last eight years. Use this one. |
| `idelyra-1.0.0+1-armeabi-v7a.apk` | Older 32-bit ARM devices only |
| `idelyra-1.0.0+1-x86_64.apk` | x86_64 emulators and some Chromebooks |
| `idelyra-1.0.0+1-universal.apk` | All of the above in one file, if you are unsure |
| `SHA256SUMS` | SHA-256 digests of the four APKs |

Checksums are also in [SHA256SUMS](SHA256SUMS) in this repository. The APKs are attached to the [v1.0.0 release](https://github.com/GF0285/idelyra-releases/releases/tag/v1.0.0).

Signing certificate SHA-256:

```
c3b68180eaa26999cdd964368b186430046118a74049bbc8c180dda44a13fc4b
```

`apksigner verify --print-certs` should show `CN=IDELYRA Release, O=IDELYRA, C=ES` and that digest.

Version 1.0.0+1 is a release candidate. It is signed and was tested with automated tests on a Linux build machine. It has not yet been verified on a physical Android device.

Minimum system: Android 7.0 (API 24). Package name: `com.idelyra.app`.

IDELYRA does not verify or certify documents and gives them no legal validity.
