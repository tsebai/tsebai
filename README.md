# Takwa Sebai

<p align="left">
  <a href="https://takwasebai.com/en/"><img alt="3GPP & RAN Library: takwasebai.com" src="https://img.shields.io/badge/3GPP_%26_RAN_Library-takwasebai.com-9A3412?style=for-the-badge"></a>
  <a href="https://hicelltek.com/en/"><img alt="HiCellTek Suite: hicelltek.com" src="https://img.shields.io/badge/HiCellTek_2G--5G_Suite-hicelltek.com-00838F?style=for-the-badge"></a>
  <a href="https://hicelltek.com/en/decoder/"><img alt="Online Rel-19 RRC/NAS Decoder" src="https://img.shields.io/badge/Rel--19_ASN.1_Decoder-Live_Web-15803D?style=for-the-badge"></a>
  <a href="https://x.com/TakwaSebai"><img alt="X: @TakwaSebai" src="https://img.shields.io/badge/%40TakwaSebai-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://takwasebaihicelltek.substack.com/"><img alt="Substack: Signal Hunters" src="https://img.shields.io/badge/Signal_Hunters-Substack-FF6719?style=for-the-badge&logo=substack&logoColor=white"></a>
</p>

**Engineering Manager (Network OSS & Platforms, Paris) · Founder & CEO of [HiCellTek](https://hicelltek.com/en/)**  
~15 years across mobile network operators (~43,000 managed network elements, Kubernetes, Cisco NSO, ZTP, Nokia AirScale / MantaRay SON), domestic **5G Standalone (SA) + IMS radio validation bench** under ARCEP experimental spectrum authorizations (`n77` & `B38`), and **UE-side 3GPP 2G/3G/4G/5G field diagnostics**.

---

## Live France 5G NR (`n78` / `n1` / `n28`) & 2G Sunset Open-Data Observatory

[![France 5G NR & 2G Sunset Observatory](https://raw.githubusercontent.com/tsebai/france-5g-anfr-observatory/main/assets/france-5g-anfr-observatory-chart.png)](https://github.com/tsebai/france-5g-anfr-observatory)

---

## Open-Source 3GPP, Wireshark 4.x & Telecom Observatory Repositories

| Repository | Scope & Live Engineering Bridge |
| :--- | :--- |
| **[france-5g-anfr-observatory](https://github.com/tsebai/france-5g-anfr-observatory)** | Weekly automated French 5G NR (`3.5 GHz` vs `2100 MHz` vs `700 MHz`) & 2G Sunset tracker from official ANFR Open Data -> **[Spectrum Lookup](https://hicelltek.com/en/spectrum-lookup/)** |
| **[hicelltek-3gpp-decoder](https://github.com/tsebai/hicelltek-3gpp-decoder)** | Online & REST API 3GPP Rel-19 RRC, NAS & `UECapabilityInformation` hex decoder (2G/3G/4G/5G NR, 140 interfaces) -> **[Live Rel-19 Decoder](https://hicelltek.com/en/decoder/)** · **[UE Capability Decoder](https://hicelltek.com/en/ue-capability-decoder/)** |
| **[hicelltek-5g-lte-wireshark-traces](https://github.com/tsebai/hicelltek-5g-lte-wireshark-traces)** | Reference 3GPP Release 18 5G SA/NSA & VoLTE/VoNR `.pcapng` captures (`DLT 252`), Wireshark 4.x display-filter cheatsheet & multi-chipset compatibility matrix |
| **[wireshark-5g-nr-lte-profile](https://github.com/tsebai/wireshark-5g-nr-lte-profile)** | Zero-plugin Wireshark 4.x 5G NR & 4G LTE coloring rules and 1-click RRC / NAS / SIP toolbar filter buttons |
| **[nr-prb-interference-visualizer](https://github.com/tsebai/nr-prb-interference-visualizer)** | Browser-local 4G LTE & 5G NR PRB interference heatmap (`25 to 273 PRBs`) -> **[Live Visualizer](https://hicelltek.com/tools/nr-prb-interference-visualizer/)** |
| **[hicelltek-tac-python](https://github.com/tsebai/hicelltek-tac-python)** | Official Python client for the HiCellTek IMEI & TAC Radio Capabilities REST API (4G/5G bands, VoLTE/VoNR/112 & 2G/3G sunset fleet audits) -> **[Live TAC Lookup](https://hicelltek.com/en/tac-lookup/)** |
| **[3gpp-ran-calculators](https://github.com/tsebai/3gpp-ran-calculators)** | Foundational 3GPP RAN formulas (`TS 36.213` PA/PB RS EPRE, PCI Mod 3/4/30, `TR 38.913` latency budget, RRC/NAS timers) |

---

## 10 Free Browser-Local 3GPP 4G/5G Engineering Simulators (Zero Upload, Zero Login)

1. **[5G NR Massive MIMO 64T64R, CSI-RS, SRS & 65ms MAC BFR Calculator](https://takwasebai.com/en/calculators/5g-massive-mimo-beamforming-csi-rs-bfr-calculator/)** (`TS 38.214` / `TS 38.321 §5.17` vs `1.48s T310` RLF · [FR](https://takwasebai.com/calculateur-5g-massive-mimo-beamforming-csi-rs-bfr/))
2. **[Ericsson vs Nokia vs Huawei Event A3 Offset & Hysteresis Scaling Converter](https://takwasebai.com/en/ericsson-nokia-huawei-event-a3-offset-scaling/)** (`0.1 dB` vs `0.5 dB` internal step verification · [FR](https://takwasebai.com/echelle-event-a3-ericsson-nokia-huawei/))
3. **[5G NR & 4G LTE RRC/NAS Timers Lookup](https://takwasebai.com/en/calculators/5g-lte-rrc-timers-lookup/)** (`T300` to `T3517`, `N310` to `N313` · `TS 38.331` / `TS 24.501`)
4. **[5G NR Low-Throughput & RLF Triage Matrix](https://takwasebai.com/en/calculators/5g-nr-triage-decision-matrix/)** (RF SINR vs scheduler PRBs vs transport vs policy)
5. **[5G Handover Evidence Gate](https://takwasebai.com/en/calculators/5g-handover-evidence-gate/)** (RRC air-interface vs Xn/N2 vs UPF GTP-U isolation)
6. **[5G NSA End-to-End Latency Budget Simulator](https://takwasebai.com/en/calculators/5g-nsa-end-to-end-latency-budget/)** (`TR 38.913` radio vs TDD alignment, HARQ, X2-U & core)
7. **[LTE PRB Congestion & PA/PB Impact Simulator](https://takwasebai.com/en/calculators/lte-prb-congestion-pa-pb-simulator/)** (`TS 36.213` RS EPRE coverage vs PDSCH Type B power)
8. **[LTE & 5G NR PCI Mod 3 / Mod 4 / Mod 30 Auditor](https://takwasebai.com/en/calculators/lte-5g-pci-mod3-mod4-mod30-auditor/)** (Collision, two-hop confusion & CRS/DMRS shift audit)
9. **[4G/5G Link Budget Assumption Audit Checker](https://takwasebai.com/en/calculators/5g-link-budget-review-checker/)** (EPRE vs Total Tx, occupied PRBs & DL/UL MAPL)
10. **[16-Gate RAN & OSS Go/No-Go Readiness Scorer](https://takwasebai.com/en/calculators/ran-oss-go-nogo-readiness-scorer/)** (3GPP field evidence, rollback & `SA3/NIS2` governance)

---

## Commercial Suites, Multi-Vendor RAN Audit Kits & Field Publications

- **HiCellTek Android 2G/3G/4G/5G Suite & 6-Phone Bluetooth `3x2` Controller**:
  - **[HiCellTek: 5G Signal & Layer 3 on Google Play](https://play.google.com/store/apps/details?id=com.hicelltek.monitor)**: Free unlimited **Universal Non-Root Mode** on any Android smartphone + **Multi-Chipset Expert Root Mode** (live Layer 3 RRC/NAS/IMS SIP, L1/L2 `1024QAM`/`BWP`/`MIMO`, hardware PCI Lock, `.pcapng` export).
  - **[HiCellTek B2B Pro Field, Turnkey Fleet Kits & HiCellTek Analyzer](https://hicelltek.com/en/pricing/)**: Synchronized 1-to-6 UE benchmarking and cryptographically signed `.hlog` field evidence.
- **Takwa Sebai 3GPP & Multi-Vendor RAN Engineering Library (Ericsson, Huawei, Nokia)**:
  - **[All-Access Complete 3GPP & Multi-Vendor RAN Library (All 29 Kits & Packs)](https://takwasebai.com/en/pricing/)** ([FR](https://takwasebai.com/tarifs/))
  - **[5G NR Massive MIMO 64T64R, CSI-RS, SRS & MAC BFR Audit Kit](https://takwasebai.com/en/5g-nr-massive-mimo-64t64r-csi-rs-srs-bfr-audit-kit/)** · **[5G-Advanced RAN Field Mastery Pack](https://takwasebai.com/en/5g-advanced-ran-field-mastery-pack/)** · **[Senior 5G RAN & RF Career Prep Bundle](https://takwasebai.com/en/senior-5g-ran-rf-career-prep-bundle/)**
- **Executive Profile & Field Writing**:
  - **[Executive Engineering Profile (EN)](https://takwasebai.com/en/executive-profile/)** · **[Profil Direction Technique (FR)](https://takwasebai.com/profil-direction/)**
  - **[Signal Hunters Field Report on Substack](https://takwasebaihicelltek.substack.com/)** · **[LinkedIn](https://www.linkedin.com/in/takwa-sebai-hicelltek/)**
