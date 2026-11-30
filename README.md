<div align="center">

# SeaGuardian

**A compact, remotely supervised surface-vessel prototype for preliminary harbour observations**

![Campor Hackathon](https://img.shields.io/badge/Campor_Hackathon-Saab_x_MTC-F59E0B?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-5_people_·_3_days-0EA5E9?style=for-the-badge)
![Status](https://img.shields.io/badge/Software-tested-22C55E?style=for-the-badge)
![Water trial](https://img.shields.io/badge/Water_trial-not_yet_done-64748B?style=for-the-badge)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++_·_Arduino-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO_·_Ultralytics-111F68?style=flat-square)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

Campor Hackathon · Saab × Marine Technology Center · Prompt-to-Product · 13–15 November 2026

<img src="docs/images/operator-dashboard.png" alt="SeaGuardian operator dashboard: emergency stop, motor arming, live 3D boat attitude, link status and event log" width="820">

<sub>The operator dashboard, screenshot from the hackathon weekend. What was and was not verified on hardware is listed in the [evidence status](tests/test-results.md).</sub>

</div>

## The problem

After storms or incidents, harbour operators need information to decide where further inspection is necessary. SeaGuardian explores how water-level camera observations, object detection and sensor telemetry can support that initial assessment. It does not assess structural damage or replace specialist inspections.

## How it works

```mermaid
flowchart LR
    CAM["<b>Camera</b><br/>XIAO ESP32S3 Sense"]
    VIEW["<b>Vision viewer</b><br/>Python · YOLO detection<br/>port 8001"]
    DASH["<b>Operator dashboard</b><br/>Python · HTTP + WebSocket<br/>port 8000"]
    CTRL["<b>Control ESP32</b><br/>IMU · GPS · 2 motors<br/>rudder · safety logic"]
    OP(["<b>Operator</b><br/>in a browser"])

    CAM -- "Wi-Fi video" --> VIEW
    VIEW -- "annotated stream<br/>+ detections" --> DASH
    CTRL <-->|"WebSocket · JSON<br/>telemetry and commands"| DASH
    DASH --> OP

    classDef edge fill:#0EA5E9,stroke:#0369A1,color:#fff;
    classDef core fill:#F59E0B,stroke:#B45309,color:#111;
    classDef human fill:#22C55E,stroke:#15803D,color:#111;
    class CAM,CTRL edge;
    class VIEW,DASH core;
    class OP human;
```

Camera detections never command propulsion: the operator stays in control, and the dashboard shows the viewer's output instead of opening a second connection to the camera.

## Engineering highlights

| Area | What was built | Why it matters |
|---|---|---|
| **Safety-first control** | Propulsion needs arming. Emergency stop latches and disarms, and releasing it does not re-arm. A 1 s command watchdog stops the motors if the keep-alive disappears. | Failure behaviour is designed in, not added afterwards. |
| **Dependency-free dashboard** | The operator dashboard and its WebSocket server use only the Python standard library. | Runs on any laptop without installs; there is little to break at a demo. |
| **Honest telemetry** | Missing sensor values stay `null` instead of being faked. GPS reception is shown separately from a valid position fix. | The operator never sees a number the hardware did not produce. |
| **Tests that found real mistakes** | An AI-written test expected the simulated motor stop exactly 1.0 s after the link was cut, but the timeout counts from the last heartbeat. The simulator run measured 842 ms, and the test and requirement wording were corrected ([AI-001](docs/ai-process.md)). Review also found that a missing IMU would have crashed the tilt check. | Shows the habit of verifying instead of trusting output. |
| **Verification discipline** | 40 dashboard tests passed in the documentation review; the firmware README reports 79 host checks. Claims without hardware proof are labelled as such. | Honest status is part of the deliverable. |
| **Product thinking** | Requirements, risks, decisions and a demo script for the jury are kept in `docs/` and `presentation/`. | Work is traceable from requirement to evidence. |

> [!NOTE]
> No water trial, autonomous navigation, proven inspection savings or certified safety performance is claimed. See [evidence and verification status](tests/test-results.md) for the full list.

## Start here

- [Current architecture and controls](docs/architecture.md)
- [Evidence and verification status](tests/test-results.md)
- [AI-assisted engineering: mistakes, corrections and tests](docs/ai-process.md)
- [Problem evidence and remaining validation](docs/research.md)
- [Demo and jury Q&A](presentation/demo-script.md)
- [Unresolved electronics reconciliation](docs/integration-status.md)

## Download the product film

- [MP4 video, 1080p (about 100 seconds, about 60 MB)](https://github.com/Valencia1400/seasafe-hackathon/raw/refs/heads/main/presentation/film/seaguardian-film.mp4?download=1) — the film with its narration and sound mix.
- [MP3 voiceover](https://github.com/Valencia1400/seasafe-hackathon/raw/refs/heads/main/presentation/film/audio/narration.mp3?download=1) — narration only.

Both files can be opened or downloaded directly from GitHub. The MP4 plays without running the local film server.

## What we built

The team reports a 3D-printed twin-hull prototype with two rear propellers and a rear rudder. The intended propellers are submerged and provide horizontal thrust. The repository includes control and camera firmware, a laptop vision viewer, an operator dashboard, software tests and an approximate photo-based Three.js visualization.

| Component | Role | Evidence/status |
|---|---|---|
| Control ESP32 DevKit | MPU6050, NEO-6M, L298N twin-motor outputs, SG90 rudder, watchdog and emergency-stop logic | Source and host tests; hardware reports require reconciliation |
| XIAO ESP32S3 Sense | Camera video over Wi-Fi | Earlier real-camera tests documented; newest UDP firmware change not yet board-tested |
| Laptop vision viewer | YOLO/YOLOE detection and annotated video | Controlled-image and camera tests reported; no harbour-damage accuracy validation |
| Operator dashboard | WebSocket commands, telemetry, camera integration, event log | 40 current software tests passed in the review environment; stand-ins are not hardware proof |
| Physical vessel | Twin hulls, central enclosure, two propellers and rear rudder | Team-reported printed assembly; CAD source/exports not yet supplied in `cad/` |
| Interactive 3D model | Approximate reconstruction from prototype photos | Visualization, not dimensionally verified CAD or proof of operation |

No water trial, autonomous navigation, proven inspection savings or certified safety performance is established by the evidence in this repository. Missing hardware is shown as disconnected; the current dashboard does not simulate a mission.

## Run the software

Python 3.9+ for the vision viewer. Install its dependencies as described in [vision/README.md](vision/README.md).

```bash
# Terminal 1: camera viewer (use the actual camera address)
cd vision
python viewer.py --source http://<camera-ip>:81/stream

# Terminal 2: operator dashboard, from the repository root
cd dashboard
python run_operator.py --camera-viewer http://127.0.0.1:8001
```

Open `http://127.0.0.1:8000`. The control ESP32 connects to `ws://<laptop-LAN-IP>:8000/ws`. See [dashboard setup](dashboard/README.md) and [firmware setup](electronics/firmware/seaguardian_revC/README.md).

The prototype LAN interface has no operator login. Use a trusted network; do not expose vessel controls to the public internet.

For the 3D visualization: `python -m http.server 8765 --directory prototype`, then open `http://127.0.0.1:8765`.

## Team and contributions

| Role | Person | Focus |
|---|---|---|
| Software, product and integration | Angelo Nunez | Product priorities and mentor contact, the operator dashboard (with Armin), the interactive 3D prototype, the product film, documentation, and bringing the camera and electronics together into one system |
| Camera and integration | Armin Akbari | Camera chain, vision viewer, camera integration in the dashboard and firmware integration work |
| Electrical and embedded systems | Heritage | Control firmware, sensors, motor and rudder electronics |
| Mechanical / CAD | Team | Twin-hull prototype design and print |

Git history records individual code contributions; role summaries do not replace authorship records.

## How we used AI

We used AI assistants, mainly Claude, to write code, tests, documentation and visualizations faster. People set the requirements, ran the tests, reviewed the output and decided what to keep. The records in [`docs/ai-process.md`](docs/ai-process.md) and [`docs/ai-log/`](docs/ai-log/) show where AI output was wrong, how a test or review caught it and what was changed. A committed output is not proof of hardware behaviour, so each claim in this repository states what was actually verified.

## Repository

| Folder | Contents |
|---|---|
| `dashboard/` | Operator interface, WebSocket server, tests |
| `vision/` | Camera viewer, object detection, parser tests and test targets |
| `electronics/firmware/` | Current control and camera firmware |
| `electronics/legacy/` | Clearly labelled earlier control firmware |
| `prototype/` | Photo-based interactive visualization |
| `cad/` | Mechanical status and outstanding design evidence |
| `tests/` | Current test plan and evidence overview |
| `docs/` | Architecture, requirements, decisions, research and AI evidence |
| `presentation/` | Pitch, jury materials and the downloadable product film |

[Development workflow](docs/workflow.md) · [Risks](docs/risks.md) · [Decision history](docs/decisions.md)
