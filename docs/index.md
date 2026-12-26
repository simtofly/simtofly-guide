---
title: "SimToFly: ArduPilot and ROS2 Drone Tutorial"
description: "SimToFly is an open-source, step-by-step ArduPilot and ROS2 tutorial: SITL, MAVProxy, Gazebo Harmonic, MAVROS, Python flight control, missions and RViz on Ubuntu 22.04."
---

# SimToFly: ArduPilot and ROS2 Drone Tutorial

Fly a drone with your own Python code. Start in simulation with **ArduPilot SITL** and **Gazebo Harmonic**, then control it from **ROS2 Humble** through **MAVROS**. Open source, step by step, and no drone needed for Phases 1 and 2 or the Multi-Drone section.

[Start Phase 1 →](phase-1-simulation/README.md){ .md-button .md-button--primary }
[View on GitHub](https://github.com/simtofly/simtofly-guide){ .md-button }

[![Video: a simulated ArduPilot drone flies a mission from ROS2, shown in RViz](images/simtofly_ros2_mission_video.png)](https://youtu.be/1zVx3vvcC4A)

*Watch the drone fly a mission from ROS2. You build this in Phase 2.*

---

## Overview

**What you'll learn:**

- ArduPilot SITL simulation and Gazebo Harmonic 3D visualization
- ROS2 integration with MAVROS for advanced control
- Flying three drones together from one ROS2 node
- Companion computer setup on Raspberry Pi *(planned)*
- Hardware deployment and real flight testing *(planned)*

**Who this is for:**

- Beginners with no prior ROS or ArduPilot experience
- Students learning autonomous drone systems
- Developers building drone applications
- Hobbyists transitioning from simulation to hardware

---

## Tutorial Phases

### Phase 1: ArduPilot SITL and Gazebo

Install the simulator and fly your first mission.

**Content:**

- Prerequisites and environment setup
- ArduPilot SITL installation
- MAVProxy command-line control
- Gazebo Harmonic 3D simulation
- First autonomous waypoint mission

**Status:** Complete  
**Time:** 4-6 hours  
**Start:** [Phase 1 Overview](phase-1-simulation/README.md)

![Gazebo warehouse with the simulated drone flying, next to the MAVProxy map and console](phase-1-simulation/images/1.5_gz_with_SITL_warehouse.png)

---

### Phase 2: ROS2 and MAVROS

Control the same drone from your own ROS2 code.

**Content:**

- ROS2 Humble installation and core concepts
- MAVROS setup: connect ROS2 to ArduPilot
- Telemetry node: position, heading, speed, battery
- Flight control node: arm, take off, fly to points, land
- Missions from a YAML file, with low battery return
- RViz 3D view of the drone, path and waypoints
- Flight recording, replay and CSV export

**Status:** Complete  
**Time:** 7-8 hours  
**Start:** [Phase 2 Overview](phase-2-ros2/README.md)

![RViz showing the drone, its path and the mission waypoints](phase-2-ros2/images/2.6_rviz_live.png)

---

### Multi-Drone: Three Drones from ROS2

Fly three simulated drones with one Python node.

**Content:**

- Three ArduPilot SITL drones with one command
- One MAVROS per drone, with its own topic names
- One node that arms, takes off, moves and lands all three
- Leader with two followers, shown in RViz
- Safe landing when one drone is lost

**Status:** Complete  
**Time:** 3-4 hours  
**Start:** [Multi-Drone Overview](multi-drone/README.md)

![Three simulated drones flying a leader-follower formation in RViz](multi-drone/images/4_formation.png)

---

### Phase 3: Companion Computer

Deploy ROS2 on Raspberry Pi for onboard processing.

**Content:**

- Raspberry Pi configuration
- Serial connection to flight controller
- ROS2 node deployment
- Hardware-in-the-loop testing
- Network communication

**Status:** Planned

---

### Phase 4: Real Hardware

Deploy complete system on actual drone.

**Content:**

- Hardware assembly and wiring
- Pre-flight safety procedures
- Ground testing
- First real flight test
- Complete mission deployment

**Status:** Planned

---

## Technology Stack

| Category | Tools |
|----------|-------|
| **Simulation** | ArduPilot SITL, Gazebo Harmonic, MAVProxy |
| **Middleware** | ROS2 Humble, MAVROS |
| **Hardware** | Pixhawk/Cube Orange, Raspberry Pi 4 |
| **Development** | Ubuntu 22.04 LTS, Python 3, Git |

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

## Getting Started

!!! tip "Prerequisites"
    Before starting, ensure you have:
    
    - Ubuntu 22.04 LTS (native or VM)
    - 8GB RAM minimum (16GB recommended)
    - 30GB free disk space
    - Basic terminal familiarity
    
    No prior ROS or ArduPilot experience required.

**Quick Start:**

1. Check [Prerequisites](phase-1-simulation/1.1-prerequisites.md)
2. Set up [Environment](phase-1-simulation/1.2-environment-setup.md)
3. Follow [Phase 1 Overview](phase-1-simulation/README.md)

[Begin Phase 1 Now →](phase-1-simulation/README.md){ .md-button .md-button--primary }

---

## Community & Support

### Get Help

- **Common problems:** [Drone arms but won't take off from ROS2](troubleshooting/drone-arms-but-wont-take-off.md), [MAVROS shows connected: false](troubleshooting/mavros-connected-false.md)
- **Finished ROS2 code:** [simtofly-ros2](https://github.com/simtofly/simtofly-ros2)
- **Questions and bug reports:** [GitHub Issues](https://github.com/simtofly/simtofly-guide/issues)

### Contribute

We welcome contributions:

- Report bugs or errors
- Suggest improvements
- Submit pull requests
- Share your projects
- Help other learners

[Contributing Guidelines](https://github.com/simtofly/simtofly-guide/blob/main/CONTRIBUTING.md)

### Stay Connected

- [Star on GitHub](https://github.com/simtofly/simtofly-guide)
- Watch for updates
- Follow [@sidharthmohannair](https://github.com/sidharthmohannair)

---

## About

**Author:** [Sidharth Mohan Nair](https://github.com/sidharthmohannair)

**License:** MIT — Free to use for personal and commercial projects

---

## Acknowledgments

Built with knowledge from:

- [ArduPilot](https://ardupilot.org/) community
- [ROS2](https://docs.ros.org/) documentation
- [MAVROS](https://github.com/mavlink/mavros) project
- Open-source robotics community

Special thanks to everyone who contributes to open-source drone software.
