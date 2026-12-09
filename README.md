# POSTPAPER
### The world after paper.
**A concept proposal by EIRENE — a hypothetical technology corporation.**

> Keep the human. Remove the paper.

![POSTPAPER concept architecture](assets/ecosystem.svg)

**Status:** Concept v0.1 · 9 December 2026 · Not implemented · No claimed partners, legal accreditation, registered standard, or existing EIRENE corporation.

## The proposition

What if an official document never needed to become paper? POSTPAPER proposes a coordinated transition from printed correspondence to trusted digital documents and personal electronic-paper terminals. It preserves face-to-face postal delivery where that interaction is useful, while reducing the need to transport physical letters.

EIRENE is the hypothetical corporation that could develop, supply or coordinate the technology, licensing and interoperability program. POSTPAPER is its proposed initiative, not an operating service or a research laboratory.

## One document, two complementary layers

| Layer | Role |
|---|---|
| **ODDF — Official Digital Document Format** | Proposed interoperable document and evidence profile, exposed through a mobile app and other clients. |
| **EIRENE ONE** | Proposed personal e-paper document terminal: mailbox, reader and portable archive. A smartphone can provide the same core service without dedicated hardware. |

These layers are complementary, not a hierarchy of citizens. The format is readable by everyone; only authorized issuers may claim a particular official status. A person should not need to buy an EIRENE device to receive a document.

## The postal service remains human

| Today | Proposed |
|---|---|
| Print, envelope, sort and carry letters | Transfer encrypted document packages |
| Post worker delivers physical letter | Post worker delivers electronically in person when appropriate |
| Recipient signs receipt | Recipient verifies identity and explicitly acknowledges receipt |
| File paper in folders | Retain a protected, exportable digital archive |
| Shred obsolete paper | Delete according to retention rules and sanitize devices at end of life |

Postal routes, personal contact and parcel delivery remain possible. Reduced letter weight is a plausible benefit; employment levels, route economics and accessibility must be evaluated rather than promised.

![Personal delivery concept](assets/delivery.svg)

## How it could work

1. An authorized issuer prepares a signed document and sends it through an interoperable delivery service.
2. The recipient uses a stable delivery identity (EDA), optionally addressed via a verified phone-number alias or an existing statutory address such as Poland's ADE.
3. Delivery can be remote via Wi-Fi, relayed by a phone, or in person via NFC-assisted pairing and an authenticated local data channel.
4. The recipient verifies the issuer, opens the document and, when required, explicitly acknowledges receipt. A receipt records the document identity and relevant evidence; reading, receipt and agreement are distinct actions.
5. The ODDF app and optional e-paper terminal retain an encrypted, exportable archive, readable offline subject to available battery and cached verification evidence.

MAC addresses are local network identifiers, not public postal addresses. Phone numbers are replaceable aliases, not authenticators or permanent identities.

## Principles

- Open interoperability and user-controlled export; no mandatory proprietary device.
- Offline reading and assisted in-person delivery; no dependence on constant connectivity.
- Scope-based issuer accreditation, transparent appeals and revocation; no universal social reputation score.
- Privacy by design, encrypted content, minimum metadata and no public directory of phone numbers.
- Accessibility, multilingual and assisted access; continued paper alternatives during transition.
- Existing legal frameworks and standards first; no claim that NFC itself confers legal effect.
- Repairable, long-lived hardware; evaluate life-cycle impacts before claiming environmental benefits.

## Explore the proposal

| Document | Purpose |
|---|---|
| [Concept and corporate model](docs/CONCEPT.md) | Vision, EIRENE's role, alternatives and business model |
| [Architecture and ODDF](docs/ARCHITECTURE.md) | Identity, trust, document lifecycle and communication |
| [Delivery scenarios](docs/DELIVERY.md) | Remote, local and human-assisted delivery, failure cases |
| [EIRENE ONE](docs/DEVICE.md) | Device concept and physical-document transition |
| [Technology readiness matrix](docs/READINESS.md) | Available, feasible, plausible, research and unproven |
| [Corporate pilot and adoption](docs/ADOPTION.md) | Partner roles, evaluation, legal and social gates |
| [Reference foundations](docs/REFERENCES.md) | Existing technical and institutional foundations |
| [Interactive concept demonstration](demo/index.html) | Open locally in a browser; synthetic data only |

## What is not being proposed

No mandatory replacement of every paper document, centralized citizen database, new national identity system, blockchain requirement, or removal of postal staff by design. Reusable ink and printer regeneration are historical alternatives, not core requirements of this revision. Legacy paper continues where necessary, including secure destruction when required.

**Invitation:** technology vendors, postal operators, trust service providers, institutions and accessibility experts are invited to evaluate the concept. No affiliation or participation is implied.

*POSTPAPER is a proposal, not a deployed product or legally recognized standard.*
