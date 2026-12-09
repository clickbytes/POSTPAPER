# POSTPAPER
### The world after paper.
**A concept proposal by EIRENE — a hypothetical technology corporation.**

![One information layer, two interfaces](assets/v02/01-vision.svg)

> **Keep the human. Remove the paper.**

**Concept v0.2 · 9 December 2026 · Not implemented.** No claimed corporation registration, products, partners, accreditation, formal standard or measured pilot results.

[Explore the visual atlas](docs/VISUAL_ATLAS.md) · [30 realistic and speculative scenarios](docs/SCENARIOS.md) · [Interactive showcase (open locally)](showcase/index.html) · [Component readiness](docs/READINESS.md)

## 1 / The proposition

Official documents should not have to become paper by default. POSTPAPER proposes two complementary layers: trusted digital documents (**ODDF**) and an optional personal e-paper reader (**EIRENE ONE**). A phone or computer can provide the same core service. EIRENE is the hypothetical corporation that could supply and coordinate technology, not an operating postal authority or trust provider.

![Phone and electronic-paper wallet](assets/v02/05-wallet.svg)

| Capability | Proposed role |
|---|---|
| ODDF | Official Digital Document Format/profile and app: original content, provenance, signatures and portable evidence |
| EIRENE ONE | Optional personal e-paper mailbox and archive |
| EDA | Private stable delivery identity with opt-in phone alias or bridge to an existing statutory address |
| EDP / CONNECT | Delivery profile, NFC/QR discovery, authenticated local channels, remote Wi-Fi or phone relay |
| TRUST | Application-based, scope-limited issuer authorization; everyone may receive and verify |
| POST / BRIDGE | Operator workflows and interoperability with existing approved services |

These are capabilities, not mandatory services. A new file extension or new postal identity network is not assumed to be necessary.

## 2 / Preserve the postal worker

![Traditional and proposed postal routes](assets/v02/02-postal-before-after.svg)

Postal workers could continue face-to-face delivery, assistance and parcel service. Where eligible, the physical letter is replaced by an encrypted document package. A lower paper load is plausible; total route weight, route frequency and staffing effects are not guaranteed.

![Personal handover storyboard](assets/v02/03-doorstep.svg)

NFC (or QR) initiates a session, not a legal receipt. Authentication, complete document transfer and explicit acknowledgment are distinct. An offline receipt is provisional until the required provider validates it. Existing mobile NFC APIs are not universal peer-to-peer file-transfer APIs; use a supported local transport and QR fallback.

## 3 / Your home is a document mailbox

![Home Wi-Fi and phone relay](assets/v02/04-home.svg)

The proposed device can connect to home Wi-Fi, receive from a paired phone or accept an authorized local handover. Documents can remain accessible offline after sync, subject to power, storage and verification freshness. Bistable screens retain an image without display power, but a general-purpose archive still needs energy.

![Address resolution](assets/v02/08-address.svg)

Phone numbers are optional, replaceable aliases. MAC addresses are local network identifiers; neither is proof of identity. Scoped issuer admission protects official status without ranking citizens by reputation. The [trust and authorization diagram](assets/v02/07-trust.svg) explains the distinction.

## 4 / A realistic entry point: Poland

![Existing Polish PUH and proposed last-mile comparison](assets/v02/11-polish-bridge.svg)

Poland already has registered electronic delivery and a public hybrid service (PUH) that prints electronic input for physical delivery. POSTPAPER proposes studying a different last mile with the designated operator and appropriate authorities. It is **not** a current feature of PUH, and a private NFC acknowledgment must not be presented as legally equivalent to registered delivery. See [R11–R13](docs/REFERENCES.md).

## 5 / What could actually exist today?

![Reality map](assets/v02/12-reality.svg)

| Class | Count | Example |
|---|---:|---|
| Available today | 6 | Existing registered digital mail, signed files, e-readers |
| Buildable integration | 9 | ODDF wallet, phone relay, opt-in aliases, provisional local receipts |
| Plausible / pilot | 7 | Postal agent handover, assisted access, eligible enterprise transition |
| Research / evidence | 4 | A4 hardware economics, power-loss confidentiality, lifecycle and worker outcomes |
| Not supported as stated | 4 | MAC postal identity, tap-only legal receipt, universal batteryless archive, erase all copies |

The [scenario atlas](docs/SCENARIOS.md) distinguishes technical readiness, legal/institutional conditions, economic evidence, next validation and safe fallback for each case. The [component matrix](docs/READINESS.md) remains a separate assessment; neither matrix is implementation progress.

## 6 / No compulsory device, no premature removal of paper

![Corporate lifecycle](assets/v02/06-office.svg)

Paperless workflows avoid new physical sheets. Retention and deletion remain policy-driven, including legal holds, backups, display clearing and device sanitization. Existing printers and shredders remain necessary wherever paper or destruction requirements remain.

![Failure and fallback](assets/v02/09-exceptions.svg)

Preserve accessible interfaces, offline reading, personal assistance, existing legally valid channels, independent verification, portable archives and repairable devices. No mandatory subscription, universal citizen ranking, new national identity system or claim that all already exported documents can be erased.

![Adoption stages](assets/v02/10-transition.svg)

## 7 / Explore the concept

| Resource | Purpose |
|---|---|
| [Visual atlas](docs/VISUAL_ATLAS.md) | Twelve original, standalone SVG illustrations |
| [Interactive showcase](showcase/index.html) | Visual gallery, filterable scenario explorer and editable letter-mass example (clone/download and open locally) |
| [Scenario atlas](docs/SCENARIOS.md) | 30 cases with separate technology, legal and economic axes |
| [Concept and corporate model](docs/CONCEPT.md) | Hypothetical EIRENE, business role and non-goals |
| [Architecture and ODDF](docs/ARCHITECTURE.md) | Trust, addressing, document lifecycle and communication |
| [Delivery scenarios](docs/DELIVERY.md) | In-person, offline, remote and assisted delivery |
| [EIRENE ONE](docs/DEVICE.md) | Optional terminal concept |
| [Technology readiness](docs/READINESS.md) | Component-level qualitative readiness |
| [Corporate pilot and adoption](docs/ADOPTION.md) | Potential stakeholder roles and decision gates |
| [References](docs/REFERENCES.md) | Technical and institutional foundations |
| [Receipt simulation](demo/index.html) | Local browser mock; no real communications or signatures |

The static HTML files do not require a server or third-party scripts. GitHub displays their source; a deployed GitHub Pages site is not assumed. No license selection, formal registration, outreach or partner commitments are implied.

**Invitation:** postal operators, document and device vendors, trust providers, accessibility experts and public institutions are invited to evaluate the proposal. No affiliation or participation is claimed.
