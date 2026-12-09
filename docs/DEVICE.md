# EIRENE ONE — optional personal electronic-paper terminal

**Concept hardware, no manufactured prototype.** E Ink is a third-party technology/brand; no supplier relationship is claimed. Equivalent e-paper technologies are admissible.

![Personal terminal](../assets/device.svg)

## Intended experience
A lightweight, document-focused terminal holds a personal correspondence archive and supports large text, document zoom, search, annotation and offline reading. A phone app may provide all core functionality; the terminal is optional, not an identity token that must be owned.

| Component | Illustrative target, not a specification |
|---|---|
| Display | Reflective monochrome e-paper, 8–13.3 inches; compare color/accessibility variants |
| Connectivity | NFC-assisted pairing, BLE, Wi-Fi, USB-C |
| Storage | Encrypted local storage; 16–64 GB candidate |
| Security | Hardware-backed keys, authenticated lock, signed updates |
| Power | Rechargeable replaceable/serviceable battery where feasible |
| Interface | Touch or physical controls, large text, screen-reader/phone companion options |
| Sync | Direct Wi-Fi, phone relay, or local transfer; user-controlled backup |
| Repair | Replace battery and worn parts; support long-term firmware and export |

Bistability reduces display hold power, not total system energy; a battery is still needed for processing, storage access, radio and display updates. No promise of a specific battery life or price.

## Paper and shredders
In a fully migrated digital workflow there is no printed sheet to shred. Retention expiry can be managed as digital deletion, with validated sanitization where needed. Cryptographic erasure is conditional on key lifecycle, encryption coverage, backups and implementation; display clearing and flash sanitization are distinct. The bistable display may remain visible after power loss, and ghosting can persist after an update. Investigate lock-screen clearing, power-failure behavior, image residuals, and secure end-of-life disposal. Refer to NIST SP 800-88r2 as a foundation, not a claim of compliance.

Legacy paper, damaged storage, classified material or certain legally mandated records may still require physical destruction. Ordinary shredders should not be removed from those workflows prematurely.

## Why not batteryless A4 sheets for every document?
Batteryless electronic tags and specialized displays are a possible future branch. A general-purpose offline personal archive with secure data transfer needs processing and energy. Thin, low-cost, durable A4 e-paper requires stronger evidence of economics, robustness and repairability at scale. Start with existing readers and phones; custom hardware is justified only by demonstrated unmet needs.

## Validation checklist
Measure offline usability, reading comfort, contrast, refresh latency, accessibility, battery use, failure recovery, ghosting, thermal behavior, storage security, repair cost, usable life and environmental impact. Compare with existing phones, tablets and e-readers instead of assuming a dedicated device is better.

## v0.2 product family
![Phone and e-paper interfaces](../assets/v02/05-wallet.svg)

The terminal is not a requirement for using the document service, and a phone-only implementation should be the first reference client. The display is bistable, not an inherently secure archive; abrupt loss of power can leave an image visible. Full device power and storage behavior must be tested separately. See [S23–S24 in the scenario atlas](SCENARIOS.md).
