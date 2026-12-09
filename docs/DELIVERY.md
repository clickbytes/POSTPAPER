# Delivery scenarios

![In-person delivery](../assets/delivery.svg)

All flows below are hypothetical. Postal operator authorization, device capabilities, security review and jurisdiction-specific legal recognition are required.

## A. Remote delivery
An issuer submits a signed document to a supported provider. An authenticated address lookup selects the recipient. The encrypted package is queued and a content-free notification is issued. The recipient fetches it through a phone or Wi-Fi-enabled e-paper client, verifies it and follows the service's acknowledgment rules. A pending notification is not necessarily a completed legal delivery.

## B. Phone relay
A paired phone can fetch documents using its available connection and transfer them to a nearby e-paper client over BLE or a suitable local Wi-Fi link. Authenticate the devices, verify document integrity on the reader, and define cache expiry. A phone is a relay and optional client; it is not the recipient's permanent identity.

## C. Personal delivery by postal agent
1. The operator assigns the agent an encrypted queue, routing addresses, scoped credentials and expiry policy.
2. The agent visits the physical address. Only necessary routing data is visible to the agent; the document body remains encrypted for the recipient where the delivery procedure permits.
3. The recipient presents a phone or EIRENE ONE. The agent starts NFC-assisted pairing; if unavailable, use an approved QR/local alternative.
4. Both endpoints authenticate, check the intended recipient and establish a secure session. Use a suitable secondary channel for larger data.
5. The recipient receives the document, verifies the issuer or sees a clear provisional status, and explicitly confirms receipt where required.
6. Both parties retain signed evidence. If offline, queue it for later reconciliation. Do not claim a qualified timestamp or legally final receipt until the relevant service validates the event.
7. The recipient reads or exports the document using their preferred client.

The physical interaction remains familiar: visit, identify, deliver and confirm. Letter transport weight could fall; the postal agent still carries necessary equipment and other postal items.

## D. Assisted delivery
At a post office or home visit, a trained agent supports an authorized recipient who lacks a phone, connectivity, or digital literacy. Options include loaned readers, accessible kiosks, delegated access and existing paper service. Prevent agent access to unnecessary content and require explicit consent for assistance. No account or phone purchase may become a condition for essential services.

## E. Domestic and cross-border integration
Where a statutory address exists (e.g. Polish ADE), use its recognized service and evidence model instead of assigning legal effect to a parallel private identifier. The Polish public hybrid service currently converts electronic correspondence to physical letters; personal electronic handover is a proposed alternative to study with the operator and authorities, not a feature claimed to exist.

## Failure and exception matrix
| Event | Proposed response |
|---|---|
| No recipient or refusal | Record attempt or refusal under existing procedures; never forge receipt |
| Recipient mismatch | Stop transfer; resolve identity through authorized workflow |
| Expired or revoked credential | Stop or mark pending; refresh trusted information |
| No internet | Allow eligible local handover; defer provider validation |
| Dead battery / no device | Assisted access or legally acceptable paper alternative |
| Interrupted session | Resume safely or restart; verify complete digest |
| Duplicate delivery | Same delivery ID; reconcile, no duplicate acknowledgment |
| Lost device | Revoke device keys, recover account and re-enroll securely |
| Changed phone number | Re-verify alias; never route by unverified old binding |
| Disputed receipt | Preserve evidence, provide independent review and appeal |
| Confidential screen left visible | Blank before lock; evaluate residual image and failure conditions |
| Physical original required | Deliver original under existing postal workflow |

## What is not implied
NFC proximity alone does not authenticate a person or establish consent, legal receipt, time of receipt or reading. No guarantee that every postal route or job is unchanged. No obligation to force paperless delivery on unwilling or excluded recipients.

## v0.2 illustrated workflows
![Doorstep storyboard](../assets/v02/03-doorstep.svg)

![Home inbox](../assets/v02/04-home.svg)

![Polish public hybrid baseline](../assets/v02/11-polish-bridge.svg)

![Fallback decision](../assets/v02/09-exceptions.svg)

Polish public e-delivery and PUH operate under specific procedures; government guidance in 2026 describes public/qualified delivery evidence, exceptions and current printed PUH. Receipt semantics may include events other than a personal confirmation under the applicable procedure. POSTPAPER's explicit acknowledgment is an illustrative local event, not a replacement for statutory rules. See [scenario atlas](SCENARIOS.md) and R11–R16.
