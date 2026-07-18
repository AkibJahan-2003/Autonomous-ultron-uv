# Ultron UV

**Autonomous hospital-monitoring and UV-C disinfection research platform**

> **Status:** Research prototype and public portfolio repository. The current demonstrated platform is a single autonomous mobile-robot base. Dual-robot coordination, AI risk scoring, UV-C integration, HEPA filtration, and electrostatic precipitation are roadmap items unless separately marked as validated.

![Two-layer system architecture](docs/assets/system-architecture-two-layer.jpeg)

## Overview

Ultron UV is a robotics and AIoT project exploring how autonomous mobile robots could support infection-control workflows in resource-constrained healthcare environments. The design separates safety-critical hardware interaction from computationally intensive navigation:

- **Edge layer:** sensor acquisition, motor control, serial communication, and local safety enforcement.
- **Remote compute layer:** localization, mapping, path planning, visualization, and supervisory control.

The project is designed around ROS 2, Jetson Nano, Arduino Mega, LiDAR, depth sensing, Docker, Nav2, SLAM Toolbox, EKF-based state estimation, Zenoh middleware, and a private VPN transport.

## Problem

Manual disinfection can be labor-intensive, inconsistent, and may expose cleaning and healthcare personnel to contaminated environments. Ultron UV investigates a lower-cost autonomous platform for repeatable navigation, environmental monitoring, and controlled disinfection workflows.

## Current Scope

### Implemented or substantially developed

- Differential-drive mobile robot prototype
- Jetson Nano edge-compute architecture
- Arduino-based motor, encoder, watchdog, and emergency-stop control
- LiDAR and depth-camera integration plan/prototype
- ROS 2 node architecture for sensor drivers, serial bridging, safety gating, odometry, and navigation
- Remote Nav2, SLAM, EKF localization, and RViz monitoring architecture
- Network-loss fail-safe design
- Containerized deployment approach
- Architecture, safety logic, and prototype documentation

### Planned or awaiting validation

- Second robot for monitoring/dispatch coordination
- Robot-to-robot task allocation
- UV-C disinfection module integration and validated exposure controls
- Human-presence detection validation
- AI-based occupancy/risk scoring
- HEPA filtration and electrostatic precipitation modules
- Hospital pilot testing, regulatory review, and clinical workflow validation

## Critical Safety Notice

This repository describes a **research prototype**, not a certified medical device or commercially deployable disinfection system.

UV-C radiation can injure eyes and skin. Do not activate UV-C sources in occupied spaces or reproduce a UV-C subsystem without qualified electrical, optical-radiation, biosafety, and institutional review. Public documentation intentionally excludes deployment-specific UV-C operating parameters and internal safety calibration values.

## System Architecture

The system uses two compute layers:

1. **On-robot edge layer**
   - Jetson Nano
   - Arduino Mega
   - LiDAR, depth camera, IMU, encoders, current and battery monitoring
   - Hardware-facing ROS 2 nodes
   - Local safety arbitration and motor shutdown

2. **Remote compute layer**
   - Ubuntu workstation/laptop
   - Nav2 and SLAM Toolbox
   - Robot Localization EKF
   - RViz visualization and telemetry
   - Zenoh router over an encrypted private network

Detailed public-safe architecture notes are available in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Data Flow

```text
Sensors -> Edge drivers -> Safety processing -> Network middleware
        -> Localization / SLAM / Nav2 -> Safe velocity command
        -> Serial bridge -> Embedded controller -> Motors
```

## Technology Stack

| Area | Technologies |
|---|---|
| Robotics middleware | ROS 2 Humble |
| Navigation | Nav2, SLAM Toolbox |
| State estimation | robot_localization EKF |
| Edge compute | NVIDIA Jetson Nano |
| Embedded control | Arduino Mega 2560 |
| Sensors | RPLidar, depth camera, IMU, wheel encoders |
| Languages | Python, C/C++, shell, YAML |
| Deployment | Docker, Docker Compose |
| Cross-network transport | rmw_zenoh_cpp / Zenoh over private VPN |
| Monitoring | RViz2, ROS 2 CLI, container logs |

## Development Process

1. Defined the hospital-use scenario and hazard boundaries.
2. Built the mobile-base and embedded motor-control layer.
3. Integrated LiDAR, depth sensing, odometry, and IMU data paths.
4. Developed ROS 2 drivers, serial communication, and safety-gating concepts.
5. Split compute between the robot and a remote workstation to fit Jetson resource limits.
6. Added remote ROS 2 transport through Zenoh and an encrypted private network.
7. Added watchdog, heartbeat, sensor-timeout, and network-loss fail-safe behavior.
8. Prepared mapping, localization, navigation, and supervised test workflows.
9. Documented the prototype and defined the next-stage UV-C and dual-robot roadmap.

See [docs/DEVELOPMENT_PROCESS.md](docs/DEVELOPMENT_PROCESS.md) for the engineering challenges and design responses.

## Repository Structure

```text
ultron-uv-public-repository/
├── README.md
├── .env.example
├── .gitignore
├── SECURITY.md
├── PRIVACY.md
├── CONTRIBUTING.md
├── LICENSE_NOTICE.md
├── CHANGELOG.md
├── .github/
│   ├── pull_request_template.md
│   └── ISSUE_TEMPLATE/
├── config/                 # Public-safe configuration templates only
├── data/                   # No private datasets; public examples only
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DEVELOPMENT_PROCESS.md
│   ├── INSTALLATION.md
│   ├── PUBLICATION_MATRIX.md
│   ├── PUBLISHING_CHECKLIST.md
│   ├── SAFETY_AND_LIMITATIONS.md
│   ├── TESTING.md
│   └── assets/
├── firmware/               # Approved public firmware modules
├── maps/public/            # Sanitized demonstration maps only
├── scripts/
│   └── prepublish_check.sh
├── src/                    # Approved public ROS 2 packages
└── tests/                  # Unit, integration, and hardware test descriptions
```

## Installation and Running

This public package is a privacy-safe repository scaffold. It does not include the private deployment configuration, full firmware, internal network configuration, or unreviewed source code.

For the future public code release:

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/ultron-uv.git
cd ultron-uv
cp .env.example .env
```

Replace placeholders in `.env` with values from your secure local configuration. Never commit `.env`.

Follow [docs/INSTALLATION.md](docs/INSTALLATION.md) for the approved edge and remote-compute setup workflow. Only commands corresponding to files actually present in the repository should be advertised as working.

## Testing Strategy

The project should be evaluated in layers:

- Unit tests for serial parsing, configuration validation, safety state transitions, and command arbitration
- Integration tests for ROS topics, TF frames, odometry, sensor timeouts, and navigation
- Network-loss tests to confirm safe motor shutdown
- Hardware-in-the-loop tests for motor direction, encoder counts, emergency stop, current monitoring, and battery monitoring
- Controlled mapping and navigation trials in a non-clinical indoor environment
- Separate qualified safety validation before any UV-C subsystem test

See [docs/TESTING.md](docs/TESTING.md).

## Key Engineering Challenges

| Challenge | Design response |
|---|---|
| Limited Jetson Nano compute and memory | Moved SLAM, Nav2, EKF, and visualization to a remote compute layer |
| ROS 2 communication across different networks | Used Zenoh routing over an encrypted private network |
| Mixed sensor QoS and timing requirements | Defined explicit topic reliability policies and sensor-timeout handling |
| Embedded timing and motor safety | Used a low-level watchdog, heartbeat, emergency stop, and command timeout |
| Depth data processing load | Reduced depth data to a navigation-focused scan representation |
| Network failure during motion | Kept final safety enforcement on the robot and stopped on command/heartbeat loss |
| Documentation vs. implementation drift | Separated verified current features from planned roadmap features |

## Results and Outcomes

The project has produced:

- A functioning mobile-robot prototype platform
- A documented two-layer ROS 2 architecture
- Sensor, state-estimation, navigation, and safety-control integration plans
- A reproducible public documentation structure
- A defined path toward dual-robot coordination and controlled UV-C integration

No claim of clinical efficacy, sterilization performance, medical certification, or production readiness is made by this public repository.

## Public Documentation Policy

This repository follows a split-publication model:

- **Public repository:** high-level architecture, sanitized diagrams, non-sensitive code, test methodology, and demonstration results.
- **Private repository:** full firmware, private network settings, deployment credentials, safety calibration values, raw datasets, maps, internal documentation, and proprietary modules.

Review [docs/PUBLICATION_MATRIX.md](docs/PUBLICATION_MATRIX.md) before adding any file.

## Contributing

Contributions are accepted only for public-safe modules. Do not open issues or pull requests containing credentials, private IP addresses, hospital maps, personal information, unpublished partner information, or restricted datasets.

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License and Ownership

No open-source license has been selected for the complete project. Until ownership, university/team permissions, partner rights, and third-party asset rights are confirmed, assume all project content is **all rights reserved**. See [LICENSE_NOTICE.md](LICENSE_NOTICE.md).

## Acknowledgment

Project affiliations, team-member names, partner names, and institutional logos should be added only after written permission from the relevant people and organizations.
