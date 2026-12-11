<div align="center">

# 🛡️ Aegis-Sea

### Resilient Cyber-Physical Threat Intelligence and Automated Pre-emptive Failover for Subsea Optical Fiber Infrastructure

[![Status: Capstone Complete](https://img.shields.io/badge/Status-Capstone%20Complete-16A34A)](#-project-roadmap--milestones)
[![Capstone Paper (PDF)](https://img.shields.io/badge/Capstone%20Paper-Read%20PDF-1D4ED8)](PAPERS/Aegis_Sea_Capstone_Paper.pdf)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Node.js 24 LTS](https://img.shields.io/badge/Node.js-24%20LTS-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![CesiumJS](https://img.shields.io/badge/CesiumJS-3D%20Globe-68A063?logo=cesium&logoColor=white)](https://cesium.com/)
[![Built On: God's Eye View](https://img.shields.io/badge/Built%20On-God's%20Eye%20View-F97316)](https://github.com/bilawalsidhu/gods-eye-view)

**Defending the physical backbone of the global internet when surveillance telemetry itself cannot be trusted.**

*Fordham University · Department of Computer and Information Sciences*  
*CISC 6090: Capstone in Cybersecurity (Fall 2026)*

**Author:** Rayed Jawad · [rjawad1@fordham.edu](mailto:rjawad1@fordham.edu)  
**Faculty Advisor:** Dr. Juntao Chen  
**Course Instructor:** Dr. Thaier Hayajneh  
**Upstream Foundation:** [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) by [Bilawal Sidhu](https://github.com/bilawalsidhu)

[Read Full Paper Inline](#-capstone-research-paper) · [Open PDF Viewer](PAPERS/Aegis_Sea_Capstone_Paper.pdf) · [Results & Benchmarks](#-results--benchmarks) · [Roadmap (Complete)](#-project-roadmap--milestones) · [Quick Start](#-quick-start--local-setup)

<br />

<img src="presentation_assets/live_globe_cables.png" alt="Aegis-Sea 3D Geospatial Operator Console" width="900" />

</div>

---

## 📄 Capstone Research Paper

> **Full Paper:** [Open `PAPERS/Aegis_Sea_Capstone_Paper.pdf` in GitHub's Interactive PDF Viewer](PAPERS/Aegis_Sea_Capstone_Paper.pdf) *(10 pages, IEEE format)*  
> *Note: GitHub strips `<iframe>` and `<embed>` tags in Markdown files, so Page 1 is embedded directly below and Pages 2–10 expand inline right on this page for immediate reading.*

<div align="center">
  <a href="PAPERS/Aegis_Sea_Capstone_Paper.pdf">
    <img src="docs/media/paper/page-01.png" alt="Aegis-Sea Capstone Paper - Page 1" width="760" />
  </a>
</div>

<details>
<summary><b>📖 Click to Read Full 10-Page IEEE Paper Inline (Pages 2–10)</b></summary>

<div align="center">
  <br />
  <img src="docs/media/paper/page-02.png" alt="Aegis-Sea Capstone Paper - Page 2" width="760" /><br /><br />
  <img src="docs/media/paper/page-03.png" alt="Aegis-Sea Capstone Paper - Page 3" width="760" /><br /><br />
  <img src="docs/media/paper/page-04.png" alt="Aegis-Sea Capstone Paper - Page 4" width="760" /><br /><br />
  <img src="docs/media/paper/page-05.png" alt="Aegis-Sea Capstone Paper - Page 5" width="760" /><br /><br />
  <img src="docs/media/paper/page-06.png" alt="Aegis-Sea Capstone Paper - Page 6" width="760" /><br /><br />
  <img src="docs/media/paper/page-07.png" alt="Aegis-Sea Capstone Paper - Page 7" width="760" /><br /><br />
  <img src="docs/media/paper/page-08.png" alt="Aegis-Sea Capstone Paper - Page 8" width="760" /><br /><br />
  <img src="docs/media/paper/page-09.png" alt="Aegis-Sea Capstone Paper - Page 9" width="760" /><br /><br />
  <img src="docs/media/paper/page-10.png" alt="Aegis-Sea Capstone Paper - Page 10" width="760" />
</div>

</details>

---

## 🌊 Overview

Roughly **97–99% of all intercontinental internet traffic** and more than **$10 trillion in daily financial transactions** travel through an underwater mesh of optical fiber cables resting on the ocean floor across more than 1.4 million kilometers. Despite their global criticality, these cables are often no wider than a garden hose and lie largely exposed in shallow straits such as the Baltic Sea, Red Sea, and English Channel.

Recent gray-zone incidents in the Baltic Sea, such as the *Newnew Polar Bear* (October 2023) and *Yi Peng 3* (November 2024) anchor-dragging cuts, demonstrated how commercial vessels can drag heavy anchors for over 100 nautical miles and sever multiple international communication conduits before coastal states can intervene.

### The Cyber-Physical Gap
- **Military and coast guard consoles** (such as SeaVision) focus on physical domain security and do not connect to civilian telecom cables or internet routing hardware.
- **Telecom network operation centers (NOCs)** react only after a cable snaps and optical loss-of-light alarms fire, leaving BGP convergence to drop over 120 GB of live traffic during a multi-second blackout.
- **Commercial ship trackers** blindly trust unencrypted **Automatic Identification System (AIS)** radio broadcasts. Using a $300 Software-Defined Radio (SDR), an attacker can inject fake "ghost ships" over subsea cables to trick naive automated defenses into shifting healthy traffic onto congested backup links (**Failover Denial of Service**).

**Aegis-Sea** bridges ocean surveillance telemetry and automated BGP protection by indexing all 712 global submarine cables, filtering physically impossible or spoofed radio tracks through Zero-Trust kinematic checks, scoring vessel risk across six behavioral dimensions, and holding network failover on unverified ghost decoys while draining confirmed physical cuts before fiber severance.

---

## 🎯 Attacker Model & Threat Vectors

Aegis-Sea models an adversary capable of both physical seabed sabotage and RF/telemetry manipulation:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        ADVERSARY CAPABILITY MODEL                      │
│                                                                        │
│   [ Physical Attack Vectors ]          [ Cyber / Telemetry Vectors ]   │
│   • V1: Slow anchor drag (1–3.5 kn)    • V3: SDR GPS teleport jumps    │
│   • V2: Transponder blackout (dark)    • V4: Phantom ghost ship swarms │
│                                        • V5: Regional RF jamming       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        AEGIS-SEA DEFENSE LAYER                         │
│   • 2-Tier R-tree spatial index over 712 global subsea cables          │
│   • Zero-Trust Validator (35.0 kn jump filter & offshore ghost gate)   │
│   • 6-Factor composite threat scorer [0, 100] + landing-approach gate  │
│   • Pre-emptive RFC 7999 / RFC 8326 BGP drain (held on ghost flags)    │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Slow Anchor-Drag Sabotage (V1):** Vessels decelerate from 12–24 kn transit speeds to 1.0–3.5 kn across shallow cable corridors while dragging an anchor.
2. **Transponder Blackouts / Going Dark (V2):** Vessels disable GPS/AIS transmitters before entering a corridor, creating sudden silence while physically continuing toward subsea lines.
3. **SDR Coordinate Jumps & Spoofing (V3):** Attackers forge AIS broadcasts over VHF so ships appear to teleport (>35 kn implied velocity) either into or away from protected zones.
4. **Phantom Ghost Ship Swarms / Failover DoS (V4):** Synthetic vessels with zero track history appear inside Cable Protection Zones at anchor-dragging speeds to trigger unnecessary BGP failovers.
5. **Regional GNSS Jamming (V5):** Electronic warfare in contested seas causes legitimate vessels to jump coordinates simultaneously, requiring systems to distinguish spoofing/jamming from physical sabotage.

---

## ⚙️ System Architecture & Workflow

### 1. Real-Time Spatial Cable Indexing (`cable_index.py`)
Aegis-Sea ingests **712 active submarine cable systems** (decomposed into 11,989 geographic segments) from TeleGeography into a 2-tier R-tree index, pruning unrelated cables in **under 0.15 ms** per contact across two watch zones:
- **Alert Horizon (9.0 NM):** Early tracking envelope with a 300-point rolling history per vessel.
- **Cable Protection Zone / CPZ (3.0 NM):** Inner restricted seabed corridor.

### 2. Zero-Trust Telemetry Validation (`scorer.py`)
Every AIS report passes physical plausibility checks before influencing network routing:
- **Kinematic Jump Filter:** Flags implied segment speeds **> 35.0 kn** (`trust_score = 0.3`) and suppresses automated failover.
- **Offshore Ghost Decoy Gate:** Flags tracks with `< 3` history samples appearing directly inside offshore CPZs (`not is_landing_approach`) at active dragging speeds (`0.5–3.5 kn`), holding automated BGP failover pending operator verification while preventing 0.0 kn docked harbor and marina false positives.

### 3. Six-Factor Composite Threat Scoring (`scorer.py`)
$$T = \min\bigl(100,\; 30\,S_{\mathrm{prox}} + 20\,S_{\mathrm{speed}} + 20\,S_{\mathrm{loiter}} + 10\,S_{\mathrm{heading}} + 15\,S_{\mathrm{anchor}} + 5\,S_{\mathrm{dark}}\bigr)$$

| Threat Tier | Score Range | Operational Behavior |
| :---: | :---: | :--- |
| 🟢 **NORMAL** | `0.0 – 44.9` | Standard transit or docked vessel; background monitoring only. |
| 🟡 **ADVISORY** | `45.0 – 64.9` | Entering 9.0 NM alert corridor or elevated speed anomaly; highlighted on 3D globe. |
| 🟠 **HIGH** | `65.0 – 79.9` | Suspicious loitering, course alignment, or blackout; SOAR alert dispatched. |
| 🔴 **CRITICAL** | `80.0 – 100.0` | Confirmed physical anchor-drag profile; triggers pre-emptive RFC 7999 / RFC 8326 BGP graceful drain if telemetry trust is verified. |

---

## 📊 Results & Benchmarks

### Comparative Detection Benchmark Across 1,200 Maritime Contacts (`benchmark.py`)

Evaluated across 600 normal cargo vessels, 150 coastal harbor tugs, 150 slow fishing boats, 100 *Yi Peng 3* style anchor draggers, 100 SDR GPS jump attacks, 50 slow drift spoof tracks, and 50 phantom ghost decoys:

| Detector Architecture | Accuracy | Precision | Recall | F1-Score | False Positive Rate (FPR) | Failover DoS Vuln. Rate | Mean Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **NaiveGeofence** | 68.8% | 21.1% | 100.0% | 0.348 | 34.0% | 100.0% | 58.2 µs |
| **KinematicML** | 62.4% | 18.1% | 100.0% | 0.307 | 41.0% | 100.0% | 0.8 µs |
| **AegisSea (Proposed)** | **94.9%** | **62.1%** | **100.0%** | **0.766** | **5.5%** | **0.0%** | **105.8 µs** |

### Cyber-Physical Network Convergence Under 100 Gbps Cable Cut (`network_sim.py`)

Simulated 65 Gbps load on a 100 Gbps subsea cable (38 ms RTT) with an 80 Gbps backup ring (78 ms RTT), dragger entry at `t = 60 s`, and physical severance at `t = 120 s`:

| Metric | Reactive Loss-of-Light (Status Quo) | Aegis-Sea Pre-emptive BGP Evacuation |
| :--- | :---: | :---: |
| **Total Outage Duration** | 24.0 s | **0.0 s** |
| **Total Data Lost** | 123.91 GB (991.3 Gb) | **0.0 GB** |
| **Peak Packet Drop Rate** | 100.0% | **0.0%** |
| **Service Availability** | 90.0% | **100.0%** |
| **Mean End-to-End RTT Latency** | 84.1 ms | **67.9 ms** |

---

## 🗺️ Project Roadmap & Milestones

Executed across the Fall 2026 academic semester (**All Phases Complete**):

```mermaid
flowchart LR
    P0["<b>Phase 0: Scaffolding</b><br/>Complete · R-tree & Lit Review"] --> P1["<b>Phase 1: Threat Engine</b><br/>Complete · Zero-Trust & Scorer"]
    P1 --> P2["<b>Phase 2: Red Team Testbed</b><br/>Complete · 3D Scenarios & BGP"]
    P2 --> P3["<b>Phase 3: Benchmarks & Paper</b><br/>Complete · 1,200 Tracks & IEEE Draft"]
    P3 --> P4["<b>Phase 4: Capstone Defense</b><br/>Complete · Presentation & Final PDF"]
```

| Phase | Time Horizon | Status | Key Focus & Technical Deliverables | Academic Milestone |
| :---: | :---: | :---: | :--- | :---: |
| **Phase 0** | **Oct 10 – Oct 17** | ✅ **Complete** | Environment setup, R-tree cable indexing (`shapely`/`rtree`), literature review | **Related Work (Oct 17)** |
| **Phase 1** | **Oct 18 – Oct 26** | ✅ **Complete** | Attacker Model, Zero-Trust Telemetry Validation, 6-factor scorer & FastAPI service | *Core Engine Verification* |
| **Phase 2** | **Oct 27 – Nov 09** | ✅ **Complete** | Adversarial **Red Team Simulation Testbed**, 3D threat halos/scrubber, BGP evacuation dispatcher | **Progress Report (Oct 31)** |
| **Phase 3** | **Nov 10 – Dec 03** | ✅ **Complete** | Benchmark **NaiveGeofence & KinematicML vs. Aegis-Sea** across 1,200 tracks; network convergence sim | **Draft Report (Dec 03)** |
| **Phase 4** | **Dec 03 – Dec 10** | ✅ **Complete** | Coastal false-positive fixes, 3D UI rail hardening (97 tests), capstone slides & final 10-page IEEE PDF | **Final Defense & Paper** |

### Phase Checklists

- **Phase 0: Scaffolding & Geospatial Indexing (`Oct 10 – Oct 17`)** ✅
  - [x] Verify local God's Eye View runtime (Node.js 24 LTS + Vite + CesiumJS) and live AISStream / TeleGeography layers.
  - [x] Initialize Python engine (`aegis-engine/`) with `shapely`, `rtree`, `fastapi`, and `pydantic`.
  - [x] Build `CableCorridorIndex` with 2-tier R-tree indexing across 712 global subsea cables.
  - [x] Compile 15+ reference academic papers (`PAPERS/`) and complete Related Work review.
- **Phase 1: Threat Scoring Core & Attacker Model (`Oct 18 – Oct 26`)** ✅
  - [x] Formalize cyber-physical attacker vectors (anchor drag, dark vessels, GPS teleport jumps, ghost decoys, regional jamming).
  - [x] Build `AISPoller` with 300-point per-vessel rolling telemetry history and kinematic jump filters.
  - [x] Implement 6-factor threat scoring (`aegis/scorer.py`) and FastAPI endpoints (`/api/threats`, `/api/evaluate`) proxied via `server/providers/aegis.js`.
- **Phase 2: Red Team Simulation Testbed & Visual Threat Layer (`Oct 27 – Nov 09`)** ✅
  - [x] Build interactive Red Team attack injectors (*Yi Peng 3* Sabotage, GPS Spoof Jump, Ghost Ship Decoy) in the 3D console.
  - [x] Integrate 3D threat halos, seabed drag trenches, floating vessel trust cards, and timeline scrubber inside the Aegis left rail panel.
  - [x] Implement `AlertDispatcher` with SOAR webhook and pre-emptive BGP RFC 7999 / RFC 8326 drain payloads (`aegis/dispatcher.py`) and submit Progress Report.
- **Phase 3: Resilient Benchmarking & Paper Authoring (`Nov 10 – Dec 03`)** ✅
  - [x] Run 1,200-trajectory benchmark (`aegis/benchmark.py`): **94.9% accuracy**, **5.5% FPR**, **0.0% Failover DoS vulnerability**.
  - [x] Model discrete-time BGP convergence (`aegis/network_sim.py`): **450 ms evacuation**, **0.0 s outage**, **123.91 GB preserved**.
  - [x] Update experimental documentation (`docs/SIMULATION_RESULTS.md`).
- **Phase 4: Hardening, Defense Presentation & Final IEEE Paper (`Dec 03 – Dec 10`)** ✅
  - [x] Eliminate coastal/marina `0.0 kn` false ghost badges (`is_landing_approach` + `0.5–3.5 kn` offshore bounds), resolve open-ocean click 404s via on-demand `POST /api/evaluate`, and unify 3D simulation entity cleanup.
  - [x] Deliver final Capstone presentation (`Aegis_Sea_Progress_Report_Rayed_Jawad.pptx`).
  - [x] Finalize and publish the 10-page IEEE Capstone Paper ([`PAPERS/Aegis_Sea_Capstone_Paper.pdf`](PAPERS/Aegis_Sea_Capstone_Paper.pdf)) with 97 passing automated tests (62 Python backend + 35 Node UI rail layout tests).

---

## 🚀 Quick Start & Local Setup

### Prerequisites
- **Node.js:** Node 24 LTS (`>=24.14.0`)
- **Python:** Python 3.10+
- **Git**

### 1. Start the Threat Engine (Python Backend)
```bash
cd aegis-engine
python -m venv .venv

# On Windows:
.\.venv\Scripts\activate
# On macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn aegis.main:app --host 0.0.0.0 --port 8000
```

### 2. Start the 3D Geospatial Console (Frontend + Proxy)
In a separate terminal at the repository root:
```bash
npm install
npm run dev
```
Open **`http://localhost:4173`** in your browser. Enable **Vessels** and **Submarine Cables** under **DATA LAYERS** and use **AEGIS SUBSEA DEFENSE** on the left rail to monitor live corridors or trigger Red-Team attack simulations.

> **Optional Live AIS Feed:** Sign up for a free key at [aisstream.io](https://aisstream.io/) and set `AISSTREAM_API_KEY` in a `.env` file at the project root.

### 3. Run All 97 Automated Tests
```bash
pytest -q aegis-engine
node --test src/ui/panelRails.test.mjs
```

---

## 📁 Repository Structure

```text
aegis-sea/
├── PAPERS/
│   ├── Aegis_Sea_Capstone_Paper.pdf   # Final 10-page IEEE Capstone Paper
│   └── 01..15_*.pdf                   # Referenced academic literature library
├── aegis-engine/
│   ├── aegis/
│   │   ├── main.py                    # FastAPI server (/api/threats, /api/evaluate, /api/simulations)
│   │   ├── cable_index.py             # 2-tier R-tree spatial index over 712 subsea cables
│   │   ├── poller.py                  # Live AIS vessel polling & 300-point rolling track cache
│   │   ├── scorer.py                  # Zero-Trust validators & 6-factor threat scoring engine
│   │   ├── dispatcher.py              # SOAR webhook & pre-emptive RFC 7999/8326 BGP drain payloads
│   │   ├── benchmark.py               # 1,200-track benchmark comparing NaiveGeofence, KinematicML, AegisSea
│   │   └── network_sim.py             # Discrete-time 100 Gbps subsea cable cut BGP convergence simulator
│   └── tests/                         # 62 automated Python backend unit & integration tests
├── server/
│   └── providers/aegis.js             # Node.js reverse proxy routing /api/threats and /api/evaluate
├── src/
│   ├── layers/
│   │   ├── aegisThreatLayer.js        # 3D Cesium threat halos, trenches & scenario playback
│   │   └── vessels/cards.js           # Floating vessel telemetry trust & score cards
│   ├── services/aegisThreatService.js # On-demand /api/evaluate & live corridor polling client
│   └── ui/
│       ├── aegisThreatPanel.js        # Left-rail Aegis Subsea Defense controls & scrubber
│       └── panelRails.test.mjs        # 35 Node DOM layout & rail geometry regression tests
└── docs/
    ├── media/paper/page-01..10.png    # Rendered pages of the final paper for README inline reading
    ├── LITERATURE_MAPPING.md          # Research-to-implementation mapping
    └── SIMULATION_RESULTS.md          # Detailed experimental benchmark logs
```

---

## 👏 Acknowledgments & Credits

- **[God's Eye View](https://github.com/bilawalsidhu/gods-eye-view)** by [Bilawal Sidhu](https://github.com/bilawalsidhu) - Open-source 3D spatial intelligence globe serving as the visualization foundation. Upstream documentation is preserved in [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md).
- **[TeleGeography](https://www.submarinecablemap.com/)** - Global submarine cable routes and landing station datasets.
- **[AISStream.io](https://aisstream.io/)** - Real-time worldwide Automatic Identification System telemetry.
- **[CesiumJS](https://cesium.com/)** - Open-source 3D geospatial rendering engine.
- **Dr. Juntao Chen** - Faculty Advisor, Assistant Professor, Department of Computer and Information Sciences & Fordham Center for Cybersecurity.
- **Dr. Thaier Hayajneh** - Course Instructor (CISC 6090: Capstone in Cybersecurity), University Professor & Director of the Fordham Center for Cybersecurity.

---

<div align="center">

**Fordham University · Department of Computer and Information Sciences · 2026**

</div>
