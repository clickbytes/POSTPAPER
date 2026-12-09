# Architecture and proposed ODDF profile

> Design sketch, not a normative specification or implemented security protocol.

![Architecture](../assets/ecosystem.svg)

## Logical boundaries
| Capability | Input and output | Design choice |
|---|---|---|
| Issuer | Content, document type, authority → signed package | Existing qualified services where required |
| Trust | Identity and scoped credentials → policy verdict | Application, evidence of competence, approval, expiry, revocation and appeal |
| Address resolution | Authorized alias query → recipient routing and key information | Private resolution, verified enrollment and anti-enumeration |
| Delivery | Package and routing → delivery evidence | Federated providers; existing regulated services first |
| Client | Encrypted package → verified, readable document | Phone, PC or optional e-paper; local export |
| Archive | Documents and evidence → durable portable records | Retention, migration, backups and evidence renewal |

## Proposed ODDF
ODDF could be an application-facing interoperability profile rather than a new binary format. Compare direct use of signed PDF/A, PAdES and ASiC containers before deciding whether a new file extension is valuable. File/media-type registration and standards recognition are separate future processes. A registered name would not make content legally official.

Illustrative package layout:
```text
document.oddf/
  manifest.json       # version, identifiers, type, issuer, hashes
  content.pdf        # original visual representation
  content.xml        # optional semantic/accessibility representation
  signatures/        # existing standardized signature containers
  evidence/          # timestamps, validation material, delivery receipts
  attachments/       # signed manifest references
```
Specify deterministic signing boundaries and content hashes; validate all attachments, reject path traversal/zip bombs, disable executable content, preserve the original bytes. If semantic and visual representations conflict, display the conflict; do not silently substitute content. An independent verifier should not require an EIRENE account.

## Identity and trust
Recipients have equal access regardless of issuer status. An official issuer applies for a specific scope (for example, employment attestations on behalf of an employer), supplies evidence of identity and authority, receives a limited credential, and is subject to expiry, audit and revocation. A qualified trust service provider is a distinct legally regulated role. EIRENE's own approval could never substitute for statutory competence or qualified status.

EDA is a proposed opaque stable identifier, not a hardware address. Use a phone number as an opt-in alias, never a secret or sole credential. A recycled or ported number must not automatically transfer an account. Resolve via authenticated, rate-limited requests; confirm recipient binding before sending and avoid publicly exposing the mapping. MAC addresses may be randomized and are confined to local networking. Support key rotation, lost device revocation, documented account recovery, delegated access and multiple enrolled devices.

Illustrative identity: EDA:EXAMPLE:7C94-AE03 (not an assigned or registered address).

## Delivery protocol (EDP)
Transport-independent envelope with protocol version, message ID, intended recipient, encrypted payload, integrity information and expiry/retention policy. The proposed local session uses NFC for discovery or handover, then authenticated BLE/Wi-Fi for bulk data as supported. Verify both endpoints against trusted keys; bind session to a fresh challenge and the intended document. Use established, independently reviewed cryptographic protocols, not custom cryptography.

Receipts bind the document digest, delivery ID, authenticated parties, event type and time evidence. An acknowledgment is not agreement with document contents. Offline events are provisional until policy checks and authoritative timestamps are reconciled. Use idempotent retry to avoid duplicate receipts. Legal effects must come from an appropriate service/procedure under applicable law.

## Document lifecycle
Issued → dispatched → locally transferred or remotely available → authenticated acceptance / refusal / failed attempt → validated receipt where applicable → archived → retained or disposed according to policy.
Opening and reading are separate from receipt. Neither unattended NFC detection nor an automatic download means personal acceptance. A superseded or revoked document must remain distinguishable from deletion; preserve required historical evidence.

## Security and privacy
Threats: stolen device, impersonating issuer, recycled phone alias, unauthorized directory enumeration, rogue postal terminal, NFC relay, replay, altered attachments, stale revocation information, offline clock tampering, data loss, metadata surveillance and residual display image.
Controls to evaluate: hardware-backed credentials, recipient-bound encryption, explicit session confirmation, freshness checks, signed evidence, limited offline authorization lifetime, clock uncertainty, independent validation, recovery, minimized logs and user-accessible audit.
The system cannot promise that an already photographed or exported document is remotely erasable. Revocation affects trust and future access, not all copies. A locked bistable screen must not leave confidential content visible.

## Interoperability-first choice
Bridge to eIDAS trust providers, European digital identity wallets, national registered-delivery services and enterprise DMS where authorized. Preserve non-EIRENE clients and open export. A new national identity system is unnecessary. See [references](REFERENCES.md) and [readiness](READINESS.md).

## v0.2 visual details and platform reality
![Addressing](../assets/v02/08-address.svg)

![Scoped issuer admission](../assets/v02/07-trust.svg)

The NFC Forum handover specification supports negotiation of a secondary carrier, but application access and device modes vary. Android Beam was deprecated in Android 10; Apple's Core NFC documentation describes tag reading/writing and supported tag protocols, not a universal arbitrary-phone file-transfer API. Test a dedicated reader/tag endpoint or QR discovery with authenticated BLE/Wi-Fi. Do not promise tap-only compatibility on every handset. See R14–R15 and [S06, S14–S15](SCENARIOS.md).
