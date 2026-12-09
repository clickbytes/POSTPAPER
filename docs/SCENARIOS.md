# POSTPAPER scenario atlas — reality check
**Concept v0.2 | 9 December 2026 | EIRENE, hypothetical technology corporation**

![Reality map](../assets/v02/12-reality.svg)

This catalogue compares concrete workflows rather than declaring a product ready. A scenario marked NOW refers to existing third-party capability, not a deployed EIRENE product. BUILD means a credible integration project, not a tested implementation. PILOT means a plausible proposed workflow that needs operator/user validation or regulatory approval. RESEARCH means material evidence is missing. REJECT means the claim as phrased is not supported or contradicts the intended design. **No EIRENE product, accreditation, partnerships or pilot results are claimed.**

Technical readiness uses the original [component matrix](READINESS.md). Legal and institutional gates are separate from implementation; business readiness is not implied by either. No legal opinion or cost estimate is supplied.

| Class | Count | Interpretation |
|---|---:|---|
| AVAILABLE TODAY | 6 | Existing capability or procedure |
| BUILDABLE INTEGRATION | 9 | Integrate available components |
| PLAUSIBLE / PILOT | 7 | Test with an authorized operator |
| RESEARCH / EVIDENCE | 4 | Resolve material unknowns |
| NOT SUPPORTED AS STATED | 4 | Do not present as a current promise |

## Quick matrix

| ID | Scenario | Next action | Technical status | Legal / institutional condition | Economic / operational evidence |
|---|---|---|---|---|---|
| [S01](#s01--existing-registered-digital-mail) | Existing registered digital mail | NOW | AVAILABLE | Existing approved route | Existing service; incremental client economics unknown |
| [S02](#s02--public-hybrid-letter) | Public hybrid letter | NOW | AVAILABLE | Existing Polish PUH procedure | Current operating baseline |
| [S03](#s03--signed-document-on-a-phone) | Signed document on a phone | NOW | AVAILABLE | Depends on document and signature type | Existing software baseline |
| [S04](#s04--read-documents-on-an-existing-e-reader) | Read documents on an existing e-reader | NOW | AVAILABLE | Reading copy, not automatically a legal original | Existing hardware baseline |
| [S05](#s05--corporate-digital-archive) | Corporate digital archive | NOW | AVAILABLE | Subject to retention and sector requirements | Existing DMS baseline |
| [S06](#s06--nfc-tag--qr-starts-a-session) | NFC tag / QR starts a session | NOW | AVAILABLE | No identity or legal receipt implied | Commodity capability; integration cost unknown |
| [S07](#s07--oddf-app-as-a-cross-device-wallet) | ODDF app as a cross-device wallet | BUILD | FEASIBLE | Preserve existing provider's authoritative evidence | Integration and support cost unknown |
| [S08](#s08--home-wi-fi-inbox) | Home Wi-Fi inbox | BUILD | FEASIBLE | Delivery status follows approved provider, not device sync | Incremental cost and usability unknown |
| [S09](#s09--phone-relays-mail-to-e-paper) | Phone relays mail to e-paper | BUILD | FEASIBLE | Local copy does not create legal receipt | Incremental integration cost unknown |
| [S10](#s10--verified-phone-number-as-eda-alias) | Verified phone number as EDA alias | BUILD | FEASIBLE | Only routing alias; not statutory address or authenticator | Directory and recovery costs unknown |
| [S11](#s11--issuer-application-and-scoped-credentials) | Issuer application and scoped credentials | BUILD | FEASIBLE | Private approval does not grant statutory powers | Audit and governance costs unknown |
| [S12](#s12--family-or-delegated-document-access) | Family or delegated document access | BUILD | FEASIBLE | Requires valid authority and consent | Accessibility and support costs unknown |
| [S13](#s13--lost-reader-and-replacement) | Lost reader and replacement | BUILD | FEASIBLE | Existing identity and retention obligations apply | Recovery and hardware costs unknown |
| [S14](#s14--non-binding-local-document-handover) | Non-binding local document handover | BUILD | FEASIBLE | No claim of regulated receipt | Pilot timing and error rate unknown |
| [S15](#s15--offline-provisional-acknowledgment) | Offline provisional acknowledgment | BUILD | FEASIBLE | Not final legal proof until required service validates | Reconciliation cost and reliability unknown |
| [S16](#s16--postal-worker-delivers-electronic-letter-at-the-door) | Postal worker delivers electronic letter at the door | PILOT | PLAUSIBLE | Operator/legal approval required for formal delivery | Route, labor, accessibility and cost effects unmeasured |
| [S17](#s17--paper-free-last-mile-for-polish-puh-like-service) | Paper-free last mile for Polish PUH-like service | PILOT | PLAUSIBLE | Not established as current PUH; procedure change or authority approval | Printing savings vs support and device costs unknown |
| [S18](#s18--assisted-home-visit-without-a-smartphone) | Assisted home visit without a smartphone | PILOT | PLAUSIBLE | Consent, identity, accessibility and postal procedure required | Loan and assistance cost unknown |
| [S19](#s19--bank-or-insurer-customer-notices) | Bank or insurer customer notices | PILOT | PLAUSIBLE | Depends on sector, consent and required delivery channel | Customer adoption, service cost and risk unknown |
| [S20](#s20--enterprise-replaces-some-printers-and-shredders) | Enterprise replaces some printers and shredders | PILOT | PLAUSIBLE | Only eligible digitally originated workflows; holds and physical exceptions apply | Lifecycle and operational savings unmeasured |
| [S21](#s21--postal-counter-pickup-with-any-enrolled-client) | Postal counter pickup with any enrolled client | PILOT | PLAUSIBLE | Operator authority and identity procedure needed | Staff time, queue and support costs unknown |
| [S22](#s22--cross-provider--cross-border-delivery) | Cross-provider / cross-border delivery | PILOT | PLAUSIBLE | Jurisdiction and recognized trust services must align | Interoperability and localization cost unknown |
| [S23](#s23--low-cost-long-lived-a4-reader-for-mass-distribution) | Low-cost long-lived A4 reader for mass distribution | RESEARCH | RESEARCH | Normal product safety, privacy and procurement rules | Unit cost, lifetime, repair and scale unproven |
| [S24](#s24--confidential-e-paper-after-abrupt-power-loss) | Confidential e-paper after abrupt power loss | RESEARCH | RESEARCH | No claim of validated sanitization | Security and design tradeoffs unknown |
| [S25](#s25--lower-whole-system-environmental-footprint) | Lower whole-system environmental footprint | RESEARCH | RESEARCH | Environmental claims require substantiation | Life-cycle result unknown |
| [S26](#s26--same-postal-jobs-and-routes-after-paper-reduction) | Same postal jobs and routes after paper reduction | RESEARCH | RESEARCH | Labor consultation and employment law apply | Demand and workload effects unknown |
| [S27](#s27--mac-address-as-global-postal-identity) | MAC address as global postal identity | REJECT | UNPROVEN / rejected | Not a legal identity or public delivery address | Poor fit; no business case |
| [S28](#s28--tap-alone-proves-legal-delivery) | Tap alone proves legal delivery | REJECT | UNPROVEN / rejected | Proximity alone does not satisfy applicable evidence requirements | False-acceptance and dispute risks |
| [S29](#s29--universal-batteryless-full-document-archive) | Universal batteryless full-document archive | REJECT | UNPROVEN as stated | Security and accessibility constraints | Hardware performance and cost unproven |
| [S30](#s30--erase-every-copy-or-remove-all-paper-immediately) | Erase every copy, or remove all paper immediately | REJECT | UNPROVEN as stated | Physical originals, holds, privacy, backups and accessibility exceptions | System-wide benefit not established |

## Detailed scenarios
### S01 — Existing registered digital mail

**AVAILABLE TODAY · AVAILABLE · PUBLIC**

- **Flow:** Public authority → recognized e-delivery provider → citizen with active ADE.
- **What exists / what is proposed:** Use current provider and preserve its evidence. No EIRENE required.
- **Legal / institutional condition:** Existing approved route
- **Economics / operations:** Existing service; incremental client economics unknown
- **Next proof or action:** Verify available client integrations; do not generate competing receipts.
- **Fallback:** PUH or another legally permitted channel.
- **Foundations:** [R1, R6, R11, R12] — see [reference list](REFERENCES.md).

### S02 — Public hybrid letter

**AVAILABLE TODAY · AVAILABLE · POST**

- **Flow:** Public authority → PUH → print → post worker → recipient.
- **What exists / what is proposed:** Existing service prints digital input and obtains appropriate evidence.
- **Legal / institutional condition:** Existing Polish PUH procedure
- **Economics / operations:** Current operating baseline
- **Next proof or action:** Measure the current print-and-carry process as the comparison baseline.
- **Fallback:** Keep current route when alternate handover is not authorized.
- **Foundations:** [R11, R13] — see [reference list](REFERENCES.md).

### S03 — Signed document on a phone

**AVAILABLE TODAY · AVAILABLE · CITIZEN**

- **Flow:** Employer → signed PDF → recipient phone.
- **What exists / what is proposed:** Recipient reads and verifies the original signed file using a suitable verifier.
- **Legal / institutional condition:** Depends on document and signature type
- **Economics / operations:** Existing software baseline
- **Next proof or action:** Check integrity, signer authority and signature validation policy.
- **Fallback:** Export original; use authorized signing/verification service.
- **Foundations:** [R1, R2] — see [reference list](REFERENCES.md).

### S04 — Read documents on an existing e-reader

**AVAILABLE TODAY · AVAILABLE · CITIZEN**

- **Flow:** Recipient loads an appropriate PDF onto an e-reader.
- **What exists / what is proposed:** Read and navigate cached pages without an active internet connection, with device power available.
- **Legal / institutional condition:** Reading copy, not automatically a legal original
- **Economics / operations:** Existing hardware baseline
- **Next proof or action:** Evaluate file rendering, font size and accessibility on actual devices.
- **Fallback:** Phone, computer or accessible print.
- **Foundations:** [R4] — see [reference list](REFERENCES.md).

### S05 — Corporate digital archive

**AVAILABLE TODAY · AVAILABLE · CORPORATE**

- **Flow:** Organization stores digital records with permissions and retention.
- **What exists / what is proposed:** Remove unnecessary printing from an already digital workflow.
- **Legal / institutional condition:** Subject to retention and sector requirements
- **Economics / operations:** Existing DMS baseline
- **Next proof or action:** Check legal holds, original format, backup and sanitization policies.
- **Fallback:** Retain required physical originals.
- **Foundations:** [R10] — see [reference list](REFERENCES.md).

### S06 — NFC tag / QR starts a session

**AVAILABLE TODAY · AVAILABLE · CONNECT**

- **Flow:** Reader scans compatible tag or QR.
- **What exists / what is proposed:** Exchange a discovery token; do not trust it as authentication.
- **Legal / institutional condition:** No identity or legal receipt implied
- **Economics / operations:** Commodity capability; integration cost unknown
- **Next proof or action:** Check supported device/API combinations.
- **Fallback:** QR, typed code or approved local procedure.
- **Foundations:** [R5, R14, R15] — see [reference list](REFERENCES.md).

### S07 — ODDF app as a cross-device wallet

**BUILDABLE INTEGRATION · FEASIBLE · CITIZEN**

- **Flow:** Import original signed files, metadata and evidence on phone/PC.
- **What exists / what is proposed:** Provide inbox, offline verification with freshness limits, search and export.
- **Legal / institutional condition:** Preserve existing provider's authoritative evidence
- **Economics / operations:** Integration and support cost unknown
- **Next proof or action:** Build client with existing formats; test signature and accessibility handling.
- **Fallback:** Existing wallet or provider client.
- **Foundations:** [R1, R2, R3] — see [reference list](REFERENCES.md).

### S08 — Home Wi-Fi inbox

**BUILDABLE INTEGRATION · FEASIBLE · HOME**

- **Flow:** Provider → home Wi-Fi → optional e-paper terminal.
- **What exists / what is proposed:** Fetch and cache approved documents; protect local archive.
- **Legal / institutional condition:** Delivery status follows approved provider, not device sync
- **Economics / operations:** Incremental cost and usability unknown
- **Next proof or action:** Prototype enrollment, authenticated sync and recovery; verify provider API access.
- **Fallback:** Phone or web client.
- **Foundations:** [R4, R11] — see [reference list](REFERENCES.md).

### S09 — Phone relays mail to e-paper

**BUILDABLE INTEGRATION · FEASIBLE · HOME**

- **Flow:** Phone fetches document; local BLE/Wi-Fi transfers it to reader.
- **What exists / what is proposed:** Recipient reads cached copy with integrity checks.
- **Legal / institutional condition:** Local copy does not create legal receipt
- **Economics / operations:** Incremental integration cost unknown
- **Next proof or action:** Test local channels, platform support, interrupted transfers and device pairing.
- **Fallback:** USB or existing supported client.
- **Foundations:** [R4, R5, R14, R15] — see [reference list](REFERENCES.md).

### S10 — Verified phone number as EDA alias

**BUILDABLE INTEGRATION · FEASIBLE · IDENTITY**

- **Flow:** Authorized sender resolves an opt-in phone alias to an enrolled account.
- **What exists / what is proposed:** Explicit recipient binding; no public lookup or automatic ownership transfer.
- **Legal / institutional condition:** Only routing alias; not statutory address or authenticator
- **Economics / operations:** Directory and recovery costs unknown
- **Next proof or action:** Test number recycling, SIM swap, porting, alias removal and anti-enumeration.
- **Fallback:** Opaque EDA or existing ADE.
- **Foundations:** [R6, R8, R9] — see [reference list](REFERENCES.md).

### S11 — Issuer application and scoped credentials

**BUILDABLE INTEGRATION · FEASIBLE · TRUST**

- **Flow:** Issuer applies, supplies evidence, receives limited credential.
- **What exists / what is proposed:** Registry records scope, expiry, suspension and appeal.
- **Legal / institutional condition:** Private approval does not grant statutory powers
- **Economics / operations:** Audit and governance costs unknown
- **Next proof or action:** Review policy with regulated providers; independent verification.
- **Fallback:** Existing certificate and legal authority.
- **Foundations:** [R1, R2] — see [reference list](REFERENCES.md).

### S12 — Family or delegated document access

**BUILDABLE INTEGRATION · FEASIBLE · HOME**

- **Flow:** Separate user profiles and explicitly granted delegated access.
- **What exists / what is proposed:** No shared PIN or unrestricted family mailbox by default.
- **Legal / institutional condition:** Requires valid authority and consent
- **Economics / operations:** Accessibility and support costs unknown
- **Next proof or action:** Test delegation scope, revocation, minors and recovery.
- **Fallback:** Existing authorized representative or assisted service.
- **Foundations:** [R6, R16] — see [reference list](REFERENCES.md).

### S13 — Lost reader and replacement

**BUILDABLE INTEGRATION · FEASIBLE · CITIZEN**

- **Flow:** Revoke lost device keys; restore archive onto newly enrolled device.
- **What exists / what is proposed:** EDA remains; lost cached copies may remain exposed if protection fails.
- **Legal / institutional condition:** Existing identity and retention obligations apply
- **Economics / operations:** Recovery and hardware costs unknown
- **Next proof or action:** Test key recovery, export, backups and offline lock behavior.
- **Fallback:** Provider portal and verified assisted recovery.
- **Foundations:** [R8, R10] — see [reference list](REFERENCES.md).

### S14 — Non-binding local document handover

**BUILDABLE INTEGRATION · FEASIBLE · POST**

- **Flow:** Agent terminal → NFC/QR discovery → authenticated local link → wallet.
- **What exists / what is proposed:** Synthetic appointment notice with explicit simulated receipt.
- **Legal / institutional condition:** No claim of regulated receipt
- **Economics / operations:** Pilot timing and error rate unknown
- **Next proof or action:** Build QR-first or reader/tag path; test both mobile platforms.
- **Fallback:** Remote link or approved physical procedure.
- **Foundations:** [R5, R14, R15] — see [reference list](REFERENCES.md).

### S15 — Offline provisional acknowledgment

**BUILDABLE INTEGRATION · FEASIBLE · POST**

- **Flow:** Offline local transfer; record signed event and queue sync.
- **What exists / what is proposed:** Distinguish local acceptance, time uncertainty and provider validation.
- **Legal / institutional condition:** Not final legal proof until required service validates
- **Economics / operations:** Reconciliation cost and reliability unknown
- **Next proof or action:** Test replay, expired credentials, partial transfer and duplicate reconciliation.
- **Fallback:** Approved retry or paper delivery.
- **Foundations:** [R1, R5, R11] — see [reference list](REFERENCES.md).

### S16 — Postal worker delivers electronic letter at the door

**PLAUSIBLE / PILOT · PLAUSIBLE · POST**

- **Flow:** Postal agent visits home with encrypted queue and terminal.
- **What exists / what is proposed:** Identify recipient; transfer; explicit confirmation; validated evidence if applicable.
- **Legal / institutional condition:** Operator/legal approval required for formal delivery
- **Economics / operations:** Route, labor, accessibility and cost effects unmeasured
- **Next proof or action:** Pilot with consenting participants, synthetic/non-binding content first.
- **Fallback:** Existing PUH or registered letter.
- **Foundations:** [R1, R11, R13] — see [reference list](REFERENCES.md).

### S17 — Paper-free last mile for Polish PUH-like service

**PLAUSIBLE / PILOT · PLAUSIBLE · PUBLIC**

- **Flow:** Existing operator receives digital original; proposes no printing at final handover.
- **What exists / what is proposed:** Keep designated operator and evidence semantics; change delivery medium only if authorized.
- **Legal / institutional condition:** Not established as current PUH; procedure change or authority approval
- **Economics / operations:** Printing savings vs support and device costs unknown
- **Next proof or action:** Joint legal, operator, accessibility and security review.
- **Fallback:** Current printed PUH.
- **Foundations:** [R11, R13] — see [reference list](REFERENCES.md).

### S18 — Assisted home visit without a smartphone

**PLAUSIBLE / PILOT · PLAUSIBLE · INCLUSION**

- **Flow:** Postal worker assists older or digitally excluded recipient.
- **What exists / what is proposed:** Loaned terminal, authorized representative, accessible kiosk or assisted onboarding.
- **Legal / institutional condition:** Consent, identity, accessibility and postal procedure required
- **Economics / operations:** Loan and assistance cost unknown
- **Next proof or action:** Co-design with disability and senior groups; assess independent use.
- **Fallback:** Paper or human-assisted existing service.
- **Foundations:** [R11, R16] — see [reference list](REFERENCES.md).

### S19 — Bank or insurer customer notices

**PLAUSIBLE / PILOT · PLAUSIBLE · CORPORATE**

- **Flow:** Bank sends non-binding notices to verified client wallet.
- **What exists / what is proposed:** Use recognized services for formal correspondence; avoid claiming wallet equals regulated delivery.
- **Legal / institutional condition:** Depends on sector, consent and required delivery channel
- **Economics / operations:** Customer adoption, service cost and risk unknown
- **Next proof or action:** Start with existing approved channel and optional reader.
- **Fallback:** Existing bank portal or paper notice.
- **Foundations:** [R1, R6] — see [reference list](REFERENCES.md).

### S20 — Enterprise replaces some printers and shredders

**PLAUSIBLE / PILOT · PLAUSIBLE · CORPORATE**

- **Flow:** Sign → read → retain → policy deletion; physical inputs still handled.
- **What exists / what is proposed:** Eliminate printing for selected internal workflows, not entire organization by default.
- **Legal / institutional condition:** Only eligible digitally originated workflows; holds and physical exceptions apply
- **Economics / operations:** Lifecycle and operational savings unmeasured
- **Next proof or action:** Inventory records; measure avoided sheets, energy, device life and disposal.
- **Fallback:** Retain printer/shredder for legacy material and mandated destruction.
- **Foundations:** [R10] — see [reference list](REFERENCES.md).

### S21 — Postal counter pickup with any enrolled client

**PLAUSIBLE / PILOT · PLAUSIBLE · POST**

- **Flow:** Recipient visits counter; authenticated client receives queued content.
- **What exists / what is proposed:** No need to require the original hardware; preserve approved procedure.
- **Legal / institutional condition:** Operator authority and identity procedure needed
- **Economics / operations:** Staff time, queue and support costs unknown
- **Next proof or action:** Test identity checks, delegates, accessibility and disputed receipt.
- **Fallback:** Existing post office pickup.
- **Foundations:** [R6, R11] — see [reference list](REFERENCES.md).

### S22 — Cross-provider / cross-border delivery

**PLAUSIBLE / PILOT · PLAUSIBLE · PUBLIC**

- **Flow:** Sender and receiver use different compliant providers.
- **What exists / what is proposed:** Exchange verifiable evidence without EIRENE being mandatory operator.
- **Legal / institutional condition:** Jurisdiction and recognized trust services must align
- **Economics / operations:** Interoperability and localization cost unknown
- **Next proof or action:** Pilot bilateral profile; check country-specific law and data transfer.
- **Fallback:** Established cross-border postal or electronic channel.
- **Foundations:** [R1, R3] — see [reference list](REFERENCES.md).

### S23 — Low-cost long-lived A4 reader for mass distribution

**RESEARCH / EVIDENCE · RESEARCH · HARDWARE**

- **Flow:** Proposed thin repairable device suited to full-page documents.
- **What exists / what is proposed:** Commercial e-paper exists; target cost and durability combination is unvalidated.
- **Legal / institutional condition:** Normal product safety, privacy and procurement rules
- **Economics / operations:** Unit cost, lifetime, repair and scale unproven
- **Next proof or action:** Benchmark off-the-shelf readers before designing custom hardware.
- **Fallback:** Existing phones, tablets or readers.
- **Foundations:** [R4] — see [reference list](REFERENCES.md).

### S24 — Confidential e-paper after abrupt power loss

**RESEARCH / EVIDENCE · RESEARCH · HARDWARE**

- **Flow:** Bistable display may retain the last visible page when power fails.
- **What exists / what is proposed:** Separate display clearing from storage sanitization; test residual images.
- **Legal / institutional condition:** No claim of validated sanitization
- **Economics / operations:** Security and design tradeoffs unknown
- **Next proof or action:** Test blanking, reserve power, ghosting and independent assessment.
- **Fallback:** Avoid showing sensitive information on unvalidated terminal.
- **Foundations:** [R4, R10] — see [reference list](REFERENCES.md).

### S25 — Lower whole-system environmental footprint

**RESEARCH / EVIDENCE · RESEARCH · IMPACT**

- **Flow:** Less paper may be offset by device manufacturing, replacements or energy.
- **What exists / what is proposed:** Compare use of existing devices with dedicated hardware and paper baseline.
- **Legal / institutional condition:** Environmental claims require substantiation
- **Economics / operations:** Life-cycle result unknown
- **Next proof or action:** Measure lifetime, actual displaced printing, transport, repair and e-waste.
- **Fallback:** Choose lower-impact path after assessment.
- **Foundations:** [R4, R10] — see [reference list](REFERENCES.md).

### S26 — Same postal jobs and routes after paper reduction

**RESEARCH / EVIDENCE · RESEARCH · IMPACT**

- **Flow:** Workers keep personal delivery, assistance and parcels where useful.
- **What exists / what is proposed:** Reduced letter mass is plausible, unchanged jobs/routes are not guaranteed.
- **Legal / institutional condition:** Labor consultation and employment law apply
- **Economics / operations:** Demand and workload effects unknown
- **Next proof or action:** Measure routes, visits, parcel load, worker feedback and service demand.
- **Fallback:** Negotiate transition with operators and workforce representatives.
- **Foundations:** [R11, R13] — see [reference list](REFERENCES.md).

### S27 — MAC address as global postal identity

**NOT SUPPORTED AS STATED · UNPROVEN / rejected · IDENTITY**

- **Flow:** A MAC identifies a local interface, can change or be randomized.
- **What exists / what is proposed:** Reject as permanent address or proof of ownership.
- **Legal / institutional condition:** Not a legal identity or public delivery address
- **Economics / operations:** Poor fit; no business case
- **Next proof or action:** Use private, stable identity with enrolled device keys.
- **Fallback:** EDA / ADE and verified aliases.
- **Foundations:** [R9] — see [reference list](REFERENCES.md).

### S28 — Tap alone proves legal delivery

**NOT SUPPORTED AS STATED · UNPROVEN / rejected · POST**

- **Flow:** Two devices touch; no explicit or recognized evidence.
- **What exists / what is proposed:** Reject automatic receipt inferred from NFC; separate consent from reading.
- **Legal / institutional condition:** Proximity alone does not satisfy applicable evidence requirements
- **Economics / operations:** False-acceptance and dispute risks
- **Next proof or action:** Require authenticated parties and authorized delivery evidence.
- **Fallback:** Existing approved channel.
- **Foundations:** [R1, R5, R11] — see [reference list](REFERENCES.md).

### S29 — Universal batteryless full-document archive

**NOT SUPPORTED AS STATED · UNPROVEN as stated · HARDWARE**

- **Flow:** One passive sheet holds a permanent image and allegedly browses arbitrary files offline.
- **What exists / what is proposed:** Image retention alone is real; CPU, storage access, radio and refresh need energy.
- **Legal / institutional condition:** Security and accessibility constraints
- **Economics / operations:** Hardware performance and cost unproven
- **Next proof or action:** Test a narrower batteryless display use case separately.
- **Fallback:** Powered reader or smartphone.
- **Foundations:** [R4, R5] — see [reference list](REFERENCES.md).

### S30 — Erase every copy, or remove all paper immediately

**NOT SUPPORTED AS STATED · UNPROVEN as stated · IMPACT**

- **Flow:** Mandate digital-only service or remote deletion of every exported copy.
- **What exists / what is proposed:** Cannot guarantee deletion of photographed/exported copies; some paper still required.
- **Legal / institutional condition:** Physical originals, holds, privacy, backups and accessibility exceptions
- **Economics / operations:** System-wide benefit not established
- **Next proof or action:** Retain alternatives and validate narrow sanitization claims.
- **Fallback:** Approved paper, export and retention workflows.
- **Foundations:** [R1, R10, R13] — see [reference list](REFERENCES.md).

## Conclusions
The strongest entry point is not a newly invented printer, phone identity network or proprietary document format. It is an interoperable client around existing digital records and delivery evidence, followed by a low-risk personal-delivery prototype. Poland's PUH offers a useful comparison because it still transforms digital input into a printed letter; this proposed electronic handover is not current PUH. The postal worker's role can be preserved in the design, while actual staffing effects remain unmeasured.

A phone alone can implement many client functions; use a dedicated e-paper terminal only when it solves a real accessibility, reading or workflow problem. Retain paper and other channels whenever law, accessibility, originals or failure conditions require them.
