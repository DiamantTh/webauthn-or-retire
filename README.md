# webauthn-or-retire

Copyright (c) 2025–2026 Thomas Winkelmann.

Dieses Dokument darf unter den Bedingungen der GNU Free Documentation License, Version 1.3 oder einer späteren von der Free Software Foundation veröffentlichten Version, vervielfältigt, verbreitet und/oder bearbeitet werden; ohne unveränderliche Abschnitte, ohne vordere und ohne hintere Umschlagtexte. Der vollständige Lizenztext befindet sich in [LICENSE](./LICENSE).

SPDX-License-Identifier: `GFDL-1.3-no-invariants-or-later`

**Wer immer noch glaubt, Passwörter allein seien ausreichend, sollte seine berufliche Einstellung überdenken. WebAuthn ist gekommen, um zu bleiben.**

**Deutsch (Hauptfassung)** | [English](./README.en.md)

Moderne Authentifizierung ist keine optionale Zusatzfunktion, sondern eine grundlegende Verantwortung von Entwicklern, Maintainern, Dienstleistern, Produktverantwortlichen und Geschäftsführungen.

Anwender sollten Verantwortliche nicht ständig an etablierte Authentifizierungsstandards erinnern müssen. Kontinuierliche Weiterbildung, Eigeninitiative und die Integration offener, phishing-resistenter Standards gehören zur professionellen Softwareentwicklung – unabhängig vom Lizenzmodell.

**Security by design. Not security by feature request.**

## Authentifizierungsmodelle

Bevorzugt wird die Kombination aus Benutzername/E-Mail, Passwort und FIDO2/WebAuthn als zusätzlichem Faktor (insbesondere physische Sicherheitsschlüssel). Passwortlose Passkeys sind eine ausdrücklich erwünschte Alternative; TOTP bleibt eine offene MFA-Alternative.

Nicht Passwörter an sich, sondern **Passwörter als einziges Sicherheitsmerkmal** sind Gegenstand dieser Kritik.

## Bibliotheken und Entwicklungswerkzeuge

- [Bibliotheksübersicht (Deutsch)](./BIBLIOTHEKEN.md)
- [Library directory (English)](./LIBRARIES.en.md)

## Ausführliche Analyse

- [FIDO2_ANALYSE.md – Deutsch (Hauptfassung)](./FIDO2_ANALYSE.md)
- [FIDO2_ANALYSIS.en.md – English](./FIDO2_ANALYSIS.en.md)

Die Analyse behandelt:

- Grundlagen, Vorteile und Herausforderungen von FIDO2/WebAuthn
- Bibliotheken, virtuelle Authentifikatoren und Entwicklungswerkzeuge
- Kontinuierliche Weiterbildung und Eigeninitiative
- Verantwortung von Entwicklern, Maintainern und Geschäftsführungen
- Priorisierung moderner MFA unabhängig von Nutzeranfragen
- Kritische Betrachtung von Sicherheitsversprechen und Zertifizierungen
- Praktische Implementierungsempfehlungen und weiterführende Ressourcen
