# webauthn-or-retire

Copyright (c) 2025–2026 Thomas Winkelmann.

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is provided in [LICENSE](./LICENSE).

SPDX-License-Identifier: `GFDL-1.3-no-invariants-or-later`

**If you still think passwords alone are enough — please retire. WebAuthn is here to stay.**

[Deutsch (primary version)](./README.md) | **English**

Modern authentication is not an optional feature. It is a fundamental responsibility of developers, maintainers, service providers, product managers and corporate decision-makers.

Users should not have to repeatedly remind those responsible about established authentication standards. Continuous education, initiative and the adoption of open, phishing-resistant standards are essential to professional software development, regardless of licensing model.

**Security by design. Not security by feature request.**

## Authentication models

The preferred approach combines username/email, password and FIDO2/WebAuthn as an additional factor (especially physical security keys). Passwordless passkeys are a welcome alternative; TOTP remains an open MFA option.

The criticism targets **password-only authentication**, not passwords themselves.

## Libraries and developer tools

- [English library directory](./LIBRARIES.en.md)
- [German library directory](./BIBLIOTHEKEN.md)

## Detailed analysis

- [English analysis](./FIDO2_ANALYSIS.en.md)
- [German analysis (primary version)](./FIDO2_ANALYSE.md)

The analysis covers:

- FIDO2/WebAuthn fundamentals, benefits and challenges
- Libraries, virtual authenticators and developer tools
- Continuous education and initiative
- Responsibility of developers, maintainers and management
- Prioritizing modern MFA independently of feature requests
- Critical evaluation of security claims and certifications
- Practical implementation recommendations and further resources
