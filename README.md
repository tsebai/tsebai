# Takwa Sebai

**Network OSS & Platform Engineering Manager (Paris) · Founder & CEO of [HiCellTek](https://hicelltek.com/)**  
15+ years across mobile network operators (~43,000 managed network elements, Kubernetes, Cisco NSO, ZTP), live 5G Standalone (SA) + IMS radio lab under ARCEP spectrum authorizations, and UE-side 3GPP 2G/3G/4G/5G field diagnostics.

---

## Open-Source Wireshark 4.x & 3GPP Protocol Engineering Repositories

- **[wireshark-5g-nr-lte-profile](https://github.com/tsebai/wireshark-5g-nr-lte-profile)** (MIT): Zero-plugin Wireshark 4.x 5G NR (SA / NSA EN-DC) & 4G LTE coloring profile, 7 one-click RRC/NAS/SIP filter buttons, and real `DLT 252 / exported_pdu` `.pcapng` traces.
- **[hicelltek-5g-lte-wireshark-traces](https://github.com/tsebai/hicelltek-5g-lte-wireshark-traces)**: Reference 3GPP Release 18 RRC/NAS `.pcapng` captures, display-filter reference, and 2026 rooted Qualcomm Snapdragon handset matrix.
- **[hicelltek-3gpp-decoder](https://github.com/tsebai/hicelltek-3gpp-decoder)**: Online & REST API 3GPP RRC, NAS, and `UECapabilityInformation` hex decoder (GSM, UMTS, LTE, NB-IoT, 5G NR up to Release 19) -> **[Live Decoder](https://hicelltek.com/en/decoder/)**.
- **[nr-prb-interference-visualizer](https://github.com/tsebai/nr-prb-interference-visualizer)** (MIT): Browser-local 4G LTE & 5G NR PRB interference heatmap (25 to 273 PRBs) -> **[Live App](https://hicelltek.com/tools/nr-prb-interference-visualizer/)**.
- **[3gpp-ran-calculators](https://github.com/tsebai/3gpp-ran-calculators)**: Deterministic 3GPP RAN engineering formulas (PA/PB RS EPRE, PCI Mod 3/4/30, 5G NSA TR 38.913 latency budget, RRC/NAS timers).
- **[hicelltek-tac-python](https://github.com/tsebai/hicelltek-tac-python)**: Thin Python client for the HiCellTek IMEI & TAC Radio Capabilities API (4G/5G bands, CA combos, VoLTE/112 readiness, 2G/3G sunset fleet audits).

---

## 9 Free Browser-Local 3GPP 4G/5G Engineering Simulators (Zero Upload, Zero Login)

All calculators below execute 100% locally in your browser:

1. **[Ericsson vs Nokia vs Huawei Event A3 Offset & Hysteresis Scaling Auditor](https://takwasebai.com/en/ericsson-nokia-huawei-event-a3-offset-scaling/)** (0.1 dB vs 0.5 dB multi-vendor unit conversion & anti-ping-pong check · EN / FR)
2. **[5G NR & 4G LTE RRC/NAS Timers Lookup](https://takwasebai.com/en/calculators/5g-lte-rrc-timers-lookup/)** (T300 to T3517, N310 to N313 · TS 38.331 / TS 24.501)
3. **[5G NR Low-Throughput & RLF Triage Matrix](https://takwasebai.com/en/calculators/5g-nr-triage-decision-matrix/)** (RF efficiency vs scheduler PRBs vs transport vs policy)
4. **[5G Handover Evidence Gate](https://takwasebai.com/en/calculators/5g-handover-evidence-gate/)** (RRC vs Xn/N2 vs UPF GTP-U isolation)
5. **[5G NSA End-to-End Latency Budget Simulator](https://takwasebai.com/en/calculators/5g-nsa-end-to-end-latency-budget/)** (TR 38.913 4 ms radio vs TDD, HARQ, X2-U, EPC P-GW, server · EN / FR / ES / AR)
6. **[LTE PRB Congestion & PA/PB Impact Simulator](https://takwasebai.com/en/calculators/lte-prb-congestion-pa-pb-simulator/)** (TS 36.213 RS EPRE coverage vs PDSCH Type B trade-off · EN / FR / ES / AR)
7. **[LTE & 5G NR PCI Mod 3 / Mod 4 / Mod 30 Auditor](https://takwasebai.com/en/calculators/lte-5g-pci-mod3-mod4-mod30-auditor/)** (Exact collision, two-hop confusion, Mod3/4/30 · EN / FR / ES / AR)
8. **[4G/5G Link Budget Assumption Audit Checker](https://takwasebai.com/en/calculators/5g-link-budget-review-checker/)** (EPRE vs Total Tx, occupied PRBs, DL/UL MAPL)
9. **[16-Gate RAN & OSS Go/No-Go Readiness Scorer](https://takwasebai.com/en/calculators/ran-oss-go-nogo-readiness-scorer/)** (3GPP evidence, rollback, SA3/NIS2 release governance)

---

## Field Suites, Multi-Vendor RAN Audit Kits & Writing

- **HiCellTek Native Android 2G/3G/4G/5G Diagnostic Suite & Turnkey 6-Phone Fleet Kits**: [hicelltek.com](https://hicelltek.com/en/) · [Google Play (`HiCellTek: 5G Signal & Layer 3`)](https://play.google.com/store/apps/details?id=com.hicelltek.monitor)
- **3GPP A4 Cheat-Sheets & Multi-Vendor RAN Audit Kits (Ericsson, Huawei, Nokia)**: [takwasebai.com/en/](https://takwasebai.com/en/) · [takwasebai.com](https://takwasebai.com/) (FR)
- **Executive Engineering Profile**: [takwasebai.com/en/executive-profile/](https://takwasebai.com/en/executive-profile/) (EN) · [takwasebai.com/profil-direction/](https://takwasebai.com/profil-direction/) (FR)
- **Signal Hunters Field Report (Biweekly 3GPP Trace Autopsies)**: [Substack](https://takwasebaihicelltek.substack.com/) · [LinkedIn](https://www.linkedin.com/in/takwa-sebai-hicelltek/)
