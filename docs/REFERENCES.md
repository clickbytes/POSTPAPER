# Reference foundations

Public technical and institutional sources reviewed 9 December 2026. They establish building blocks, not endorsement or proof of the integrated EIRENE concept.

- **R1 — EU eIDAS Regulation:** https://eur-lex.europa.eu/eli/reg/2014/910 — Articles 43–44 address registered electronic delivery and qualified-service conditions; Article 46 addresses electronic documents. Local procedure and the appropriate provider still matter.
- **R2 — EU trusted lists:** https://digital-strategy.ec.europa.eu/en/policies/eu-trusted-lists — existing qualified trust service registry model. An EIRENE issuer credential is not an EU qualified trust service.
- **R3 — EUDI Wallet Toolbox:** https://digital-strategy.ec.europa.eu/en/policies/eudi-wallet-toolbox — interoperability architecture and reference work; use actual available national interfaces, not assume universal integration.
- **R4 — E Ink technology:** https://www.eink.com/tech/detail/Benefits — bistable reflective displays retain images without display power. Does not establish system-wide battery life, security or affordability.
- **R5 — NFC Forum Connection Handover:** https://nfc-forum.org/build/specifications/connection-handover-technical-specification/ — carrier negotiation with other wireless technologies. OS/device support and application-level authentication require validation.
- **R6 — Polish e-Doręczenia:** https://www.gov.pl/web/e-doreczenia/uzyskaj-adres-i-skrzynke-do-e-doreczen — existing public and qualified electronic delivery address and evidence services.
- **R7 — Polish public hybrid service:** https://www.gov.pl/web/e-doreczenia/jak-przygotowac-przesylke-hybrydowa — electronic dispatch converted to paper for postal delivery. POSTPAPER proposes studying a different final handover.
- **R8 — NIST digital identity guidelines:** https://pages.nist.gov/800-63-4/sp800-63b.html — telephone-based authentication limitations, SIM and porting risk; phone alias is not identity.
- **R9 — Apple privacy and MAC randomization:** https://developer.apple.com/videos/play/wwdc2020/10676/ — example of private Wi-Fi addresses; do not use MAC as a durable identity.
- **R10 — NIST SP 800-88 Rev. 2:** https://csrc.nist.gov/pubs/sp/800/88/r2/final — media sanitization program and risk-based controls, not evidence that a specific e-paper screen or storage design is sanitized.

Further profile work should evaluate the applicable ETSI signature/container standards, PDF/A specifications, accessibility requirements, data protection, postal law and independent conformity requirements before choosing normative versions. No certification is claimed.

## v0.2 scenario-specific source check (9 December 2026)

- **R11 — Polish e-Doręczenia FAQ:** https://www.gov.pl/web/e-doreczenia/pytania-i-odpowiedzi — describes PURDE and PUH evidence, recognized events, and communication after 1 January 2026. A local receipt is not a substitute for provider-generated evidence.
- **R12 — Polish registered electronic delivery guidance, 13 February 2026:** https://www.gov.pl/web/e-doreczenia/e-doreczenia--gdy-liczy-sie-potwierdzenie-nadania-lub-odbioru — official overview of applicable public-sector use and exceptions. Not all letters require registered delivery.
- **R13 — Polish hybrid service:** https://www.gov.pl/web/e-doreczenia/jak-przygotowac-przesylke-hybrydowa and https://www.gov.pl/web/e-doreczenia/moc-dowodowa-dokumentu-w-publicznej-usludze-hybrydowej — current workflow converts digital content to a printed letter and generates evidence. No evidence that POSTPAPER's proposed electronic doorstep handover is accepted as PUH today.
- **R14 — Apple Core NFC:** https://developer.apple.com/documentation/corenfc/ — supported tag-reading/writing capabilities; device/API compatibility is not guaranteed for arbitrary peer-to-peer transfer.
- **R15 — Android 10 behavior changes:** https://developer.android.com/about/versions/10/behavior-changes-all — Android Beam deprecation, with other NFC capabilities continuing. A cross-platform prototype needs a supported discovery/transfer path, such as QR plus authenticated local transport.
- **R16 — Polish public delivery-address application:** https://www.gov.pl/web/gov/uzyskaj-adres-do-e-doreczen-u-publicznego-dostawcy-uslugi-e-doreczen — active mailbox, identity/application process, administrator and representative options; updated 2 July 2026. Does not authorize an arbitrary EIRENE delegate or private address.

The scenario classifications are EIRENE concept judgments, not statements or certifications by these sources. The cited primary sources establish capabilities and constraints; costs, environmental results and workforce impacts remain unmeasured.
