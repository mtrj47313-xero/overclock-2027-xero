# OVERCLOCK 2027 — Team XERO

### Device-Free 2D mmWave Radar Mesh for Indoor Presence & Movement Tracking

**Team Name:** XERO  
**Team Leader:** Rahul Patil  
**Team Member:** Tejas Kulkarni

[Open the Final Submission PDF](https://mtrj47313-xero.github.io/overclock-2027-xero/OVERCLOCK_2027_ModelB_Final_Submission.pdf) · [Project Home](https://mtrj47313-xero.github.io/overclock-2027-xero/) · [Live Virtual Circuit](https://wokwi.com/projects/483407806054626305)

---

## The Idea in Plain Language

Can a room know how many people are inside and where they are — without cameras or wearable tags? Team XERO's **Model B** answers with three 24 GHz radar nodes and one dedicated presence sensor feeding an ESP32-S3 hub. The hub combines the radar views into one live 2D room map, follows up to three people, stays "occupied" when someone sits still, and ignores movement in the corridor outside the room boundary.

- **No cameras, no wearable tags.** Only positions and presence flags are processed.
- **Sees seated people too.** A dedicated HLK-LD2410B presence sensor fills the still-person gap.
- **Rejects hallway traffic.** A room-boundary geofence masks movement outside the 5 m × 5 m room.
- **Keeps working if a node drops.** The remaining radar views maintain room coverage.

## Highlights

| Metric | Result |
|---|---|
| Floor coverage | 100% seen by at least one radar; 95.5% by two or more |
| Simulated tracking error | 0.21 m average over 60 runs (design goal ≤ 0.50 m) |
| Hallway rejection | 0 false confirmed tracks across 10 simulated corridor trials |
| Firmware & tests | 8/8 firmware targets built cleanly; 10/10 automated tests passed |
| Network test | 750 packets, 0 checksum errors in the 4-process test |
| Budget | ₹5,662 core electronics / ₹6,582 complete prototype kit |

## Explore the Project

| Link | What it shows |
|---|---|
| [Final Submission PDF](https://mtrj47313-xero.github.io/overclock-2027-xero/OVERCLOCK_2027_ModelB_Final_Submission.pdf) | The complete 9-slide story: problem, solution, methodology, results, budget, impact and references |
| [Project Home](https://mtrj47313-xero.github.io/overclock-2027-xero/) | The project in one place |
| [2D Tracking & BOM Simulator](https://mtrj47313-xero.github.io/overclock-2027-xero/simulations/index.html) | Interactive 2D tracking, coverage and multi-model bill-of-materials comparison |
| [4-Board Circuit & Room Simulator](https://mtrj47313-xero.github.io/overclock-2027-xero/simulations/circuit_room_sim.html) | Live four-board circuit, tracking filter and room scenarios |
| [Wokwi Virtual Circuit](https://wokwi.com/projects/483407806054626305) | Run the ESP32-S3 virtual hardware model in a browser |

## Hardware at a Glance

- 3 × HLK-LD2450 24 GHz radar sensors with ESP32-C6 wireless edge nodes
- 1 × HLK-LD2410B stationary-presence sensor
- 1 × ESP32-S3 hub with 0.96" OLED display, opto-relay and buzzer
- 2.4 GHz ESP-NOW link with a 40 ms TDMA cycle and 32-byte protected packets
- Standard 5 V / 2 A+ power

## Repository Contents

| Path | Description |
|---|---|
| `OVERCLOCK_2027_ModelB_Final_Submission.pdf` | Final 9-slide submission |
| `index.html` | Project home page |
| `simulations/index.html` | 2D tracking & bill-of-materials simulator |
| `simulations/circuit_room_sim.html` | 4-board circuit & room simulator |
| `assets/` | System architecture and PDF cover preview |
