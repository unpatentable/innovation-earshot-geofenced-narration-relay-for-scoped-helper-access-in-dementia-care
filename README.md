# Earshot-Geofenced Narration Relay for Scoped Helper Access in Dementia Care

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Value-Sensitive Design](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=value-sensitive-design)

---

### Why We Invented This Technology
Roughly 57 million people live with dementia worldwide (WHO's 2021 estimate), plus many more with mild cognitive impairment or intellectual disability, and banking, benefits and health portals now sit behind passwords and two-factor codes they cannot reliably manage. Families cope by logging in as the person: a CHI 2025 workshop paper describes this as the usual form of banking help, and notes it blurs who did what, breaches most providers' terms and opens a door to financial abuse. A 2026 JAGS study found under 3% of patients with a dementia or cognitive impairment diagnosis had formal proxy access to their health record portal. If nothing changes, people keep losing either access or autonomy, and a 2026 scoping review still flags online banking as underexplored. Passkeys, on-device biometrics, verifiable-credential delegation and on-device anomaly detection are now on ordinary phones, so graded, auditable shared access is buildable in a way it was not five years ago.

### The Innovation
## Abstract
The Earshot Relay is a home-anchored device that holds a person's account credentials and is the only path through which helpers can act. A helper, located anywhere, drives a browser running on the anchor under their own passkey. Every consequential action is paused and spoken aloud in plain language into the person's room. It is released only after the anchor verifies by microphone loopback that the announcement was emitted, verifies by radio ranging that the person was within earshot, and applies a commit rule matched to the person's current participation tier. Assent requirements relax as capacity fluctuates; a one-button dissent never weakens. Helper reach is global, but authority exists only inside the room.

## Background & Prior Work
HCI studies document that close others routinely hold older adults' banking credentials, which erases attribution (Latulipe et al., "Unofficial Proxies"; "Beyond the 'Unofficial Proxy'", CHI 2025; Ryan et al., CHI 2025 review on dementia). Proposed remedies include:
- bank-side proxy accounts with behavioural nudges (Latulipe et al., 2024);
- delegated WebAuthn credentials (ePrint 2022/303);
- pre-approval patents that push transaction details to the account holder's handset (US10909518B2; US8459544B2).

Location-scoped delegation exists for device controls (US10148805B2) and spatial roles (GEO-RBAC). Sound-Proof uses ambient audio to prove device proximity.

The proxy-account and delegated-credential schemes require relying-party changes, and the pre-approval patents assume a holder who can operate an approval screen. None of the items found makes verified, in-room spoken disclosure the release condition for a delegate's action. None adapts the required response to fluctuating capacity.

## Competitive Landscape & Strategic Edge
Current products each cover one slice:
- Password-manager emergency access (Bitwarden, LastPass) hands over whole vaults.
- Monitoring services (EverSafe, Carefull) alert after the fact.
- Controlled-spend cards (True Link, Sibstar) cover card payments only.
- Bank third-party mandates and powers of attorney are binary and slow.
- Apple Assistive Access simplifies the interface but not delegation.

The blind spot is that each treats the person either as the operator or as absent. None treats the person as an audience whose presence, attention and reaction can be measured and can gate authority. Live-event engagement practice already works this way, with cue sheets, audience-response systems and prime-time scheduling. The relay needs no cooperation from banks, so a small open-source team can ship it.

## Core Concept
**Architecture.** The anchor is a mains-powered single-board computer (Raspberry Pi 5 class) with:
- a TPM 2.0 module, 5 W speaker, MEMS microphone and 7–10-inch display;
- a BLE 5 radio (optionally a UWB module such as the DWM3000) and an NFC reader;
- a 60–100 mm illuminated STOP button.

It runs a TPM-sealed credential vault, a Chromium instance driven over the Chrome DevTools Protocol (CDP), an offline text-to-speech engine (e.g. Piper) and a keyword spotter (e.g. Vosk). The person wears a bonded BLE tag (wristband, pendant or phone). Each helper authenticates to the anchor with their own WebAuthn passkey over a WireGuard or WebRTC tunnel. The helper receives only a pixel stream of the anchor's browser and sends input events back. The vault autofills logins and TOTP codes locally. Developer tools, view-source and vault pages are blocked, so helpers never see or hold a credential.

**Geofenced isolation in three layers.**
1. Credential isolation: the vault unseals only when the anchor's boot-time environment fingerprint (wired gateway MAC, visible Wi-Fi BSSID set) matches enrolment. A relocated anchor stays sealed until the person and a second supporter re-enrol it.
2. Authority isolation: commit decisions are made only inside the earshot zone, a radius R_e (default 6 m, calibrated per room) around the anchor, physically bounded by room acoustics.
3. Session isolation: each helper session uses a fresh browser profile. If the tag leaves R_e, the relay freezes within 5 s (BLE supervision timeout 2–4 s). This is the "walk-out" rule.

**Narration gate.** Per-site "cue sheets" let the anchor recognise consequential requests. Each is a JSON file of URL patterns, CSS selectors for payee, amount and action verb, and a risk class. The steps are:
1. Intercept: matching submissions are held with CDP `Fetch.requestPaused`.
2. Narrate: a fixed template, never helper-authored, is spoken and displayed with the helper's photo, e.g. "Anna wants to pay forty-two pounds to British Gas." It is at most 15 words, at 120–140 words/min and 65–70 dBA at 1 m, raised to at most 75 dBA in noise.
3. Verify emission: the microphone records during playback. The anchor computes the normalised cross-correlation of emitted and captured waveforms. It requires a peak ≥ ρ_min (default 0.3, set at installation) and a level ≥ ambient + 10 dB. A muted, unplugged or smothered speaker fails.
4. Verify earshot: the tag stays bonded with RSSI above the calibrated threshold (or UWB range ≤ R_e) throughout the narration and reaction window.
5. Apply the commit rule, then release or abort the request.

If step 3 or 4 fails, the action is queued for re-narration and expires after 7 days.

**Commit rule.** Risk classes:
- R0: view only.
- R1: payment to a pre-listed "repertoire" payee under a cap (e.g. £150).
- R2: new payee or over-cap payment.
- R3: structural change (credentials, contact details, adding helpers).

Participation tiers:
- T3 Lead: for R1–R2 the person must choose between two large on-screen cards (helper's face / "not now").
- T2 Applause: R1 commits after 20 s without dissent; R2 needs one affirmative press or spoken "yes".
- T1 Quiet House: R1 commits after 30 s of verified presence without dissent; R2 needs a second supporter's countersignature and a 24 h cooling-off.
- T0 Empty House (tag absent more than 72 h, e.g. hospitalisation): R1 only, under a weekly cap, with a digest to the second supporter.

R3 always needs the second supporter plus 72 h. Holds longer than a web session use signed pre-clearance tokens for the exact (site, payee, amount) tuple, valid 7 days. The helper re-submits, and only a short "now happening" announcement plays.

Dissent invariant: at every tier, pressing STOP or saying "stop" aborts the held request, suspends that helper for 60 min and notifies the second supporter. Three dissents in 14 days drop that helper to R0 pending review. Dissent needs no authentication, because its worst case is delay.

**Capacity tracking without testing.** The anchor keeps a participation ratio p = timely responses / response-requesting narrations over the last N = 20. Promotion is fast: three consecutive timely responses. Demotion is slow: p < 0.4 across two consecutive 14-day windows, plus acknowledgement by the second supporter. Demotion never goes below a floor the person fixed at enrolment. Response rates are also binned by hour with exponential weighting (half-life 14 days). Deferrable narrations are scheduled into the three best hours ("prime time"), which accommodates diurnal fluctuation such as sundowning. An enrolment mandate, signed with the person's passkey while capable, fixes per-helper scope ceilings, repertoire payees and the tier floor.

**Attribution and revocation.** Each event appends to a hash-chained log: H(prev ‖ helper credential ID ‖ action ‖ narration hash ‖ correlation score ‖ range samples ‖ reaction ‖ time). The entry is signed with the TPM's ECDSA P-256 key and mirrored to the second supporter. Each helper is represented by a photo NFC card docked on the anchor. Lifting a card revokes that helper; holding STOP for 5 s revokes all. At home the person uses the same anchor without recalling secrets, because tag plus place unlock autofill.

## Physics & Logical Feasibility
Speech at 65–70 dBA at 1 m falls about 6 dB per doubling of distance in the direct field. That gives roughly 53–58 dBA at 4 m before reverberation adds energy, which is above a typical quiet-room ambient (35–45 dBA, estimate). Television masking is handled by ambient measurement, a volume increase or deferral.

Cross-correlating a known emitted waveform against microphone capture is standard echo-path estimation. It proves emission into the room, not comprehension, so the claim is deliberately limited to "audibly disclosed in presence".

BLE RSSI ranging errs by metres under multipath, so thresholds use hysteresis. UWB (decimetre accuracy) is the higher-assurance option. CDP request pausing, TPM sealing, WebAuthn and offline TTS are shipping technologies. Bank sessions time out when idle, hence the 20–30 s reaction windows and pre-clearance tokens for longer holds.

Prerequisites are home broadband, a worn tag, and second factors the vault can produce (TOTP or passkey).

## Implementation Readiness & Key Constraints
Roadmap:
- Months 0–3: relay, vault, helper client and cue sheets for three sites.
- Months 3–6: narration, loopback verification, commit engine and log.
- Months 6–12: ethics-approved in-home pilots with a handful of person–helper pairs, co-designed with dementia organisations.

Estimated bill of materials is $150–250 per anchor. Engineering is about four person-months, which keeps the total within $50,000 (estimates).

Expected challenges:
- Cue sheets need maintenance as sites change; unrecognised pages fail closed to R0.
- SMS one-time codes go to the person's phone, so accounts must migrate to TOTP or passkeys.
- Some sites run bot-detection.
- Hearing loss needs alternatives (display, light cue, hearing-aid streaming).
- The tag must actually be worn.
- Many terms of service prohibit third-party credential use.

## Utility & Purpose
The relay replaces the choice between lockout and full credential surrender with a graded middle ground. The person never has to remember a secret. The helper never possesses one. Every helper action is attributed, scoped and reversible, by lifting a card or pressing a button. The person stays the witnessed centre of their own affairs for as long as they can hear, see or object.

Beneficiaries are people with dementia or mild cognitive impairment, family helpers who want proof of propriety, and care agencies that need auditable boundaries. Immediate uses are bill payment, benefit and utility portals, and patient-portal messaging.

## Potential Applications & Impact
The same gate suits other fluctuating-capacity contexts: acquired brain injury, intellectual disability, post-delirium recovery and psychiatric advance directives. Health portals are a strong candidate. Search results reported very low registered-proxy uptake among patients with dementia alongside signs of informal login sharing.

Institutions could adopt the mechanism natively by carrying the anchor-signed narration receipt as an attestation inside OAuth Rich Authorization Requests or OpenID CIBA flows.

More broadly, "audibly disclosed in presence, with standing dissent" is a new assurance primitive between "user authenticated" and "proxy authorised". It maps onto supported-decision-making law. It could also gate household AI agents that act on a resident's accounts.

## Market/Adoption Feasibility (If Applicable)
Adoption needs no relying-party integration: the anchor looks to a bank like the customer's usual device at the usual address. Hardware is commodity and the software stack is open source (Chromium, WireGuard, Piper, Vosk, TPM tooling). Community cue sheets scale the way ad-block filter lists do.

Likely channels are dementia charities, occupational therapists, memory clinics and telecare installers. Barriers are installation effort, cue-sheet upkeep and institutional terms of service. The durable path is persuading banks and portals to accept narration receipts as evidence for formal delegated access. Open publication keeps the gate, tiers and receipt format free for any vendor.

## Risk & Counterarguments
- A coercive helper who is physically present can pressure the person or carry the tag to the anchor. The relay only guarantees attribution, second-supporter visibility and dissent counters, not prevention.
- Habituation may turn "applause" into a rubber stamp, which is why affirmative assent never authorises R3 alone.
- Spoken financial detail may embarrass the person before visitors; a discreet mode omits amounts.
- Narration may confuse or distress some people in later stages.
- Environment fingerprints are spoofable deterrents.
- Participation ratios are not capacity assessments, and the system must never be represented as adjudicating legal capacity or replacing a power of attorney.
- Credential-relay use may breach account terms.

## Open Questions & Future Research Directions
- Which narration phrasing, voice (synthetic, helper's or the person's own earlier recording) and length best support understanding across dementia stages?
- Do the participation-ratio thresholds (0.4, N = 20) track clinically meaningful fluctuation, and how should apathy be distinguished from inability?
- Can cue sheets be generated semi-automatically and verified safely?
- How should the mechanism work in shared rooms and care homes with overlapping earshot zones?
- What evidentiary weight would courts or safeguarding boards give narration receipts?
- Could a standards-track receipt format let relying parties consume them directly?

Controlled in-home studies are needed before any efficacy claim.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose central mechanism was not found in prior art. The closest items are US10909518B2 and US8459544B2 (handset pre-approval of delegate transactions), Latulipe et al.'s proxy accounts, US10148805B2 (geofenced delegation of device controls) and Sound-Proof (audio proximity). Three things are new:
1. An acoustically verified, ranging-confirmed in-room narration is the release condition for delegated actions.
2. The commit rule is asymmetric: assent weight varies with participation-derived tiers, while unauthenticated dissent is invariant.
3. A home-sealed credential relay separates remote reach from room-bound authority.

Only three searches were run, so the absence of anticipating art is not conclusive.

## References & Prior Art Checks
Found by search:
- [Ryan et al., CHI 2025](https://pure.strath.ac.uk/ws/portalfiles/portal/271655943/Ryan-etal-CHI-2025-Assisting-care-recipients-with-dementia-in-accessing-and-using-their-online-financial-accounts.pdf)
- [Beyond the 'Unofficial Proxy', CHI 2025](https://dl.acm.org/doi/full/10.1145/3706598.3713160)
- [Unofficial Proxies](https://www.researchgate.net/publication/360263297_Unofficial_Proxies_How_Close_Others_Help_Older_Adults_with_Banking)
- [Proxy Accounts and Behavioural Nudges](https://dl.acm.org/doi/fullHtml/10.1145/3670947.3670962)
- [Unlinkable Delegation of WebAuthn Credentials](https://eprint.iacr.org/2022/303.pdf)
- [US10909518B2](https://patents.google.com/patent/US10909518B2/en)
- [US8459544B2](https://patents.google.com/patent/US8459544B2/en)
- [US10148805B2](https://patents.google.com/patent/US10148805B2/en)
- [Southerland et al., JAGS](https://agsjournals.onlinelibrary.wiley.com/doi/10.1111/jgs.70675)

From recall:
- Karapanos et al., "Sound-Proof", USENIX Security 2015.
- Damiani et al., "GEO-RBAC", ACM TISSEC 2007.
- RFC 9396 (OAuth Rich Authorization Requests).
- OpenID CIBA Core 1.0.
- WCAG 2.2 SC 3.3.8.

**Prior art searched:**
1. Query: `dementia caregiver delegated account access authentication scoped proxy "cognitive impairment" design study banking helper credentials sharing`. Used: Ryan et al.; Beyond the 'Unofficial Proxy'; Unofficial Proxies; Southerland et al.
2. Query: `patent delegate caregiver transaction announced aloud to account holder at home device before execution, presence of account holder required, veto, geofence`. Used: US10909518B2; US8459544B2; US10148805B2. No spoken-announcement or presence-gated match was returned.
3. Query: `home-anchored credential proxy remote browser caregiver co-presence proximity "delegated" authentication older adults passkey shared access accountability prototype`. Used: Proxy Accounts and Behavioural Nudges; Unlinkable Delegation of WebAuthn Credentials. No home-anchored relay match was returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/earshot-geofenced-narration-relay-for-scoped-helper-access-in-dementia-care)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-earshot-geofenced-narration-relay-for-scoped-helper-access-in-dementia-care)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-earshot-geofenced-narration-relay-for-scoped-helper-access-in-dementia-care)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Earshot-Geofenced-Narration-Relay-for-Scoped-Helper-Access-in-Dementia-Care.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Earshot-Geofenced-Narration-Relay-for-Scoped-Helper-Access-in-Dementia.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Earshot-Geofenced-Narration-Relay-for-Scoped-Helper-Access-in-Dement.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/zHt3OEwYRz2b8PrOkRRM0VBHxuOkR837t92JvDSsa1w)
- [View Implementation Guide on Arweave](https://arweave.net/QF2AD_inNoD23L-ydqNSzmwtIfvr2zfQx_XW2FnAs6Y)

**Suggested Citation:**
> Unpatentable.org (2026). *Earshot-Geofenced Narration Relay for Scoped Helper Access in Dementia Care.* Defensive Publication Series.
> https://unpatentable.org/innovation/earshot-geofenced-narration-relay-for-scoped-helper-access-in-dementia-care

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Value-Sensitive Design",
  "published": "2026-12-06",
  "arweave_main_tx": "zHt3OEwYRz2b8PrOkRRM0VBHxuOkR837t92JvDSsa1w",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "QF2AD_inNoD23L-ydqNSzmwtIfvr2zfQx_XW2FnAs6Y",
  "value_unlocked": "$39B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
