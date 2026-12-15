# GeoTwin-Logix

**Edge-Native 4D Digital Twin for Resilient Pit-to-Siding Heavy Mineral Logistics**

![Live Demo](https://img.shields.io/badge/Live%20Demo-add%20your%20GitHub%20Pages%20URL-0a8a5f?style=for-the-badge)
![Video Walkthrough](https://img.shields.io/badge/Video-add%20your%20demo%20link-c4372a?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Build](https://img.shields.io/badge/Build-zero--build%20static%20site-555?style=for-the-badge)

> **Thesis:** open-cast mines lose money in three places: where connectivity dies (deep pit), where trucks bunch (shovels), and where the clock bills you (railway siding). GeoTwin-Logix keeps the twin alive at the edge when the cloud is unreachable, re-plans dispatch against live queues, and closes the loop to the rake ETA so the siding is pre-loaded before the train arrives.

- **Live demo:** `https://<your-username>.github.io/<repo-name>/` (placeholder: replace after enabling GitHub Pages)
- **Video walkthrough:** `https://<your-video-link>` (placeholder)
- **Built by:** Team Brainiacs

---

## The Core Problem

| # | Problem | What happens on the ground |
|---|---------|----------------------------|
| 1 | **Deep-pit RF dead zones** | Cellular coverage drops on the deep benches. Conventional GPS fleet systems go blind: telemetry is dropped and dispatch runs on stale positions. |
| 2 | **Shovel-dumper bunching** | Fixed-route dispatch plus random loading/crusher delays make 3-4 dumpers queue behind one shovel while another idles. Field literature commonly cites 25-35% of cycle time lost to queueing and bunching. |
| 3 | **Railway siding demurrage** | A rake that is not loaded inside its free time accrues demurrage. Pit dispatch is usually blind to the rake ETA and the grade the rake needs. |

> The 25-35% range is the problem framing for this project; it is not a measurement produced by this simulator.

---

## System Architecture

```
 DEEP PIT (no cellular)                     SURFACE / EDGE GATEWAY                 CONTROL PLANE
┌──────────────────────────┐   burst sync   ┌────────────────────────┐   REST/MQTT   ┌────────────────────────────────┐
│ Truck edge node (x N)    │  at pit exit   │ Weighbridge + RFID gate│ ───────────►  │ Digital Twin (decoupled DES)   │
│  - CAN-bus + GNSS        │ ─────────────► │  LoRaWAN / 5.8 GHz     │               │  - stochastic queue model      │
│  - local telemetry buffer│  & weighbridge │  checkpoint            │               │  - physics (grade, fuel)       │
│  - cached dispatch rules │                └────────────────────────┘               │                                │
└──────────────────────────┘                                                         │ DLP-style dispatch solver      │
        ▲   autonomous mode:                                                         │  - shovel / sink assignment    │
        │   follows last-known                                                       │  - grade blending (62% Fe)     │
        │   dispatch while offline                                                   │  - eco-pacing, bypass routing  │
        │                                                                            └───────────────┬────────────────┘
        └─────────────────────── dispatch commands (ACKed) ◄───────────────────────────────────────┤
                                                                                                    │ rake ETA + grade
                                                                                     ┌──────────────▼───────────────┐
                                                                                     │ ULIP / FOIS siding sync      │
                                                                                     │  - inbound rake ETA, e-RR    │
                                                                                     │  - hopper pre-staging        │
                                                                                     │  - demurrage clock           │
                                                                                     └──────────────────────────────┘
```

**What the simulator actually implements:** the pit edge buffering and burst-sync, a decoupled discrete-event queue model, a queue-aware dispatch heuristic that plays the role of the DLP solver, and a **mock** ULIP/FOIS feed. Real LoRaWAN, ULIP and FOIS integrations are *not* implemented; see [`docs/EDGE_AND_ULIP_SPEC.md`](docs/EDGE_AND_ULIP_SPEC.md).

---

## Physics and Optimization Model

### Haul-truck power and fuel

$$P = \frac{m \cdot g \cdot (C_{rr} + \text{grade}) \cdot v}{\eta(v)}, \qquad \eta(v)=\max(0.4,\;0.9-0.055\,v)$$

| Term | Value in the simulator |
|------|------------------------|
| Mass `m` | 170 t loaded, 70 t empty (100 t payload) |
| Rolling resistance `C_rr` | 0.025 good road, 0.050 degraded (monsoon / post-blast toggle) |
| Engine power cap | 750 kW; uphill speed limited to `0.82 * 750 kW / F` |
| Fuel burn (moving) | `12 L/h + 0.22 L/kWh * P` |
| Fuel burn (stationary or queued) | **12 L/h**, 750 RPM, 0 kW |
| Speed caps | 8.3 m/s loaded, 10.5 m/s empty on flat; 7 / 9 m/s downhill; x0.8 on degraded roads |
| Haul-road grades | about 4% to 9% on the pit ramp, derived from node elevations |

`eta(v)` is a stylised speed-dependent driveline/tyre loss so that pacing affects fuel per tonne. It is a modelling assumption, not a calibrated truck curve.

### Dispatch (DLP-style heuristic)

The "GeoTwin AI Dispatch" toggle switches between two policies:

- **Baseline:** fixed shovel assignment (about 70/30 split), destination drawn by fixed probabilities, no awareness of queues, breakdowns or the rake.
- **GeoTwin:** each dumper is assigned by a cost estimate that combines shovel queue length, expected service time, breakdown remaining time and haul distance to each sink.
  - Dumpers are diverted around a broken shovel or a blocked ramp segment (green bypass road).
  - **Eco-pacing:** loaded legs are paced at 70% of the free-flow speed; empty approach legs are slowed (floor 60%) when a shovel queue is predicted.
  - **Grade blending:** when a rake is inbound (ETA under 60 min) the hopper is pre-staged, and shovel choice steers the blended grade toward **62.0% Fe +/- 0.7** using High-Grade (64%) and Low-Grade (58%) ore.
  - If the hopper is full while waiting for the rake, loaded dumpers are diverted to the HG/LG stockpiles.

This is a queue-aware heuristic, not an exact linear-programming solve. It is named "DLP-style" because it re-solves the assignment every dispatch decision against live state.

### Stochastic DES

Loading, weighing and dumping times are log-normal. The crusher has a shared, pre-generated failure schedule so Baseline and GeoTwin face the same randomness (a fair A/B).

---

## Interactive Controls and Scenario Guide

| Control | What it does |
|---------|--------------|
| **A/B Split View / GeoTwin Full 3D Focus** | Side-by-side Baseline vs GeoTwin, or a single large GeoTwin view |
| **Camera presets** | Overview 3D, Deep Pit & Shovels, Weighbridge Sync, Railway Siding & Rake, Follow Truck T3, Cab View T3, Shovel Operator View, Drone Fly-through (one active at a time; drag or scroll frees the camera) |
| **Orbit / zoom / pick** | Drag = orbit, wheel = zoom, double-click = reset, click any truck, shovel, weighbridge, stockpile, hopper or rake to open the CAN-bus HUD |
| **Auto-Demo Tour** | 40-second scripted walkthrough: normal flow, dead-zone edge buffering, disruption re-routing, rake arrival and demurrage avoidance |
| **RBAC role switcher** | Mine Manager / Contractor Fleet / Railway Siding (see the masking matrix in the spec) |
| **GeoTwin AI Dispatch ON/OFF** | Switch the right-hand twin between GeoTwin and fixed-route behaviour |
| **Disruption injectors** | Shovel-2 Breakdown, Post-Blast Road Blockage, Rake Delayed +1 hr |
| **Scenario presets** | Monsoon Peak Shift, 2 Shovels Down, Double Rake Rush |
| **Environment** | Monsoon / post-blast road degradation, random crusher failures, fleet size 15-25, sim speed 5x-240x |
| **Operator actions** | Post-Blast Drone Scan (LiDAR sweep), Baseline Ghost Trucks overlay (Full 3D Focus) |
| **Extras** | Cinema mode, optional sound cues, minimap, hover tooltips |
| **Keyboard** | `Space` pause, `1`-`5` camera presets, `R` reset, `C` cinema |

The simulation starts **pre-warmed at 01:30** sim time so the KPIs are meaningful from the first frame.

---

## Benchmark Results and Illustrative Modeling Assumptions

> All numbers below come from the **simulation model** (18 dumpers, pre-warmed start), not from field data. They are illustrative and meant to show the mechanism, not to promise site results.

### Benchmark snapshot (headless runs of the shipped engine)

| Metric | Baseline | GeoTwin-Logix |
|--------|----------|---------------|
| Idle queue % | about 32% | about 17-18% |
| Diesel L/tonne (01:30) | about 0.198 | about 0.167 (about 15.7% lower) |
| Diesel L/tonne saving over 1.5 h to 5 h runs | n/a | 14.5% to 15.7% |
| Average cycle time | about 15.3 min | about 11.9 min |
| Demurrage accrued (01:30) | about Rs 6,250 | Rs 0 |
| Off-grade rakes | can occur | 0 in tested runs |

Results move with the random schedule, fleet size and scenario. Re-run the sim to see your own numbers.

### Illustrative assumptions (change them in the source if you want different economics)

| Parameter | Value | Note |
|-----------|-------|------|
| Demurrage rate | **Rs 15,000 / hour per rake** | Illustrative; compressed sim time |
| Free time per rake | 45 sim-minutes | Compressed rake cycle |
| Diesel price | **Rs 90 / L** | Used for the cumulative cost chart |
| Contractor SLA billing | **Rs 180 / tonne**, minus Rs 40 per idle truck-minute | Illustrative |
| CO2 factor | 2.68 kg per litre diesel | Illustrative ESG counter |
| Rake size | 30 wagons, 2,000 t | Mock FOIS rake |
| Blend target | 62.0% Fe +/- 0.7 | HG 64% Fe, LG 58% Fe |
| Shift target bar | 15,000 t | Display only |
| Stockpile starting inventory | 4,000 t each | Display only |

### Known limitations

- Visuals use three.js (WebGL). If the CDN script cannot load, the page falls back to a simpler 2D renderer.
- Not modelled: tyre TKPH, engine temperature, fuel tank depletion, reversing and spotting, suspension, real elevation (DEM) data, real ULIP/FOIS APIs.
- The edge packet format and RBAC matrix in the spec describe the intended design; the simulation demonstrates the behaviour, not a wire protocol.

---

## Quick Start

### Run locally (one command)

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

You can also just double-click `index.html`. There is no build step, no `npm install`, and no environment configuration. The page loads three.js r128 from `cdnjs.cloudflare.com`, so you need an internet connection for the 3D view.

### Deploy on GitHub Pages (zero build)

1. Create a new GitHub repository and push these files to the `main` branch.
2. Go to **Settings -> Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<username>.github.io/<repo>/`. Paste that URL into the badge at the top of this README.

### Deploy on Vercel

1. Import the GitHub repository in Vercel.
2. Framework preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy. `index.html` at the repo root is served as-is.

---

## Repository Layout

```
.
├── index.html                      # the complete, self-contained simulator
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   └── sample_fois_payload.json    # mock ULIP/FOIS rake feed
└── docs/
    └── EDGE_AND_ULIP_SPEC.md       # edge telemetry, dispatch rules, RBAC, ULIP workflow
```

## License

MIT. Copyright (c) 2026 Team Brainiacs / Diptesh Gour. See [`LICENSE`](LICENSE).
