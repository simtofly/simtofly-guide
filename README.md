# SimToFly: ArduPilot and ROS2 Drone Tutorial

![SimToFly Cover](assets/images/cover_image.png)

<p align="center">
  <b>From Simulation to Flight</b><br>
  Step-by-step beginner tutorial: ArduPilot SITL, MAVProxy, Gazebo Harmonic, ROS2 Humble, MAVROS and RViz on Ubuntu 22.04
</p>

<p align="center">
  <a href="https://simtofly.github.io/simtofly-guide/">Documentation</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#tutorial-phases">Tutorial Phases</a> •
  <a href="#community">Community</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS2-Humble-blue" alt="ROS2 Humble">
  <img src="https://img.shields.io/badge/Gazebo-Harmonic-orange" alt="Gazebo Harmonic">
  <img src="https://img.shields.io/badge/ArduPilot-4.5.7-green" alt="ArduPilot">
  <a href="https://github.com/simtofly/simtofly-guide/stargazers"><img src="https://img.shields.io/github/stars/simtofly/simtofly-guide?style=social" alt="GitHub Stars"></a>
  <a href="https://github.com/simtofly/simtofly-guide/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
  <a href="https://simtofly.github.io/simtofly-guide/"><img src="https://img.shields.io/badge/docs-live-brightgreen" alt="Documentation"></a>
</p>

---

## Overview

Fly a drone with your own Python code. Start in simulation with ArduPilot SITL and Gazebo Harmonic, then control it from ROS2 Humble through MAVROS. No drone needed for Phases 1 and 2 or the Multi-Drone section.

**Go straight to:** [Install ArduPilot SITL](https://simtofly.github.io/simtofly-guide/phase-1-simulation/1.3-ardupilot-sitl/) • [ArduPilot with Gazebo Harmonic](https://simtofly.github.io/simtofly-guide/phase-1-simulation/1.5-gazebo-simulation/) • [Connect MAVROS](https://simtofly.github.io/simtofly-guide/phase-2-ros2/2.2-mavros-setup/) • [Take off from ROS2 with Python](https://simtofly.github.io/simtofly-guide/phase-2-ros2/2.4-controlling-drone/) • [Fly three drones from ROS2](https://simtofly.github.io/simtofly-guide/multi-drone/) • [Drone arms but won't take off](https://simtofly.github.io/simtofly-guide/troubleshooting/drone-arms-but-wont-take-off/) • [MAVROS shows connected: false](https://simtofly.github.io/simtofly-guide/troubleshooting/mavros-connected-false/)

**Who this is for:**
- Beginners with no prior ROS or ArduPilot experience
- Developers wanting to learn modern drone autonomy stack
- Students and hobbyists building autonomous drones
- Anyone interested in transitioning from simulation to real hardware

**What you'll build:**
- Complete SITL simulation environment
- 3D visualization with Gazebo Harmonic
- Your own ROS2 package that flies the drone and runs missions
- A leader-follower formation with three simulated drones
- Companion computer deployment on Raspberry Pi *(planned)*
- Real autonomous flight system *(planned)*

---

## Documentation

**[Visit Documentation Website](https://simtofly.github.io/simtofly-guide/)**

The same tutorials with search, a menu and dark mode.

---

## Tutorial Phases

### Phase 1: ArduPilot SITL and Gazebo

Install the simulator and fly your first mission.

**Topics:**
- Prerequisites and environment setup
- ArduPilot SITL installation
- MAVProxy command-line control
- Gazebo Harmonic 3D simulation
- First autonomous waypoint mission

**Status:** Complete  
**Time:** 4-6 hours  
**Start:** [Phase 1 Documentation](docs/phase-1-simulation/README.md)

![Gazebo warehouse with the simulated drone flying, next to the MAVProxy map and console](docs/phase-1-simulation/images/1.5_gz_with_SITL_warehouse.png)

---

### Phase 2: ROS2 and MAVROS

Control the same drone from your own ROS2 code.

**Topics:**
- ROS2 Humble installation and core concepts
- MAVROS setup: connect ROS2 to ArduPilot
- Telemetry node: position, heading, speed, battery
- Flight control node: arm, take off, fly to points, land
- Missions from a YAML file, with low battery return
- RViz 3D view of the drone, path and waypoints
- Flight recording, replay and CSV export

**Status:** Complete  
**Time:** 7-8 hours  
**Start:** [Phase 2 Documentation](docs/phase-2-ros2/README.md)  
**Video:** [Drone mission from ROS2 in RViz](https://youtu.be/1zVx3vvcC4A)

![RViz showing the drone, its path and the mission waypoints](docs/phase-2-ros2/images/2.6_rviz_live.png)

---

### Multi-Drone: Three Drones from ROS2

Fly three simulated drones with one Python node.

**Topics:**
- Three ArduPilot SITL drones with one command
- One MAVROS per drone, with its own topic names
- One node that arms, takes off, moves and lands all three
- Leader with two followers, shown in RViz
- Safe landing when one drone is lost

**Status:** Complete  
**Time:** 3-4 hours  
**Start:** [Multi-Drone Documentation](docs/multi-drone/README.md)

![Three simulated drones flying a leader-follower formation in RViz](docs/multi-drone/images/4_formation.png)

---

### Phase 3: Companion Computer

Deploy ROS2 on Raspberry Pi for onboard processing.

**Topics:**
- Raspberry Pi configuration
- Serial connection to flight controller
- ROS2 node deployment
- Hardware-in-the-loop testing
- Network communication

**Status:** Planned

---

### Phase 4: Real Hardware

Deploy complete system on actual drone.

**Topics:**
- Hardware assembly and wiring
- Pre-flight safety procedures
- Ground testing
- First real flight test
- Complete mission deployment

**Status:** Planned

---

## Getting Started

### Prerequisites

**Hardware:**
- Computer with 8GB RAM minimum (16GB recommended)
- Ubuntu 22.04 LTS (native or VM)
- 30GB free disk space
- Stable internet connection

**Knowledge:**
- Basic terminal/command-line familiarity
- No prior ROS or ArduPilot experience required

### Quick Start

1. **Check system requirements:** [Prerequisites Guide](docs/phase-1-simulation/1.1-prerequisites.md)
2. **Set up environment:** [Environment Setup](docs/phase-1-simulation/1.2-environment-setup.md)
3. **Start learning:** [Phase 1 Overview](docs/phase-1-simulation/README.md)

**[Begin Phase 1](docs/phase-1-simulation/README.md)**

Already have SITL running? Start with **[Phase 2: ROS2 and MAVROS](docs/phase-2-ros2/README.md)**.

---

## Verified System

Phases 1 and 2 are tested in simulation on:

**Software:**
- Ubuntu 22.04 LTS
- ArduPilot Copter 4.5.7
- ROS2 Humble with MAVROS 2.14 and 2.17
- Gazebo Harmonic
- MAVProxy 1.8+

**Planned hardware (Phases 3 and 4):**
- Flight Controller: Cube Orange / Pixhawk 6X
- Companion Computer: Raspberry Pi 4 (4GB+)

**Last tested:** December 2026 (Gazebo section 1.5: December 2025)

---

## Repository Structure

```
simtofly-guide/
├── docs/
│   ├── phase-1-simulation/      # SITL and Gazebo tutorials
│   ├── phase-2-ros2/            # ROS2 integration guides
│   ├── multi-drone/             # Three drones from one ROS2 node
│   ├── phase-3-companion/       # Raspberry Pi setup
│   ├── phase-4-hardware/        # Real drone deployment
│   ├── troubleshooting/         # Fixes for common problems
│   ├── appendix/                # Ubuntu install, terminal setup
│   └── images/                  # Logos and shared assets
├── CHANGELOG.md                 # What changed and when
├── mkdocs.yml                   # Documentation configuration
└── README.md                    # This file
```

---

## Community

### Get Help

- **Questions and bug reports:** [GitHub Issues](https://github.com/simtofly/simtofly-guide/issues)
- **Documentation:** [Website](https://simtofly.github.io/simtofly-guide/)

### Contribute

We welcome contributions! Ways to help:
- Report bugs or errors in tutorials
- Suggest improvements or new topics
- Submit fixes via pull requests
- Share your success stories
- Help other learners

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Stay Updated

- Star this repository for updates
- Watch for new releases
- Follow [@sidharthmohannair](https://github.com/sidharthmohannair)

---

## Related Repositories

**SimToFly Ecosystem:**
- [simtofly-ros2](https://github.com/simtofly/simtofly-ros2) — finished ROS2 code of Phase 2 and Multi-Drone, flight-tested in simulation
- simtofly-setup — Automated setup scripts *(planned)*

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with knowledge from:
- [ArduPilot](https://ardupilot.org/) community and documentation
- [ROS2](https://docs.ros.org/) official guides
- [MAVROS](https://github.com/mavlink/mavros) maintainers
- Open-source drone community

Special thanks to everyone who contributes to open-source robotics and drone software.

---

## About

**Author:** [Sidharth Mohan Nair](https://github.com/sidharthmohannair)
