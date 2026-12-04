# RoadGenius 3.0 — AI Traffic Problem Solver & Road Design Optimizer

[Live Demo](https://www.google.com/search?q=https://muhammadfaiz2787.github.io/RoadGenius/)
[License: MIT](https://www.google.com/search?q=LICENSE)
[](https://threejs.org/)
[](https://eclipse.dev/sumo/)

**RoadGenius 3.0** is an AI-powered traffic problem solver and road design optimizer that brings **Eclipse SUMO**-grade microscopic multimodal traffic simulation into an intuitive, zero-install 3D/2D browser studio.

**Live App:** [[https://muhammadfaiz2787.github.io/RoadGenius/](https://www.google.com/search?q=https://muhammadfaiz2787.github.io/RoadGenius/)](https://muhammadfaiz2787.github.io/RoadGenius/)

---

## Why RoadGenius?

Urban traffic congestion wastes billions of commuter hours and drives up transport carbon emissions every year. While professional traffic simulators like Eclipse SUMO are powerful, their steep XML and command-line learning curve makes them difficult for city planners, civil engineers, municipal decision-makers, and students to use quickly. At the same time, traditional planning often defaults to costly flyovers without evaluating higher-value geometric fixes.

**RoadGenius 3.0** bridges this gap: upload a congested road photo or map file, inspect root causes automatically, compare before-and-after designs live at 60 FPS, and export ready-to-run Eclipse SUMO packages—all in one clean interface.

---

## Key Features

### 1. Home & 3D Map Studio
* **Photo-to-Autopsy Intake:** Upload any drone, street-level, or satellite congestion photo to trigger automatic Computer Vision extraction and **AI Road Design Autopsy**.
* **FHWA ICE Benefit-Cost Ranking:** Scores candidate road designs (signal retiming, channelization, roundabouts, displaced turns, flyovers) using lifecycle **Benefit-Cost Ratios (BCR)** to prevent unnecessary flyover bias.
* **60 FPS 3D Smart-City Diorama & 2D Architectural DED:** Side-by-side baseline vs. AI-optimized simulation with cars, buses, cyclists, and pedestrians, multiple camera POVs (Corner Isometric, Top-Down 90°, Driver POV), and 2D CAD blueprints.
* **Live Overlays & TraCI Signal Override:** Toggle **Autopsy, Safety, Climate, What-If, and V2X/C2X** layers, override traffic signals in real time (Force E/W Green, Force N/S Green, All-Red Hold), and monitor **E1/E2 induction loop detectors**, **GLOSA**, and emissions telemetry.

### 2. Edit Road & Demand
* **Zero-XML Map Import:** Import **OpenStreetMap (`.osm`)**, **OpenDRIVE (`.xodr`)**, or **VISSIM/VISUM** networks directly in the browser.
* **Visual Netedit:** Add or remove approach lanes and tune speed limits with one click.
* **Multimodal Demand Generation:** Switch between **City Population Presets** and a full **Origin-Destination (O-D) Matrix** to generate realistic routes.
* **What-If & Emergency Stress Testing:** Simulate +30%/+50% peak surges, lane closures, new traffic generators, and live **Disruption & Emergency** events with side-by-side scenario comparisons.

### 3. AI Autopsy, Safety & Climate
* **Autonomous Planning Loop:** Iteratively evaluates Pareto-optimal road designs across delay, safety, emissions, and budget constraints.
* **Vision Zero Safety & Climate Resilience Audits:** Quantifies conflict points, pedestrian/cyclist exposure, and CO₂/NOₓ reductions, with one-click **Visualize in 3D / 2D** links back to the live studio.

### 4. AI Debate & SUMO Export
* **6-Agent Neural Brain Debate Graph:** Watch six specialized AI agents (Mobility, Vision Zero Safety, Climate, Cost/BCR, Urban Equity, and Systems Integration) deliberate transparently before reaching consensus.
* **Monte Carlo Uncertainty Analysis:** Stress-tests reliability across demand and weather variations.
* **Full Eclipse SUMO Export:** Validate and download a complete dual-scenario **SUMO XML ZIP** (`.net.xml`, `.rou.xml`, `.sumocfg`), live **FCD (`.fcd.xml`)**, and a **TraCI Python bridge script**.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & UI** | HTML5, Vanilla JavaScript, Tailwind CSS (Swiss/CAD minimalist design) |
| **3D & 2D Graphics** | Three.js (WebGL, PCF soft shadows), HTML5 2D Canvas |
| **Data & Analytics** | Chart.js, Monte Carlo engine, FHWA ICE BCR scoring |
| **Simulation & Export** | Eclipse SUMO-compatible XML generator, TraCI Python bridge, JSZip |
| **Hosting** | GitHub Pages (zero-backend, runs 100% client-side) |

---

## Getting Started

### Option 1: Open Online (Recommended)
Visit the live deployment directly in any modern browser:
**[[https://muhammadfaiz2787.github.io/RoadGenius/](https://www.google.com/search?q=https://muhammadfaiz2787.github.io/RoadGenius/)](https://muhammadfaiz2787.github.io/RoadGenius/)**

### Option 2: Run Locally
No build step or server installation is required:
```bash
git clone https://github.com/muhammadfaiz2787/RoadGenius.git
cd RoadGenius
```
Then open `index.html` directly in Chrome, Edge, or Firefox.

---

## Project Structure

```text
RoadGenius/
├── index.html   # Self-contained RoadGenius 3.0 web application
├── README.md    # Project documentation
└── LICENSE      # MIT License
```

---

## Roadmap

* Integrate live municipal **CCTV and IoT traffic sensor feeds** for real-time corridor calibration.
* Add two-way **municipal GIS and OpenStreetMap API** synchronization.
* Expand from single intersections to **city-wide digital twin corridors**.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.
