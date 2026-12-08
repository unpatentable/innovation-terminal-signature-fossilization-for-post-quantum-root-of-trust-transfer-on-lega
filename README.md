# Terminal-Signature Fossilization for Post-Quantum Root-of-Trust Transfer on Legacy Boot ROMs

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Quantum-Safe Security](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=quantum-safe-security)

---

### Why We Invented This Technology
The false assumption, held by chipmakers, device OEMs and standards bodies, is that a device's root of trust is only as upgradeable as its silicon. On this view, anything shipped with an RSA/ECC firmware-verification key burned into ROM or one-time fuses can only be made quantum-safe by physical replacement. The people exposed are the owners of long-lived connected devices: cars, smart meters, home routers, insulin pumps and cardiac implants, industrial controllers. That is plausibly several billion of the roughly 20 billion connected devices in service (my estimate, not checked by search), many with 10-25 year lifetimes that will outlast classical signatures. If nothing changes, the choice is a recall and e-waste bill likely in the hundreds of billions of dollars, or a fleet whose update channel an attacker with a forged signature can use to push malicious firmware at scale. It stays unsolved because migration effort focuses on TLS and data centers, OEMs earn from replacement rather than retrofit, and nobody owns fielded devices after sale.

### The Innovation
## Abstract
Deployed devices whose boot ROM verifies stage one with a fixed RSA/ECC key are widely considered unfixable against quantum forgery. This concept inverts the premise. Instead of replacing the ROM key, it lets that key sign exactly one more object, a minimal hash-based-signature (LMS) "capstone" loader. It then irreversibly immobilizes the bytes the ROM consults for authentication, using lock bits already present in the device's storage. With the signature frozen, the unmodified ROM's classical check collapses mathematically into a SHA-256 preimage check, which Shor's algorithm does not break. Authority passes to the capstone's post-quantum key by over-the-air update, borrowing the cap, daily-cover and monitoring-well discipline of engineered landfill closure.

## Background & Prior Work
Industry guidance treats ROM/OTP-anchored classical keys as non-remediable. SEALSQ, Unsung and postquantum.com state that such a root needs hardware intervention or replacement, and the keyfall inventory tool reports hardware replacement for classical-only ROMs. The published workaround adds LMS/XMSS verification at the lowest updatable stage (quantumnetwork.ch, Zyberum; wolfBoot supports LMS). Its proponents concede the layer below remains classically signed, so a forged stage one still boots. Patents found address new silicon only: an OTP bit selecting a PQC verifier (US 12346450), a stored-hash check updated via hash-based signatures (US 11720683), and algorithm-switchable SoCs (US 12475061).

Permanent bootloader write-protection is itself well known (e.g., ChromeOS read-only firmware, from recall). What is missing is its use as a quantum-migration primitive, with a proof of what must minimally be frozen and why the ROM then becomes quantum-safe on its own.

## Competitive Landscape & Strategic Edge
Silicon vendors (NXP, ST, Infineon, Qualcomm, Espressif) sell PQC-capable successor chips. Security vendors (wolfSSL, PQShield, SEALSQ) sell PQ bootloaders and secure elements. Each has a commercial incentive to frame legacy ROMs as end-of-life. The blind spot is treating the ROM's verifier as the asset to upgrade. The attacker's real requirement is not a forged signature but a place to put one where the ROM will read it. Storage lock bits ship in nearly every eMMC, UFS, SPI-NOR and MCU flash and are mostly unused; they are the neglected resource. An open, silicon-agnostic procedure removes the recall-versus-exposure dilemma and prevents a 20-year toll on a fleet-saving retrofit.

## Core Concept
**Principle.** A hazardous landfill cell is not made safe by detoxifying its contents. It stops accepting waste, is capped, and is monitored. Likewise the ROM key is not replaced; it is closed. Two terms are used below:
- The *authentication skeleton* S is every byte the ROM reads to locate, parse and authenticate stage one: fixed-offset headers, length/offset/pointer fields, the key table or certificate chain, and the signature σ.
- The *capstone* C is the stage-one code that S authenticates.

**Fossil property.** If S cannot change, the ROM accepts only images whose digest satisfies the verification equation for the frozen σ.
- **RSA PKCS#1 v1.5:** σ^e mod N encodes exactly one digest.
- **RSA-PSS:** the recovered salt and H are fixed, so the digest must satisfy Hash(pad‖mHash‖salt)=H, a second-preimage problem.
- **ECDSA:** with (r,s) fixed, s⁻¹(h′+rd)·G must have x-coordinate r, so h′ ∈ {h, −h−2rd} mod n. For P-256 that is at most about four digest strings per trusted key.

A quantum adversary who knows d can compute these targets but must still find an image hashing to one of them. That costs about 2^254 classical work or about 2^127 Grover iterations for SHA-256. The broken signature scheme therefore degenerates into hash pinning, enforced by the unmodified ROM at every boot. Freezing S is the minimal sufficient condition. Freezing S∪C is the preferred embodiment, because it adds defence in depth and prevents denial of service by code corruption.

**Capstone.** C is a deterministic, reproducibly built image of ≤16 KB (estimate; Spotflow reports a wolfBoot LMS build of about 14.9 KB). It contains only:
- SHA-256;
- an LMS/HSS verifier per NIST SP 800-208 / RFC 8554 (e.g., two-level HSS, LMS_SHA256_M32_H10–H15, LM-OTS W8, or W4 for slow MCUs);
- the 32-byte LMS root identifiers of two independent signing authorities;
- a reseal routine;
- a loader for the updatable stage 1.5.

C has no self-update path and no network or parser code. LM-OTS W8 verification needs at most 8,670 hash calls plus the Merkle path, an estimated 0.1–0.9 s worst case on unaccelerated Cortex-M-class cores. W4 needs at most 1,005 calls for about 1.1 KB more signature. All cryptographic agility (ML-DSA, hybrids) lives in stage 1.5, which C authenticates.

**Closure procedure.**
1. *Ingress inventory.* Enumerate every ROM-honoured path: primary and redundant slots, recovery/serial-download mode, removable-media boot, and signed debug unlock. Each must receive an identical fossilized C+S or be disabled with existing OTP configuration. Any path that cannot be closed is recorded as a physical-access residual.
2. *Terminal signature.* The classical HSM signs C once per SKU. The digest is appended to a closure manifest, a Merkle tree over every digest the key has ever signed, and the root is published.
3. *Staged install.* An ordinary update first installs an LMS-gated updater. The dual-signed migration bundle then writes C+S to the inactive slot. The device must complete three consecutive watchdog-supervised boots through C, each verifying stage 1.5.
4. *Cap.* Apply the storage's irreversible lock:
   - eMMC: permanent boot-partition write protection plus permanent boot-configuration protection (JEDEC BOOT_WP, BOOT_CONFIG_PROT);
   - UFS: permanent boot-LU write protect (bLUWriteProtect);
   - SPI-NOR: OTP status-register lock or permanent block lock;
   - MCU: permanent write-protection option bits.
5. *Seal probe.* Attempt to program a sacrificial all-ones word placed inside the locked unit but outside the ROM-hashed range. Accept the seal only if the word reads back unchanged. Then repeat steps 3–5 for the other slot.
6. *Daily cover.* Where only reset-scoped locks exist, C asserts them as its first action on every boot, before any interface is enabled. Because the ROM only ever launches genuine C, the lock is re-established inductively each power cycle.

**Key retirement and monitoring wells.** Because C never changes, the classical key is never needed again. Its HSM shares can be destroyed by quorum ceremony, or optionally escrowed. Stage 1.5 embeds the manifest root. It treats any image that verifies under the classical key but is absent from the manifest as evidence of key compromise, and emits an HMAC-authenticated alert under a per-device symmetric key enrolled at closure. The fleet thereby becomes a distributed detector of real-world quantum or insider forgery.

An optional embodiment applies where the SoC exposes a hardware-unique key (HUK) with a sticky read lock. C derives CDI = HMAC-SHA256(HUK, H(stage 1.5)‖seal status) and then locks the key. This gives DICE-style, symmetric-rooted attestation that the cap is intact.

**Scope.** The method defeats remote forged updates and persistent boot-level implants. It does not stop an attacker who physically replaces external flash, nor ROM download modes that cannot be fused off. Those remain unit-by-unit physical attacks, as today.

## Physics & Logical Feasibility
No ROM change, new hardware or new mathematics is required. The ROM still executes its original RSA/ECC check; the method only constrains its inputs. Lock bits are one-time-programmable cells or controller-enforced states defined in JEDEC eMMC/UFS standards and vendor NOR/MCU datasheets. Security reduces to SHA-256 preimage resistance, where Grover gives only a quadratic speed-up, and to LMS, whose security rests on the same hash.

Prerequisites:
- an irreversible or reset-scoped lock covering S;
- hardware write-protect pins, where present, strapped so software locks are honoured (checked empirically by the seal probe);
- migration completed while the classical key is still unforgeable;
- a defect-free capstone, since it is permanent.

Flash retention in locked regions is unchanged, and identical redundant slots mitigate bit rot.

## Implementation Readiness & Key Constraints
The roadmap below is an estimate.
- **Months 0–9:** a reference capstone in C with machine-checked memory safety and functional verification of the LMS path, plus skeleton maps for five to ten dominant ROM formats (e.g., i.MX HAB, ESP32 Secure Boot v2, STM32MP, Qualcomm, Zynq).
- **Months 9–18:** lock drivers, seal probe, ingress-inventory tooling, and hardware-in-the-loop brick-rate testing with power-fail injection at every step.
- **Months 18–36:** pilot fleets and regulator engagement (UNECE R156, FDA premarket cybersecurity guidance, metering authorities).

Estimated cost is USD 30–60 million, below the ceiling. Expected challenges:
- per-SKU differences in lock availability and pin strapping;
- ROMs with unclosable recovery paths;
- stateful-LMS signer discipline (HSM-held state, two authorities);
- eMMC write-protect granularity;
- OEM acceptance of a permanent, non-updatable loader.

## Utility & Purpose
The method converts "replace or remain forgeable" into a software campaign. Vehicle ECUs, medical devices, smart meters, routers and industrial controllers gain a post-quantum firmware root without recall. Owners avoid hardware replacement. Regulators get an auditable closure artefact: the published capstone hash, the manifest root and per-device seal status. Patients and drivers are protected from silent fleet-wide malicious updates. Immediate use cases are product lines with a field-updatable stage one, lockable boot storage and five or more years of remaining service life. Destroying the classical key also removes today's classical key-theft risk.

## Potential Applications & Impact
- **Automotive:** telematics and infotainment SoCs booting from eMMC/UFS, and gateway ECUs.
- **Metering and industrial:** MCUs with permanently lockable internal flash.
- **Networking:** SPI-NOR routers and customer-premises equipment.
- **Medical:** bedside devices and programmers, and implants during routine interrogation.

Ripple effects:
1. A new audit metric for legacy secure boot: the size of the ROM's acceptance set.
2. Closure manifests as a public record separating legitimate historical signatures from later forgeries, which aids forensics.
3. The tripwire fleet as an empirical sensor for cryptographically relevant quantum attacks on signatures.
4. Reduced e-waste, since extending the service life of billions of boards avoids premature scrapping. This is the literal waste-management dividend.

Standards bodies could adopt skeleton maps as conformance profiles.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per device is an update download and a one-time lock, with no bill-of-materials change. Engineering cost concentrates in per-platform skeleton maps and capstone ports, which are reusable across OEMs when open.

Barriers and mitigations:
- Fear of bricking, mitigated by trial boots, redundant slots and power-fail testing.
- Loss of stage-one updatability, mitigated by keeping C minimal and moving all logic to stage 1.5.
- Vendor reluctance to cannibalise hardware refresh.

Enablers are CNSA 2.0 timelines favouring LMS/XMSS for firmware, mature open implementations (wolfBoot, Cisco hash-sigs), and insurers or regulators accepting closure attestations as evidence of quantum readiness.

## Risk & Counterarguments
1. A capstone defect is permanent. Mitigations are extreme minimalism, formal verification and dual LMS authorities.
2. Capture race: an adversary who can forge before closure could cap a device with their own key. Closure must precede quantum capability, and late devices need physically attested servicing.
3. Lock semantics vary, and mis-strapped write-protect pins void the cap; hence the seal probe.
4. Physical flash replacement and signed-debug forgery remain.
5. Critics may call this "just write-protecting the bootloader". The contribution is the acceptance-set proof, the minimal skeleton rule and the closure workflow.
6. Irreversibility conflicts with right-to-repair expectations. An owner-controlled second LMS authority is a possible remedy.
7. LMS state reuse at the signer would be catastrophic.

## Open Questions & Future Research Directions
- Which deployed ROM formats let authenticated-range fields exclude later stages, and which force whole-image coverage?
- Can skeleton maps be extracted automatically from ROM dumps by symbolic execution?
- How should laggard devices be re-admitted after the closure date: peer-gated installation through an already-capped gateway, or bench audit only?
- What fraction of fielded boards have write-protect pins strapped compatibly?
- Can ROMs whose key tables store only hashes of never-used sibling keys exploit those unrevealed public keys as an additional barrier?
- Is a stateless SLH-DSA verifier small enough to serve as a second capstone authority?
- Formal models of the inductive daily-cover lock under brown-out and glitch conditions are needed.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art falls into three groups:
- layered PQ verification at the first updatable stage, which leaves the ROM-checked layer forgeable (quantumnetwork.ch; the ESP32-S3 GitHub issue);
- designed-in hash/OTP schemes for new silicon (US 11720683, US 12346450);
- generic bootloader write-protection.

None of the three searches found a retrofit that freezes ROM-consumed authentication data to neutralise quantum forgery. The sources instead prescribe replacement. Three things are new here:
1. The fossil property: a proof that freezing the skeleton reduces an unmodified classical ROM check to SHA-256 preimage resistance, with the minimal byte set defined.
2. The closure workflow, with ingress inventory, seal probe and inductive relock.
3. Retired-key manifest tripwires.

## References & Prior Art Checks
From recall (no URL retrieved): NIST SP 800-208; RFC 8554 (LMS/HSS); NSA CNSA 2.0; JEDEC JESD84-B51 (eMMC 5.1); TCG DICE; wolfBoot; Cisco hash-sigs; ChromeOS verified boot.

Found by search:
- [SEALSQ PQC Imperative](https://www.sealsq.com/hubfs/White%20Papers%20-%20Use%20Cases/SEALSQ_PQC_Imperative.pdf.pdf?hsLang=en)
- [Unsung: quantum risk in embedded/OT](https://www.unsungltd.com/blog-posts/quantum-risk-embedded-ot)
- [postquantum.com: Signature Supply Chain](https://postquantum.com/post-quantum/signature-supply-chain/)
- [quantumnetwork.ch: LMS/XMSS firmware signing](https://quantumnetwork.ch/knowledge-base/crypto-agility/lms-xmss-firmware-signing-post-quantum-how-does-it-work/)
- [Zyberum migration guide](https://zyberum.com/insights/post-quantum-cryptography-migration-guide)
- [ESP32-S3 GitHub issue](https://github.com/tmijail/mqtt-rs485-gateway/issues/413)
- [Spotflow: NSA post-quantum firmware signing](https://spotflow.io/blog/nsa-post-quantum-firmware-signing/)
- [keyfall](https://github.com/Atom1cByte/keyfall)
- [US 12346450](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12346450)
- [US 11720683](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11720683)
- [US 12475061](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12475061)
- [US 12050692](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12050692)
- [US 12531724](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12531724)

**Prior art searched:**
1. "post-quantum secure boot legacy devices immutable boot ROM RSA ECDSA key cannot be updated write-protected second-stage bootloader LMS "root of trust" migration without hardware replacement". Used: SEALSQ, Unsung, postquantum.com, quantumnetwork.ch, Zyberum, the ESP32-S3 issue, US 12346450, US 12050692.
2. "quantum-safe secure boot classical ECDSA signature stored in write-protected or OTP flash "second preimage" hash pinning bootloader immutable signature block quantum attacker cannot replace". Used: US 11720683, US 12475061. The hash-based secure-boot papers returned were adjacent only.
3. "permanently write-protect first-stage bootloader flash so quantum-forged ECDSA signature accepted by boot ROM cannot be installed; locked bootloader with LMS verifier becomes post-quantum root of trust retrofit; destroy classical signing key". Used: Spotflow, keyfall, US 12531724. No result described the retrofit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/terminal-signature-fossilization-for-post-quantum-root-of-trust-transfer-on-legacy-boot-roms)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-terminal-signature-fossilization-for-post-quantum-root-of-trust-transfer-on-legacy-boot-roms)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-terminal-signature-fossilization-for-post-quantum-root-of-trust-transfer-on-legacy-boot-roms)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Terminal-Signature-Fossilization-for-Post-Quantum-Root-of-Trust-Transfer-on-Legacy-Boot-ROMs.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Terminal-Signature-Fossilization-for-Post-Quantum-Root-of-Trust-Transf.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Terminal-Signature-Fossilization-for-Post-Quantum-Root-of-Trust-Tran.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/rIWLQg0y2r_hADJMcWMe8p-cuMzTEurfdbCGO0cQwms)
- [View Implementation Guide on Arweave](https://arweave.net/gl0pALg2kyJsXR-Z3Ne6UGa6KhKUe8ueGVz0At9s3L0)

**Suggested Citation:**
> Unpatentable.org (2026). *Terminal-Signature Fossilization for Post-Quantum Root-of-Trust Transfer on Legacy Boot ROMs.* Defensive Publication Series.
> https://unpatentable.org/innovation/terminal-signature-fossilization-for-post-quantum-root-of-trust-transfer-on-legacy-boot-roms

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Quantum-Safe Security",
  "published": "2026-12-08",
  "arweave_main_tx": "rIWLQg0y2r_hADJMcWMe8p-cuMzTEurfdbCGO0cQwms",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "gl0pALg2kyJsXR-Z3Ne6UGa6KhKUe8ueGVz0At9s3L0",
  "value_unlocked": "$96B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
