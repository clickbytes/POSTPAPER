# POSTPAPER — concept proposal
**EIRENE / Concept v0.2 / 9 December 2026**

## Purpose
EIRENE is a hypothetical technology corporation that could supply a cross-vendor ecosystem for correspondence after paper. It is not asserted to exist, be incorporated, own intellectual property, hold accreditation, or have agreements with any named organization. This repository is a public concept presentation, not a research program or a production codebase.

POSTPAPER separates the information, the delivery procedure, and the reading medium. The document is digitally authoritative where applicable; e-paper is one useful interface, not the sole place in which the document exists.

## The problem
Conventional correspondence consumes sheets, cartridges, envelopes, transport, storage and disposal capacity. Printer maintenance and repeated printing add friction. Digital correspondence already solves much of this, but many workflows still depend on physical handover, acknowledgment, document portability, legibility, or assisted access. A document wallet alone does not resolve every delivery or accessibility problem.

## The proposed ecosystem
- **ODDF:** a proposed Official Digital Document Format/profile and phone application for presenting, receiving, verifying and archiving correspondence. Reuse existing signed formats where practical.
- **EIRENE ONE:** optional e-paper document terminal for private reading, annotation and archive access.
- **EDA:** stable, opaque delivery identifier; phone-number and statutory-address aliases can be resolved with authorization.
- **EDP:** proposed interoperable delivery protocol/profile, including remote and face-to-face delivery.
- **TRUST:** an application-based, scope-limited issuer registry, built on existing identity and trust systems.
- **POST:** integration with postal operators and their existing human delivery workflows.
- **BRIDGE:** interoperability with national systems, enterprise document management and other clients.

These are logical product capabilities, not seven mandatory services or separate companies. Start with ODDF and existing devices; add interfaces only when needed.

## EIRENE's possible commercial role
EIRENE could provide a reference app, developer SDK, conformance tooling, enterprise integration, optional hardware reference design, support, or hosting. A federated, standards-based model with multiple delivery and trust providers is preferred over a single mandatory central operator. Base access, document verification and portability should remain possible without a paid EIRENE subscription. Actual legal form, financing, licensing terms and pricing remain open.

## Why personal e-paper?
A reflective, bistable display can be comfortable for long reading and can retain an image without display power. A terminal also offers a document-focused interface independent of the distractions of a general-purpose phone. This is a user-experience hypothesis, not a claim that dedicated hardware is essential. For many people a phone or ordinary computer is sufficient.

## Human continuity
A postal agent can still visit a recipient, establish the recipient's identity, assist with access and deliver correspondence locally. The agent need not transport every letter as paper or see the document body. Packages, legally required physical objects and paper alternatives remain. The concept does not guarantee unchanged route volumes or jobs; effects on workers must be measured and negotiated with operators and workforce representatives.

## Earlier concepts and scope decision
Three original layers included official digital documents, electronic paper and reversible physical printing. The present concept consolidates the first two: ODDF is the information layer; e-paper is an optional presentation layer. Reversible ink, reusable sheets and a flattening press are optional transitional concepts only. Do not make them dependencies of POSTPAPER. Existing shredders remain necessary wherever legacy paper or certain sensitive media require physical destruction.

## Non-goals
No social credit system, compulsory device, universal identity directory, mandatory blockchain, surveillance of reading, or promise of instantaneous legal recognition. EIRENE should cooperate with postal operators and public authorities rather than imply that it replaces them.

## Success criterion
A recipient can receive, verify, read, acknowledge, export and retain a document using an ordinary phone or optional e-paper device, including a properly authorized in-person workflow, without requiring the issuer to print it. Those who cannot or do not wish to use this path retain an accessible alternative.

## Visual proposal and scenario evidence
![Product family](../assets/v02/01-vision.svg)
See the [visual atlas](VISUAL_ATLAS.md) and [30-scenario matrix](SCENARIOS.md). The initial offer is an interoperable software client using existing delivery services. Dedicated hardware and postal-operator integration are conditional expansions. The updated proposal separates technical possibility from legal approval and operational evidence.
