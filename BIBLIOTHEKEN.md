# FIDO2/WebAuthn – Bibliotheken und Entwicklungswerkzeuge

Copyright (c) 2025–2026 Thomas Winkelmann.

Dieses Dokument darf unter den Bedingungen der GNU Free Documentation License, Version 1.3 oder einer späteren von der Free Software Foundation veröffentlichten Version, vervielfältigt, verbreitet und/oder bearbeitet werden; ohne unveränderliche Abschnitte, ohne vordere und ohne hintere Umschlagtexte. Der vollständige Lizenztext befindet sich in [LICENSE](./LICENSE).

SPDX-License-Identifier: `GFDL-1.3-no-invariants-or-later`

**Deutsch (Hauptfassung)** | [English](./LIBRARIES.en.md)

Zurück zur [Analyse](./FIDO2_ANALYSE.md).

Diese Auswahl konzentriert sich auf FIDO2/WebAuthn. Serverseitige Bibliotheken können sowohl die Verwendung eines Sicherheitsschlüssels als zusätzlichen Faktor als auch passwortlose Anmeldungen ermöglichen; die konkrete Anmeldepolitik und sichere Integration liegen bei der Anwendung. CTAP-Bibliotheken sind für direkte Gerätekommunikation gedacht, nicht als Ersatz für ein vollständiges WebAuthn-Backend.

| Sprache | Paket / Paketquelle | Quellcode | Einsatz |
|---|---|---|---|
| PHP | [`web-auth/webauthn-lib`](https://packagist.org/packages/web-auth/webauthn-lib) | [Quellcode](https://github.com/web-auth/webauthn-framework) | Server |
| PHP | [`lbuchs/webauthn`](https://packagist.org/packages/lbuchs/webauthn) | [Quellcode](https://github.com/lbuchs/WebAuthn) | Server |
| PHP / Laravel | [`asbiin/laravel-webauthn`](https://packagist.org/packages/asbiin/laravel-webauthn) | [Quellcode](https://github.com/asbiin/laravel-webauthn) | Framework |
| Python | [`webauthn`](https://pypi.org/project/webauthn/) | [Quellcode](https://github.com/duo-labs/py_webauthn) | Server |
| Python | [`fido2`](https://pypi.org/project/fido2/) | [Quellcode](https://github.com/Yubico/python-fido2) | Server / CTAP |
| TypeScript / JavaScript | [`@simplewebauthn/server`](https://www.npmjs.com/package/@simplewebauthn/server) | [Quellcode](https://github.com/MasterKale/SimpleWebAuthn) | Server |
| TypeScript / JavaScript | [`@simplewebauthn/browser`](https://www.npmjs.com/package/@simplewebauthn/browser) | [Quellcode](https://github.com/MasterKale/SimpleWebAuthn) | Browser |
| TypeScript / JavaScript | [`@passwordless-id/webauthn`](https://www.npmjs.com/package/@passwordless-id/webauthn) | [Quellcode](https://github.com/passwordless-id/webauthn) | Browser / Server |
| Java | [`com.yubico:webauthn-server-core`](https://central.sonatype.com/artifact/com.yubico/webauthn-server-core) | [Quellcode](https://github.com/Yubico/java-webauthn-server) | Server |
| Java | [`com.webauthn4j:webauthn4j-core`](https://central.sonatype.com/artifact/com.webauthn4j/webauthn4j-core) | [Quellcode](https://github.com/webauthn4j/webauthn4j) | Server |
| Go | [`github.com/go-webauthn/webauthn`](https://pkg.go.dev/github.com/go-webauthn/webauthn) | [Quellcode](https://github.com/go-webauthn/webauthn) | Server |
| Rust | [`webauthn-rs`](https://crates.io/crates/webauthn-rs) | [Quellcode](https://github.com/kanidm/webauthn-rs) | Server |
| C# / .NET | [`Fido2`](https://www.nuget.org/packages/Fido2) | [Quellcode](https://github.com/passwordless-lib/fido2-net-lib) | Server |
| Ruby | [`webauthn`](https://rubygems.org/gems/webauthn) | [Quellcode](https://github.com/cedarcode/webauthn-ruby) | Server |
| Elixir | [`wax_`](https://hex.pm/packages/wax_) | [Quellcode](https://github.com/tanguilp/wax) | Server |
| Swift | [`swift-webauthn`](https://github.com/swift-server/webauthn-swift) | [Quellcode](https://github.com/swift-server/webauthn-swift) | Server |
| C / C++ | [`libfido2`](https://developers.yubico.com/libfido2/) | [Quellcode](https://github.com/Yubico/libfido2) | CTAP |
| Go | [`go-libfido2`](https://pkg.go.dev/github.com/keys-pub/go-libfido2) | [Quellcode](https://github.com/keys-pub/go-libfido2) | CTAP-Bindings |
| Rust | [`libfido2`](https://crates.io/crates/libfido2) | [Quellcode](https://crates.io/crates/libfido2) | CTAP-Bindings |

## Entwicklungs- und Testwerkzeuge

- [Chrome DevTools WebAuthn](https://developer.chrome.com/docs/devtools/webauthn/)
- [Chrome DevTools Protocol WebAuthn](https://chromedevtools.github.io/devtools-protocol/tot/WebAuthn/)
- [WebAuthn.io](https://webauthn.io/)
- [passkeys.dev – Libraries](https://passkeys.dev/docs/tools-libraries/libraries/)
- [FIDO Alliance specifications](https://fidoalliance.org/specifications/)
- [MDN Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)

TOTP bleibt eine ergänzende MFA-Alternative (beispielsweise [PyOTP](https://pypi.org/project/pyotp/) für Python und [OTPHP](https://packagist.org/packages/spomky-labs/otphp) für PHP). Der Schwerpunkt dieses Verzeichnisses liegt jedoch auf FIDO2.

Die Auflistung ist keine Sicherheitszertifizierung oder vollständige Wartungsprüfung. Vor einer Integration müssen aktuelle Versionen, Sicherheitsmeldungen, Lizenz, Plattformkompatibilität und Wartungsstatus geprüft werden.
