# FIDO2/WebAuthn – libraries and developer tools

Copyright (c) 2025–2026 Thomas Winkelmann.

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is provided in [LICENSE](./LICENSE).

SPDX-License-Identifier: `GFDL-1.3-no-invariants-or-later`

[Deutsch (primary version)](./BIBLIOTHEKEN.md) | **English**

Back to the [analysis](./FIDO2_ANALYSIS.en.md).

This selection focuses on FIDO2/WebAuthn. Server libraries can enable security keys as an additional factor as well as passwordless sign-in; the application is responsible for authentication policy and secure integration. CTAP libraries support direct device communication rather than replacing a complete WebAuthn backend.

| Language | Package / registry | Source code | Purpose |
|---|---|---|---|
| PHP | [`web-auth/webauthn-lib`](https://packagist.org/packages/web-auth/webauthn-lib) | [Source](https://github.com/web-auth/webauthn-framework) | Server |
| PHP | [`lbuchs/webauthn`](https://packagist.org/packages/lbuchs/webauthn) | [Source](https://github.com/lbuchs/WebAuthn) | Server |
| PHP / Laravel | [`asbiin/laravel-webauthn`](https://packagist.org/packages/asbiin/laravel-webauthn) | [Source](https://github.com/asbiin/laravel-webauthn) | Framework |
| Python | [`webauthn`](https://pypi.org/project/webauthn/) | [Source](https://github.com/duo-labs/py_webauthn) | Server |
| Python | [`fido2`](https://pypi.org/project/fido2/) | [Source](https://github.com/Yubico/python-fido2) | Server / CTAP |
| TypeScript / JavaScript | [`@simplewebauthn/server`](https://www.npmjs.com/package/@simplewebauthn/server) | [Source](https://github.com/MasterKale/SimpleWebAuthn) | Server |
| TypeScript / JavaScript | [`@simplewebauthn/browser`](https://www.npmjs.com/package/@simplewebauthn/browser) | [Source](https://github.com/MasterKale/SimpleWebAuthn) | Browser |
| TypeScript / JavaScript | [`@passwordless-id/webauthn`](https://www.npmjs.com/package/@passwordless-id/webauthn) | [Source](https://github.com/passwordless-id/webauthn) | Browser / Server |
| Java | [`com.yubico:webauthn-server-core`](https://central.sonatype.com/artifact/com.yubico/webauthn-server-core) | [Source](https://github.com/Yubico/java-webauthn-server) | Server |
| Java | [`com.webauthn4j:webauthn4j-core`](https://central.sonatype.com/artifact/com.webauthn4j/webauthn4j-core) | [Source](https://github.com/webauthn4j/webauthn4j) | Server |
| Go | [`github.com/go-webauthn/webauthn`](https://pkg.go.dev/github.com/go-webauthn/webauthn) | [Source](https://github.com/go-webauthn/webauthn) | Server |
| Rust | [`webauthn-rs`](https://crates.io/crates/webauthn-rs) | [Source](https://github.com/kanidm/webauthn-rs) | Server |
| C# / .NET | [`Fido2`](https://www.nuget.org/packages/Fido2) | [Source](https://github.com/passwordless-lib/fido2-net-lib) | Server |
| Ruby | [`webauthn`](https://rubygems.org/gems/webauthn) | [Source](https://github.com/cedarcode/webauthn-ruby) | Server |
| Elixir | [`wax_`](https://hex.pm/packages/wax_) | [Source](https://github.com/tanguilp/wax) | Server |
| Swift | [`swift-webauthn`](https://github.com/swift-server/webauthn-swift) | [Source](https://github.com/swift-server/webauthn-swift) | Server |
| C / C++ | [`libfido2`](https://developers.yubico.com/libfido2/) | [Source](https://github.com/Yubico/libfido2) | CTAP |
| Go | [`go-libfido2`](https://pkg.go.dev/github.com/keys-pub/go-libfido2) | [Source](https://github.com/keys-pub/go-libfido2) | CTAP bindings |
| Rust | [`libfido2`](https://crates.io/crates/libfido2) | [Source](https://crates.io/crates/libfido2) | CTAP bindings |

## Development and testing tools

- [Chrome DevTools WebAuthn](https://developer.chrome.com/docs/devtools/webauthn/)
- [Chrome DevTools Protocol WebAuthn](https://chromedevtools.github.io/devtools-protocol/tot/WebAuthn/)
- [WebAuthn.io](https://webauthn.io/)
- [passkeys.dev – Libraries](https://passkeys.dev/docs/tools-libraries/libraries/)
- [FIDO Alliance specifications](https://fidoalliance.org/specifications/)
- [MDN Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)

TOTP remains an additional MFA alternative (for example [PyOTP](https://pypi.org/project/pyotp/) for Python and [OTPHP](https://packagist.org/packages/spomky-labs/otphp) for PHP). However, this directory focuses on FIDO2.

Listing does not constitute security certification or a complete maintenance audit. Before integration, check current versions, security advisories, licensing, platform compatibility and maintenance status.
