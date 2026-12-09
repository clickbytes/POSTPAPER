# Technology readiness matrix — 9 December 2026

This is a qualitative concept assessment, not measured TRL or an EIRENE implementation report. Availability of a component does not validate the proposed product. Legal and institutional readiness are separate from technical readiness. References are linked by ID in [REFERENCES.md](REFERENCES.md).

| Label | Meaning |
|---|---|
| AVAILABLE | Existing demonstrated/commercial or institutional capability |
| FEASIBLE | Integration of mature building blocks, not yet implemented here |
| PLAUSIBLE | Credible design hypothesis with important prototyping/adoption uncertainty |
| RESEARCH | Existing foundations but consequential unresolved evidence |
| UNPROVEN | Insufficient evidence for the stated outcome |

## Digital information and trust
| ID | Capability | Assessment | Foundation / gap |
|---|---|---|---|
| D01 | Phone document wallets | AVAILABLE | EUDI framework and reference work [R3] |
| D02 | Electronic signatures, seals, timestamps | AVAILABLE | eIDAS services [R1,R2] |
| D03 | Qualified provider lists | AVAILABLE | EU trusted lists [R2] |
| D04 | Application-based scoped issuer approval | FEASIBLE | Existing certification processes; design governance |
| D05 | ODDF mobile app and export | FEASIBLE | Existing clients and signed document formats |
| D06 | ODDF interoperable profile | FEASIBLE | Reuse existing signed formats; conformance design |
| D07 | Offline integrity verification | AVAILABLE | Digital signatures; freshness limited by cached evidence |
| D08 | Long-term evidence renewal | AVAILABLE | Existing preservation services; profile and policy selection |
| D09 | Independently recognized EIRENE standard | PLAUSIBLE | Requires stakeholders, governance and formal process |
| D10 | Worldwide legal acceptance | UNPROVEN | Jurisdiction-specific rules, no automatic recognition |
| D11 | Fair scoped trust governance | PLAUSIBLE | Audits, revocation, appeals, conflict-of-interest controls |

## Personal device and communication
| ID | Capability | Assessment | Foundation / gap |
|---|---|---|---|
| H01 | Bistable reflective displays | AVAILABLE | E Ink [R4] |
| H02 | Existing e-readers for PDF documents | AVAILABLE | Commercial category, interoperability varies |
| H03 | NFC-assisted Bluetooth/Wi-Fi handover | AVAILABLE | NFC Forum specification [R5] |
| H04 | Local encrypted storage, Wi-Fi, BLE | AVAILABLE | Existing platforms |
| H05 | EIRENE ONE integrated terminal | FEASIBLE | Components exist; integration and certification not done |
| H06 | Phone relay and local sync | FEASIBLE | Existing wireless protocols; client compatibility |
| H07 | Multi-device protected archive | FEASIBLE | Key management and recovery need testing |
| H08 | Low-cost repairable A4 terminal at mass scale | PLAUSIBLE | Display and packaging costs, demand uncertain |
| H09 | Ultra-thin flexible, inexpensive A4 paper substitute | RESEARCH | Materials and manufacturing tradeoffs |
| H10 | Verified screen clearing after all failures | RESEARCH | Bistability, ghosting, power loss and testing |
| H11 | Multi-year environmental advantage | RESEARCH | Life-cycle assessment, device lifetime and displacement |

## Delivery and identity
| ID | Capability | Assessment | Foundation / gap |
|---|---|---|---|
| P01 | Statutory digital delivery address | AVAILABLE | Poland ADE [R6] |
| P02 | Registered electronic delivery | AVAILABLE | eIDAS / Poland [R1,R6] |
| P03 | Physical postal hybrid delivery | AVAILABLE | Existing print-and-deliver model [R7] |
| P04 | EDA opaque address and scoped aliases | FEASIBLE | Address resolution; privacy and recovery design |
| P05 | Phone-number alias | FEASIBLE | Rebinding and enumeration safeguards [R8] |
| P06 | MAC as permanent global delivery identity | UNPROVEN / rejected design | Local/randomized hardware identifier [R9] |
| P07 | Authenticated local file handover | FEASIBLE | NFC plus suitable secure transport [R5] |
| P08 | Offline receipt capture | FEASIBLE | Signed event, later validation, time uncertainty |
| P09 | Postal-agent workflow pilot | PLAUSIBLE | Operator agreement, client interoperability, usability |
| P10 | Legally effective offline personal digital delivery | PLAUSIBLE | Requires validated procedure and jurisdiction approval |
| P11 | Assisted access without personal smartphone | PLAUSIBLE | Cost, usability, identity and privacy validation |
| P12 | Cross-border interoperable delivery network | PLAUSIBLE | Existing legal foundations; institutional agreements |
| P13 | Lower physical load for letter carriers | PLAUSIBLE | Measure actual route and equipment weights |
| P14 | Maintaining employment and route frequency | RESEARCH | Labor economics and social analysis; no guarantee |

## Retention and transition
| ID | Capability | Assessment | Foundation / gap |
|---|---|---|---|
| T01 | Media sanitization program | AVAILABLE | NIST SP 800-88r2 [R10] |
| T02 | Policy-driven digital retention and deletion | FEASIBLE | Enterprise systems; backups and legal holds |
| T03 | Remove shredders from migrated paper-free workflow | PLAUSIBLE | Verify no legacy-paper or destruction requirement remains |
| T04 | Complete elimination of physical originals | UNPROVEN | Legal, accessibility and operational exceptions |
| T05 | Reversible ink and reusable passive paper at scale | RESEARCH / deferred | Earlier alternatives; not needed by current architecture |
| T06 | Society-wide paper-free operation | UNPROVEN | Adoption, resilience and law; target direction only |

## Priority order
1. **Now:** synthetic ODDF demonstration on existing devices, verify signed-document interoperability, model delivery events and receipt semantics.
2. **Next:** controlled, non-legal local transfer prototype; compare NFC, QR, BLE and Wi-Fi with failure testing.
3. **Pilot:** willing operator and accessible assisted service, independent privacy/security and legal review.
4. **Only if justified:** dedicated hardware and further material experiments.

No EIRENE production capability, partnerships, pilot data or corporate incorporation is asserted. The static demo illustrates behavior only.

## v0.2 scenario cross-reference
![Reality map](../assets/v02/12-reality.svg)

The original component table has 42 rows: 13 AVAILABLE, 11 FEASIBLE, 9 PLAUSIBLE, 5 RESEARCH (including deferred), and 4 UNPROVEN (including rejected). These counts refer to components, not implemented features or certification. The separate [30-scenario atlas](SCENARIOS.md) evaluates use cases with legal/institutional and economic columns. Its five next-action classes are deliberately not interchangeable with a numeric TRL or a probability of success.
