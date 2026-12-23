---
title: "ArduPilot SITL and Gazebo Harmonic Tutorial"
description: "Learn drone simulation on Ubuntu 22.04: install ArduPilot SITL, fly with MAVProxy, add Gazebo Harmonic and run a waypoint mission. No drone needed."
---

# Phase 1: ArduPilot SITL and Gazebo Simulation

Install ArduPilot SITL on Ubuntu 22.04, fly it with MAVProxy, add Gazebo Harmonic and run your first waypoint mission. Everything runs on your computer, so you don't need a drone.

---

## Overview

![Phase-1 Simulation Architecture](images/0.0_phase1-architecture.svg)

**Time:** 4-6 hours total (spread over multiple sessions)

---

## Prerequisites

Before starting Phase 1:

- [ ] Ubuntu 22.04 installed (native or VM)
- [ ] 8GB RAM minimum (16GB recommended)
- [ ] 30GB free disk space
- [ ] Stable internet connection
- [ ] Basic terminal/command-line comfort

---

## Tutorial Sections

Follow these in order:

### [1.1 Prerequisites and Setup](1.1-prerequisites.md)

- Check system requirements
- Understand what you'll need
- Setup your workspace

**Time:** 15 minutes

### [1.2 Environment Setup](1.2-environment-setup.md)

- Update Ubuntu system
- Install basic dependencies
- Configure your terminal

**Time:** 30 minutes

### [1.3 ArduPilot SITL Installation](1.3-ardupilot-sitl.md)

- What is SITL and why use it
- Download and install ArduPilot
- Launch your first virtual drone

**Time:** 45 minutes

### [1.4 MAVProxy Command Line](1.4-mavproxy-basics.md)

- Control drone via commands
- Understand flight modes
- Arm, takeoff, and land

**Time:** 1 hour

### [1.5 Gazebo Simulation](1.5-gazebo-simulation.md)

- Install Gazebo Harmonic
- Integrate with ArduPilot
- Visualize your drone in 3D

**Time:** 1 hour

### [1.6 First Autonomous Mission](1.6-first-mission.md)

- Plan a waypoint mission
- Execute autonomous flight
- Analyze logs

**Time:** 1 hour

---

## Need Help?

If you get stuck:

1. Check the troubleshooting section in each tutorial
2. Search [existing issues](https://github.com/simtofly/simtofly-guide/issues)
3. [Open a new issue](https://github.com/simtofly/simtofly-guide/issues/new) with:
   - Which section you're on
   - What command failed
   - Error message (full text)
   - Your Ubuntu version

---

[← Back to Home](../index.md) | [Next: 1.1 Prerequisites →](1.1-prerequisites.md)
