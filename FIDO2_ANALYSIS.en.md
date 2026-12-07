# FIDO2 and WebAuthn: An analysis of benefits, limitations and responsibility

Copyright (c) 2025–2026 Thomas Winkelmann.

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is provided in [LICENSE](./LICENSE).

SPDX-License-Identifier: `GFDL-1.3-no-invariants-or-later`

[Deutsch (primary version)](./FIDO2_ANALYSE.md) | **English**

## Introduction

FIDO2 and WebAuthn represent a fundamental change in digital authentication. This analysis examines technical and practical advantages, limitations, and why developers who refuse to consider modern authentication should reconsider their professional approach.

## What is FIDO2/WebAuthn?

FIDO2 combines the W3C Web Authentication API (WebAuthn) and the Client to Authenticator Protocol (CTAP), which connects clients with external authenticators such as USB security keys.

- Public-key signatures replace shared authentication secrets.
- PINs and biometric verification can be handled locally.
- Credentials are bound to the relying party, making authentication phishing-resistant.

## FIDO2 as MFA and passkeys as a passwordless alternative

Support for FIDO2/WebAuthn must not be equated with mandatory password removal. This project criticizes **password-only authentication**, not passwords themselves.

- **Preferred model:** Username or email address, password, and an additional FIDO2/WebAuthn factor, preferably a physical security key.
- **Passwordless alternative:** Sign-in with a passkey or suitable FIDO2 authenticator using local user verification, such as a PIN or biometrics.
- **Additional MFA alternative:** TOTP under RFC 6238, recognizing that TOTP is not phishing-resistant.

The additional factor can be requested before, after, or within the same login flow as the password. All checks required by the selected authentication method must succeed before an authenticated session is issued.

Physical FIDO2 security keys can also store passkeys. The distinction is therefore about the authentication flow and required factors, not just hardware. Passwordless authentication with local user verification can also combine multiple factors.

Providers should support both FIDO2 sign-in models, allow multiple authenticators, and preserve vendor-independent choice without mandatory smartphones or cloud services. Recovery must not silently undermine the selected security level.

## Benefits

### 1. Stronger security

Passwords can be stolen, reused and entered into fraudulent websites. WebAuthn uses a challenge-response signature bound to the relying party and origin. A stolen public key cannot generate a valid signature. Unique credentials reduce credential stuffing and properly implemented WebAuthn resists phishing and replay attacks.

Device-bound private keys remain on the authenticator; synchronized passkeys can be securely transferred between devices. WebAuthn does not eliminate all risks: server compromise, stolen sessions, insecure recovery, and alternative login paths remain relevant.

### 2. Improved usability

Passkeys can make sign-in faster and reduce password fatigue. Users can authenticate using a local PIN, biometrics or a hardware key, depending on the authenticator. Synchronized passkeys facilitate cross-device use without requiring every credential to be tied to a single device.

### 3. Reduced operational costs

Password resets, account recovery and related support generally create operating costs for service providers, not customer recovery fees. Passwordless deployments may reduce password resets; password plus FIDO2 MFA still involves password support. Both models need secure recovery. Savings depend on the service and implementation.

### 4. Future readiness and standards

WebAuthn is an open W3C standard supported by major browser and operating-system ecosystems. It is relevant to modern digital identity and zero-trust architectures. Regulatory and certification compliance depends on the full system and its implementation; FIDO2 alone does not guarantee compliance.

### 5. Developer friendliness

A standardized browser API, documentation and libraries such as SimpleWebAuthn, webauthn4j and go-webauthn make implementation accessible. Existing applications can add WebAuthn progressively rather than replacing their entire login system at once.

## Limitations and mitigations

### 1. Compatibility and adoption

Older browsers and devices may lack support. Offer clearly documented alternatives and a gradual migration path. Platform authenticators and external keys can accommodate different user needs. Explain registration, authentication and recovery in accessible language.

### 2. Implementation complexity

Developers need to understand challenges, signature validation, relying-party IDs, origins, attestation and error handling. Maintained libraries reduce complexity but do not replace careful integration and testing. Store credential metadata properly and validate all relevant protocol requirements.

### 3. Account recovery

A lost authenticator can lock a user out. Support multiple authenticators, securely generated recovery codes and carefully verified recovery workflows. Avoid recovery paths that silently undermine stronger authentication. Existing password systems can migrate incrementally.

### 4. Privacy and cross-device use

Distinguish device-bound credentials from synchronized passkeys. Local biometric verification does not require sending biometric templates to the relying party. Users should be able to choose compatible authenticators without being forced into a particular vendor ecosystem.

### 5. Organizational challenges

Identity platforms may already provide WebAuthn, while legacy integrations need additional work. Start with privileged accounts and expand. Hardware costs can be reduced through platform authenticators and virtual test devices; physical keys remain useful for final interoperability tests.

Basic FIDO2 keys are available at modest prices in the EU. For example, [Yubico lists its Security Key NFC](https://www.yubico.com/me/product/security-key-series/security-key-nfc-by-yubico-black/) at EUR 29 (December 2026 example; taxes and shipping may apply). 

**Cross-vendor examples of FIDO2 test hardware:**

- [Token2 PIN+ Dual Release 3.3](https://www.token2.com/shop/product/pin-dual-release3-fido2-1-key-with-openpgp-and-otp-and-dual-usb-ports): FIDO2.1 with USB-A and USB-C.
- [Google Titan Security Key](https://store.google.com/de/product/titan_security_key?hl=de): current FIDO2 models with USB-A or USB-C and NFC.
- [Yubico Security Key NFC / Security Key C NFC](https://www.yubico.com/me/store/compare/?products=security-key-nfc-by-yubico-black%2Csecurity-key-c-nfc-by-yubico-black): FIDO2/CTAP2 and U2F; the YubiKey 5 series is a more versatile alternative with additional protocols.

The specific model matters: an older U2F-only key is not a full FIDO2/CTAP2 authenticator. Testing modern passkeys should include support for discoverable credentials and local user verification via PIN or biometrics. Testing multiple manufacturers and interfaces improves interoperability. These examples do not imply a requirement to buy a particular product.

European suppliers may also be an option outside the EU, depending on shipping, import duties and local customs rules. Projects and companies should provide physical test devices as work equipment; personal keys are a separate expense. Free virtual authenticators allow development and many tests before hardware is acquired.

## Why developers who ignore FIDO2 should reconsider their approach

### 1. Security is a prerequisite, not an optional feature

Credential theft, phishing and account takeover can affect personal communications, financial records and sensitive data. Developers and service operators should consider these risks before deployment. Data protection by design and default is relevant, but legal liability depends on the actual circumstances and responsibilities.

### 2. Technological stagnation

Authentication has evolved from password-only systems to MFA, U2F, FIDO2 and passkeys. Just as HTTPS, secure password hashing and protection against injection became normal engineering practices, mature authentication standards deserve ongoing attention.

### 3. Adaptability, initiative and continuous education

It is increasingly troubling when users without a professional software-development background purchase U2F and FIDO2 keys, experiment with authentication and follow new standards, while those responsible for software security need repeated reminders from customers.

Developers responsible for accounts and administrative access should independently follow authentication standards, security guidance, browser capabilities, libraries, testing tools and changes in threats. Lack of experience should be a reason to learn, not a permanent argument against implementation.

**Why should users have to remind developers of security standards that developers ought to consider proactively?**

### 4. Common objections

- **“Passwords still work.”** They remain susceptible to phishing, reuse and credential theft. Strong authentication should be available.
- **“FIDO2 is too complicated.”** Established libraries and documentation reduce implementation complexity, though integration requires careful engineering.
- **“Users will not understand.”** Clear instructions and accessible choice can make adoption practical.
- **“It is too expensive.”** Evaluate implementation costs alongside support, incident and recovery costs.
- **“I do not own a security key.”** Chrome DevTools provides virtual WebAuthn authenticators. WebDriver and Chromium DevTools Protocol offer automated testing options; Firefox has additional version- and tool-dependent options. Registration, authentication, user verification and failure cases can be explored before purchasing hardware. Real keys are valuable for final interoperability testing, but lack of hardware is not a compelling reason never to start.

### 5. Professional standards and best practices

OWASP authentication guidance and NIST digital identity guidelines are useful references. FIDO2 can meet high assurance requirements depending on authenticator and implementation; synchronized passkeys do not meet the non-exportable-key requirement of AAL3. ISO 27001, PCI DSS and other frameworks must be evaluated in their actual scope and context.

### 6. Responsibility of maintainers, management and decision-makers

TOTP was standardized in 2011 ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)); WebAuthn became a W3C Recommendation in 2019. Why are these methods still unavailable in some customer portals?

- Modern MFA should be part of the initial architecture.
- Offer TOTP as an open alternative and FIDO2/WebAuthn as the preferred phishing-resistant method.
- Security must not permanently lose priority to cosmetic changes or depend on votes in a feature request.
- Management and project leaders must allocate resources and provide concrete implementation timelines.
- Open-source projects and proprietary vendors alike must take security needs seriously. Limited volunteer resources can explain delays, not outright dismissal of the need.
- Regularly evaluate mature new standards and integrate them into modular authentication architectures.
- Make security features available without an extra charge.

### 7. Certifications are not substitutes for security features

Encrypted transport, internal access controls and security certificates do not replace modern customer authentication. Organizations advertising high security should be able to explain why mature MFA methods are absent and when they will be available. Their absence alone does not prove a legal or certification violation.

**Security by design. Not security by feature request.**

## The real message: continuous education, not age

The provocative title “webauthn-or-retire” is deliberately exaggerated. The issue is not biological age, but willingness to learn, adapt and take responsibility for user security.

Modern developers should understand threats, remain open to new standards, assess risks and implement appropriate solutions. Learn the technology, experiment with a proof of concept, integrate it, and share knowledge with the team.

Major platform ecosystems already demonstrate that passkeys and hardware-backed authentication can be deployed at scale. Their example illustrates the importance of investing in security, usability and management support.

## Practical implementation recommendations

### New projects

1. Use maintained libraries (Node.js: SimpleWebAuthn; Python: py_webauthn; Java: webauthn4j; Go: go-webauthn; .NET: Fido2NetLib).
2. Offer FIDO2 as an additional factor and passkeys as an optional passwordless sign-in method.
3. Offer appropriate alternatives, including TOTP, without weakening stronger authentication through unsafe fallback.
4. Provide robust account recovery and allow multiple authenticators.

### Existing projects

1. Add WebAuthn as an additional factor.
2. Encourage adoption with clear instructions.
3. Make phishing-resistant methods the preferred user experience.
4. Evaluate retirement of legacy methods with sufficient notice and accessible alternatives.

Monitor adoption, collect feedback, and improve the implementation.

### Testing and debugging

Test registration, authentication, multiple credentials, different devices and browsers, timeouts, cancellation, user verification and recovery. Include automated regression tests and real hardware compatibility checks.

- [Chrome DevTools WebAuthn](https://developer.chrome.com/docs/devtools/webauthn/): virtual authenticators.
- Firefox: appropriate extensions and automation tools, depending on version.
- [webauthn.io](https://webauthn.io/): demonstration.
- FIDO Alliance conformance tools.

## Conclusion

FIDO2 delivers phishing-resistant authentication, reduced dependence on shared secrets, improved usability and open interoperability. Compatibility, migration and recovery challenges require engineering, but practical tools and established approaches exist.

**Learn WebAuthn. Implement it. Or accept that you are falling behind.**

Do not wait for customers to repeatedly request established security standards. Evaluate new standards as part of ongoing maintenance, and prioritize authentication before avoidable account compromises force the issue.

A practical call to action: study the specifications today, build a proof of concept, propose a concrete implementation schedule, and ship a carefully tested implementation.

## Resources

- [Detailed FIDO2 library directory and package registries](./LIBRARIES.en.md)

- [W3C WebAuthn specification](https://www.w3.org/TR/webauthn/)
- [FIDO Alliance](https://fidoalliance.org/)
- [MDN Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)
- [RFC 6238 – TOTP](https://www.rfc-editor.org/rfc/rfc6238)
- [SimpleWebAuthn](https://simplewebauthn.dev/)
- [WebAuthn guide](https://webauthn.guide/)
- [OWASP MFA Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [FIDO Alliance on GitHub](https://github.com/fido-alliance)

---

**Last updated:** December 2026  
