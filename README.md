# Paired-Pulse Magnetic Switching Station That Finds, Weighs and Demagnetises Magnets in Scrap

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Circular Economy Systems](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=circular-economy-systems)

---

### Why We Invented This Technology
Docket: open problem #12271 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Magnets hidden in scrap are hard to detect because steel housings screen them and alternating rotor poles cancel. This open disclosure forces every magnet to reveal itself. An unopened component receives one reversing field pulse, then two identical pulses of the opposite polarity. Steel, copper and aluminium respond almost identically to both; only hard magnets switch during the first and stay silent during the second. Subtraction leaves the switched magnet moment, sorted by coercivity and convertible to grams of NdFeB. The same coil then rings down and demagnetises the part. Repeating the measurement on extracted magnets and residue closes a mass balance, allowing unattended, lights-out extraction across vehicles, turbines, electronics and appliances.

## Background & Prior Work
A 2025 study, [Sorting rare earth magnets motors for recycling without opening the motors](https://www.nature.com/articles/s41598-025-94667-x), feels for shaft cogging, then applies a power-density cutoff. It reports about 78% accuracy for separating rare earth from ferrite types. [US 11250980](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11250980) punches out hard-drive magnets and demagnetises them by induction heating. The [Magnet Recycling family](https://patents.google.com/patent/EP2646584A1) uses hydrogen decrepitation and notes that magnetic sensing cannot distinguish NdFeB from other magnet types in mixed scrap.

Pulsed-field magnetometers already [characterise finished magnets](https://www.sciencedirect.com/science/article/abs/pii/S0304885301012471). Their f/2f method compares pulses of *different* duration to remove eddy-current error. This concept instead uses *identical* pulses with different magnetic histories, so that subtraction removes the scrap and keeps the magnet.

## Competitive Landscape & Strategic Edge
Veolia's Triade Electronique combines automated sorting with manual dismantling. Hydrogen-processing developers begin once magnet-bearing parts have been identified. X-ray transmission shows shape and density, XRF reads only surfaces, and passive magnetometers miss balanced rotors and already-demagnetised magnets. The shared blind spot is treating magnetism as something to observe passively and demagnetisation as a later chore. Here one capacitor bank and one coil perform detection, classification, weighing and demagnetisation. The strategic edge is a gram-level NdFeB estimate *before* opening, which lets the plant spend extraction effort only where value exists and audit its own losses afterwards. No product database, legible label or intact shaft is required.

## Core Concept
**Measurement principle.** The method adapts the ferroelectric PUND (positive-up, negative-down) test to magnets inside scrap. Each component is clamped in a non-conductive cradle within a pulsed solenoid and receives four pulses:

1. **Set (−B):** aligns every reachable magnet to negative polarity, whatever its original pole pattern.
2. **P (+B):** switches those magnets to positive.
3. **U1 (+B):** same pulse, but nothing is left to switch.
4. **U2 (+B):** repeats U1 to measure drift.

A compensated pickup coil records induced moment *m* against measured field *B*. The drift-corrected switching signal, integrated from gate field B_g to peak, is:

ΔS = ∫[(dm_P − dm_U1) − (dm_U1 − dm_U2)]

Eddy currents, induced steel magnetisation and coil background are common to all three positive pulses and cancel. Linear heating drift cancels to first order. Linguists use the same logic in minimal-pair testing, where two utterances differ in exactly one feature; here that feature is magnetic history.

**Seeing through steel.** A thin cylindrical housing saturates near B ≈ 2tB_s/D. For 2 mm steel at 100 mm diameter this is about 0.08 T, above which the housing is nearly transparent to field changes. Integration therefore starts at B_g = 0.15 T, which also excludes most soft-steel remanence. Balanced rotors, whose initial dipole is near zero, become visible because the set pulse aligns all poles along one axis. Heat-demagnetised magnets are found for the same reason.

**Classification and weighing.** The derivative dΔS/dB forms a coercivity spectrum. Ferrite typically switches around 0.25–0.45 T and sintered NdFeB at about 1.1 T or higher, before geometry correction. NdFeB mass follows from the high-coercivity part of ΔS:

M = ρμ₀ΔS / (2B_r c)

Here ρ ≈ 7,500 kg/m³, B_r ≈ 1.2 T and c is the mean |cos θ| between easy axes and field (2/π for evenly distributed radial poles). One A·m² of aligned moment therefore represents about 7.9 g of NdFeB. Interior-magnet rotors need a factor calibrated on reference rotors because their laminations redistribute flux. The cradle rotates 90° for a second reading, reducing orientation error. NdFeB and SmCo can overlap; a repeat at 120 °C separates them because NdFeB coercivity falls much faster, or XRF checks the exposed magnet.

**Reference coil design (calculated).**

| Parameter | Standard cell | Hot rotor cell |
|---|---|---|
| Clear bore | 250 mm | 400 mm |
| Screening / maximum field | 1.8 / 3.0 T | 2.0 T maximum |
| Item temperature | Ambient | 120–150 °C |
| Typical input | Phones, drives, pumps, small motors | EV, hub and washer rotors |

The standard coil has about 100 turns, 1.5 mH and 18 mΩ, driven by a 27 mF, 3 kV bank at roughly 12 kA for 3 T. Half-period is 20 ms, slow enough to penetrate typical housings. An H-bridge of thyristors sets the polarity of each half-cycle, so most energy returns to the bank between pulses. Pickup coils are segmented into 8 angular × 4 axial zones, sampled at ≥100 kS/s with ≥18 bits. The target floor is 1 g NdFeB per kg of steel, requiring pulse-to-pulse repeatability near 3 × 10⁻⁴ of the steel signal.

**Control rule.** Screening begins at 1.8 T. If the top 10% of the field range contributes more than 5% of ΔS, switching is incomplete, so peak field rises 25%, up to 3.0 T. If ΔS remains below threshold on both axes, the item leaves as magnet-free. Otherwise the bridge permits free oscillation. The coil's Q of about 13 gives an 11% amplitude drop per half-cycle, so the field falls from 3 T to 10 mT in about 47 half-cycles, or 0.95 s. This alternating decay demagnetises magnets whose coercivity is exceeded along the axis; it is repeated after rotation. Acceptance requires a residual dipole below 2% of the switched moment. Failures go to the hot cell.

**Dark extraction loop.** An automated store buffers cradles so that all cells run without operators or lighting. After depollution, battery removal and coarse breaking, robots load candidate parts. Moment maps, with a target accuracy of ±15 mm, select one of three routes:

- **EV and bike rotors:** remove end plates or sleeves, heat to 180–250 °C to weaken adhesive, then push magnets out axially with a multi-pin ram or shear them from the rim.
- **Appliance and small motors:** crack the housing, press out the rotor, then crop around mapped magnets.
- **Phones, drives and speakers:** punch at mapped coordinates.

Because parts no longer cling, conventional grippers and chutes work. Brittle NdFeB is separated from ductile steel by gentle crushing and screening, keeping fragments above 0.5 mm; fines are handled under nitrogen.

Product and residue are then pulsed again. A batch releases automatically only if (M_product + M_residue)/M_input lies within 0.9–1.1 and residue holds less than 10% of input NdFeB. Otherwise the residue recirculates. This *magnetic mass closure* replaces the human inspector. Each identity, spectrum and mass is written to a traceability record.

**Unfamiliar products.** Fingerprints are treated as vocabulary. The Good–Turing estimate from linguistics, P_new ≈ n₁/N, uses the number of types seen once (n₁) among N items to predict how often an unknown design will arrive, and so sizes the exception buffer.

**Turbines.** Multi-tonne generators do not fit a bore. A gantry carries a flat coil of about 100 mm radius to each pole at a dismantling depot. Local induction heating to 120–150 °C lowers coercivity, then the same four-pulse sequence and ring-down operate at up to 2 T at the magnet. The coil is mechanically strapped against repulsion, estimated at tens of kilonewtons. Each verified pole module can then be unbolted or sheared off safely.

## Physics & Logical Feasibility
Field energy at 3 T is 3.6 MJ/m³. A 250 mm × 300 mm bore volume holds about 53 kJ, or roughly 105 kJ including fringe field, consistent with the 120 kJ bank. Coil loss is about 24 kJ per 3 T pulse, raising its roughly 104 kg of copper by about 0.6 K. A full two-axis 3 T sequence consumes roughly 450 kJ (0.125 kWh) before auxiliaries. At 5 kg per cradle, that is about 25 kWh/t.

Steel off-centre in a pulsed field experiences large forces, potentially around 2 kN/kg at 100 mm offset. Loads must be centred and clamped by a granular-jamming cradle rated at 10 kN. Demagnetisation needs peak field above μ₀H_ci/cos θ; high-coercivity automotive grades therefore use heat. Two axes cannot guarantee reaching every out-of-plane magnet, so the residual check is essential.

## Implementation Readiness & Key Constraints
Capacitor magnetisers, pulsed magnetometry, robotic cells and automated storage are established industrially, but the integrated method is untested, at an estimated TRL 3. It should not be presented as TRL 6 until a pilot has run. A practical estimated roadmap is:

- **Months 0–6:** single bench coil; blind tests on motors with known magnets.
- **Months 6–14:** standard and hot cells; clamping and repeatability validation.
- **Months 14–24:** unattended pilot on four streams, including a turbine-pole rig.

Estimated development cost is $9–14 million, below the $50 million ceiling. The critical dependency is repeatability; if item movement dominates the error, the detection floor rises. The stated funding deadline of 16 December 2026 has passed, so a later call or direct partnership is needed.

## Utility & Purpose
The station addresses the point where magnets disappear: before shredding, when they are still concentrated in recognisable components but nobody knows which ones. Recyclers gain a yes/no answer, magnet class, estimated mass, approximate position and a demagnetised part from one station. Beneficiaries include WEEE plants, vehicle dismantlers, turbine decommissioners, magnet recyclers and communities affected by mining. Immediate uses are sorting washing-machine and pump motors by magnet type, screening mixed electronics trays, and making EV rotors safe to open. Workers avoid pinch injuries and repetitive dismantling, although depollution, turbine lifting and equipment maintenance still require people.

## Potential Applications & Impact
As a capacity illustration, 80,000 t/year over 8,000 hours is 10 t/h. If 20% becomes candidate components (an assumption), the station receives 2 t/h, or 400 cradles hourly at 5 kg each. At 10 s per cradle and 80% uptime, two standard-size cells would suffice, with hot and turbine cells added according to mix.

Beyond recycling, paired pulses could audit shredder residue, verify magnet content in second-hand motors, or check that exported scrap is correctly declared. Measured grams per item would give policymakers actual recovery rates rather than estimates based on product sales. Over time, open fingerprint libraries could encourage manufacturers to design rotors that demagnetise and release easily. The wider principle, using history-dependent subtraction to find one switchable material inside a complex object, may also help non-destructive testing.

## Market/Adoption Feasibility (If Applicable)
A production standard cell might cost $1–2 million (estimate), excluding robotics. At $0.12/kWh, 25 kWh/t costs about $3 per tonne, so capital, capacitor replacement and extraction labour savings dominate the economics rather than electricity. Two busy cells could each deliver over ten million pulses yearly, making derated, replaceable film-capacitor modules essential. Adoption can be staged: install one screening cell beside an existing manual line, prove yield, then automate extraction. The strongest commercial lever is payment by verified NdFeB mass. The main barriers are volatile magnet prices, inconsistent feed and limited regional capacity to process recovered material into new magnets.

## Risk & Counterarguments
Small magnets beside heavy steel may fall below the detection floor; such trays need lighter loading or prior steel removal. Thick aluminium parts delay switching signals and blur coercivity peaks, though the full integral remains useful. Bonded NdFeB can switch at lower fields than sintered grades and overlap other classes. Missed lithium cells could ignite, so upstream X-ray interlocks and fire-rated enclosures are mandatory. High voltage, noise and stray fields require shielding, interlocks and pacemaker exclusion zones. Heated adhesives need fume treatment. A sceptic may argue that simple shredding is cheaper; that holds for magnet-poor items, which is why screening precedes extraction. Data-bearing devices need secure destruction and auditable custody.

## Open Questions & Future Research Directions
Key questions are how repeatable steel response remains in loose, dirty components; how accurately interior-magnet rotors can be weighed without type-specific calibration; and whether three-axis coils justify their cost. Researchers should map apparent coercivity across ferrite, bonded NdFeB, sintered NdFeB and SmCo inside real housings. Tests should also establish whether spectra predict dysprosium-rich grades well enough for grade-specific sorting. An optional embodiment would omit clamping and pulse items in free fall for greater throughput. It risks projectile motion and motion-corrupted subtraction, so it should be attempted only in a contained research rig, not as the pilot design.

## Novelty Threshold Justification
**Medium Novelty**, as a substantial cross-domain synthesis. The closest measurement art is [f/2f pulsed magnetometry](https://www.sciencedirect.com/science/article/abs/pii/S0304885301012471); the closest application art is [unopened-motor sorting](https://www.nature.com/articles/s41598-025-94667-x). Neither, in the excerpts reviewed, discloses the central combination: presetting unknown magnets in intact scrap; subtracting identical same-polarity pulses with housing-saturation gating; converting irreversible switching into NdFeB mass; demagnetising with the same circuit; and controlling unattended extraction by before-and-after magnetic mass closure. The step is non-obvious because recyclers normally avoid magnetising scrap, whereas here deliberate remagnetisation makes cancelled or dead magnets measurable. Three searches cannot establish absolute novelty, and a professional search remains advisable.

## References & Prior Art Checks
- [Unopened-motor sorting, *Scientific Reports*, 2025](https://www.nature.com/articles/s41598-025-94667-x)
- [US 11250980](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11250980)
- [EP2646584A1](https://patents.google.com/patent/EP2646584A1)
- [Pulsed field magnetometer for magnet quality control](https://www.sciencedirect.com/science/article/abs/pii/S0304885301012471)
- [Hirst pulsed-field magnetometry](https://hirst-magnetics.com/pulse-field-magnetometry/)
- PUND testing and Good–Turing estimation: model recall.

**Prior art searched** (result excerpts reviewed, not full texts):
1. "patent detecting NdFeB permanent magnets inside waste motors by applying pulsed magnetic field, pickup coil, coercivity identification, demagnetization, automated recycling sorting" — used EP2646584A1.
2. "pulsed field magnetometer two identical pulses subtraction irreversible magnetization switching permanent magnet eddy current correction "PUND" OR "second pulse" NdFeB coercivity" — used the ScienceDirect and Hirst results.
3. "rare earth magnet motor discrimination device patent detection coil magnetize scrap compressor motor hard disk identify rare earth magnet without disassembly ferrite distinguish demagnetize 希土類磁石 判別 パルス磁場 検出コイル" — used the *Scientific Reports* paper and US 11250980.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/paired-pulse-magnetic-switching-station-that-finds-weighs-and-demagnetises-magnets-in-scrap)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-paired-pulse-magnetic-switching-station-that-finds-weighs-and-demagnetises-magnets-in-scrap)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-paired-pulse-magnetic-switching-station-that-finds-weighs-and-demagnetises-magnets-in-scrap)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Paired-Pulse-Magnetic-Switching-Station-That-Finds-Weighs-and-Demagnetises-Magnets-in-Scrap.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Paired-Pulse-Magnetic-Switching-Station-That-Finds-Weighs-and-Demagnet.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Paired-Pulse-Magnetic-Switching-Station-That-Finds-Weighs-and-Demagn.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/S8x-pgRU9feu6E2ngB0MA0yvFcm5gDgxNJWjUbm9LTM)
- [View Implementation Guide on Arweave](https://arweave.net/aZNZcpjAuWOkGTM5gC4ltsHBxbCLH5wObZ5C6tjldJ8)

**Suggested Citation:**
> Unpatentable.org (2026). *Paired-Pulse Magnetic Switching Station That Finds, Weighs and Demagnetises Magnets in Scrap.* Defensive Publication Series.
> https://unpatentable.org/innovation/paired-pulse-magnetic-switching-station-that-finds-weighs-and-demagnetises-magnets-in-scrap

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Circular Economy Systems",
  "published": "2026-12-22",
  "arweave_main_tx": "S8x-pgRU9feu6E2ngB0MA0yvFcm5gDgxNJWjUbm9LTM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "aZNZcpjAuWOkGTM5gC4ltsHBxbCLH5wObZ5C6tjldJ8",
  "value_unlocked": "$0.65B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
