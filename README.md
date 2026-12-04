# Awesome Flutter Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Securing, attacking and analyzing mobile apps built with [Flutter](https://flutter.dev) and Dart.

Flutter apps ship Dart code compiled ahead-of-time into a custom snapshot format and use their own networking stack, so many standard mobile AppSec tools and techniques do not work on them out of the box. This list collects the resources, packages and tools that do.

## Contents

- [Articles, Guidelines & Checklists](#articles-guidelines--checklists)
- [Authentication & Biometrics](#authentication--biometrics)
- [Network Security & Pinning](#network-security--pinning)
- [Reverse Engineering & Pentesting](#reverse-engineering--pentesting)
- [Runtime Protection (RASP) & Obfuscation](#runtime-protection-rasp--obfuscation)
- [Secure Storage & Cryptography](#secure-storage--cryptography)
- [Static & Dynamic Analysis (SAST/DAST)](#static--dynamic-analysis-sastdast)
- [Vulnerable Apps (Sandboxes)](#vulnerable-apps-sandboxes)

## Articles, Guidelines & Checklists

*Must-read documentation and standards for securing Flutter apps.*

- [Official Flutter Security Documentation](https://docs.flutter.dev/security) - Baseline security expectations and threat model from the Flutter team.
- [OWASP Mobile Application Security (MAS)](https://mas.owasp.org/) - Industry standard for mobile AppSec verification (MASVS).
- [OWASP Mobile Application Security Testing Guide (MASTG)](https://mas.owasp.org/MASTG/) - Hands-on testing techniques that map to the MASVS controls.
- [Dart Security Advisories](https://dart.dev/tools/pub/security-advisories) - How `dart pub` surfaces known vulnerabilities in your dependencies.
- [Reverse Engineering Flutter Apps](https://blog.tst.sh/reverse-engineering-flutter-apps-part-1/) - In-depth walkthrough of the Dart AOT snapshot format and how to read it.
- [Intercepting Flutter Traffic on iOS and Android](https://blog.nviso.eu/2022/08/18/intercept-flutter-traffic-on-ios-and-android-http-https-dio-pinning/) - NVISO guide to proxying Flutter HTTP(S) traffic, including Dio and pinned connections.

## Authentication & Biometrics

*Secure user validation and hardware-backed credential management.*

- [local_auth](https://pub.dev/packages/local_auth) - Official Flutter package for hardware-backed biometric authentication (Face ID/Touch ID/fingerprint).
- [flutter_appauth](https://pub.dev/packages/flutter_appauth) - OAuth 2.0 and OpenID Connect with PKCE, wrapping the native AppAuth SDKs.
- [passkeys](https://pub.dev/packages/passkeys) - Passkey (WebAuthn/FIDO2) sign-in for Android and iOS.
- [biometric_storage](https://pub.dev/packages/biometric_storage) - Combines secure storage with biometric authentication gates.

## Network Security & Pinning

*Packages to ensure data in transit cannot be intercepted via MITM attacks.*

- [http_certificate_pinning](https://pub.dev/packages/http_certificate_pinning) - Maintained plugin for verifying certificate fingerprints before requests, with Dio and `http` support.
- [Approov for Flutter](https://github.com/approov/approov-service-flutter-httpclient) - Commercial app attestation with dynamic certificate pinning for Flutter HTTP clients.

## Reverse Engineering & Pentesting

*Tools specifically tailored for dissecting and manipulating compiled Flutter apps.*

- [blutter](https://github.com/worawit/blutter) - Dart AOT reverse engineering tool for Android and iOS arm64 binaries.
- [reFlutter](https://github.com/Impact-I/reFlutter) - Framework for intercepting Flutter HTTPS traffic via a patched engine.
- [disable-flutter-tls-verification](https://github.com/NVISOsecurity/disable-flutter-tls-verification) - Frida script that disables Flutter's TLS verification without repackaging the app.
- [kill_flutter](https://github.com/f3rb123/kill_flutter) - SSL pinning bypass for Android and iOS that does not rely on per-version pattern databases.
- [FlutterTap](https://github.com/script-or-script/FlutterTap) - Zygisk module that bypasses BoringSSL certificate verification in `libflutter.so` and redirects traffic to a proxy, persistent across reboots and without a Frida session.
- [darter](https://github.com/mildsunrise/darter) - Python library for parsing and analyzing Dart snapshots.
- [Frida](https://frida.re/) - Dynamic instrumentation toolkit for bypassing SSL pinning and jailbreak detection.
- [objection](https://github.com/sensepost/objection) - Frida-powered runtime mobile exploration toolkit.
- [jadx](https://github.com/skylot/jadx) - Dex to Java decompiler for inspecting the Android host layer and platform channels of Flutter apps.

## Runtime Protection (RASP) & Obfuscation

*Tools to defend against tampering and malicious environments.*

- [freeRASP for Flutter](https://pub.dev/packages/freerasp) - RASP plugin that detects root, jailbreak, hooking frameworks and tampering at runtime.
- [firebase_app_check](https://pub.dev/packages/firebase_app_check) - Verifies that backend requests come from your genuine app using Play Integrity and App Attest.
- [Dart Obfuscation (Official)](https://docs.flutter.dev/deployment/obfuscate) - Official guide to obfuscating Dart code and splitting debug info from release builds.
- [envied](https://pub.dev/packages/envied) - Compiles environment variables into obfuscated Dart code instead of shipping a plain `.env` file.
- [safe_device](https://pub.dev/packages/safe_device) - Detects rooted/jailbroken devices, emulators and mock locations.
- [screen_protector](https://pub.dev/packages/screen_protector) - Prevents screenshots and screen recording and hides content in the app switcher.
- [no_screenshot](https://pub.dev/packages/no_screenshot) - Toggles screenshot and screen recording protection at runtime.

## Secure Storage & Cryptography

*Packages for storing secrets and performing cryptographic operations.*

- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage) - Most-used package for secure key-value storage backed by Keychain and Keystore.
- [cryptography](https://pub.dev/packages/cryptography) - High-performance cryptography supporting AES, ChaCha20 and Ed25519.
- [pointycastle](https://pub.dev/packages/pointycastle) - Pure Dart implementation of a broad range of cryptographic algorithms.
- [sqflite_sqlcipher](https://pub.dev/packages/sqflite_sqlcipher) - SQLite with SQLCipher full-database encryption.
- [hive_ce](https://pub.dev/packages/hive_ce) - Maintained fork of Hive, a lightweight NoSQL database with built-in AES-256 encryption.

## Static & Dynamic Analysis (SAST/DAST)

*Frameworks for scanning binaries and source code for misconfigurations.*

- [MobSF (Mobile Security Framework)](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - All-in-one framework for scanning APK and IPA files.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Scans `pubspec.lock` for dependencies with known vulnerabilities.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Detects API keys and other secrets committed to your repository.
- [APKLeaks](https://github.com/dwisiswant0/apkleaks) - Extracts URIs, endpoints and secrets from APK files.
- [FlutterGuard](https://github.com/anasfik/FlutterGuard) - Offline Android app that inspects an installed Flutter app or APK on the device: manifest policy, compiled library, endpoints and exposed strings, with local reports.

## Vulnerable Apps (Sandboxes)

*Practice your hacking and static analysis skills on intentionally vulnerable applications.*

- [DVMA (Damn Vulnerable Mobile App)](https://github.com/cpeoples/dvma) - Flutter app for Android and iOS with 200+ vulnerable modules mapped to OWASP MASVS/MASTG, the Mobile Top 10 and CWE, including LLM and agentic AI scenarios.
- [DVFA (Damn Vulnerable Flutter App)](https://github.com/Schmiemandev/dvfa) - Deliberately vulnerable banking app with 15 challenges mapped to the OWASP Mobile Top 10 (2024) and MASVS v2, with a Dockerized mock backend.

## Contributing

Contributions are welcome! Read the [contribution guidelines](contributing.md) first.
