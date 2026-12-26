---
title: "Multi-Drone Simulation with ArduPilot and ROS2"
description: "Fly three ArduPilot drones from one ROS2 Python node in simulation: several SITL drones, one MAVROS each, a leader with two followers, and RViz."
---

# Multi-Drone Simulation with ArduPilot and ROS2

In Phase 2 one Python node flew one drone. Here one node flies three: first side by side, then as a leader with two followers. Everything runs on your computer.

**Finished code:** [simtofly-ros2 on GitHub](https://github.com/simtofly/simtofly-ros2). Build it yourself first; you will learn more. Use the repository to compare, or to run the flights quickly.

![Three simulated drones flying a leader-follower formation in RViz](images/4_formation.png)

---

## What You'll Build

| Section | What you get | Time |
|---------|--------------|------|
| [1. Start Three Drones](start-three-drones.md) | Three simulated drones on one map | 30 min |
| [2. Connect MAVROS](connect-mavros.md) | ROS2 topics for `drone1`, `drone2` and `drone3` | 45 min |
| [3. Fly Together](fly-together.md) | One node that takes off, moves and lands all three | 60 min |
| [4. Formation](formation.md) | A leader with two followers, shown in RViz | 60 min |
| [5. Gazebo](gazebo.md) (optional) | The same flights in a 3D world | 30 min |

**Total time:** 3-4 hours

---

## Prerequisites

- Phase 1 complete up to [1.4 MAVProxy](../phase-1-simulation/1.4-mavproxy-basics.md)
- Phase 2 complete up to [2.4 Arm, Take Off and Fly](../phase-2-ros2/2.4-controlling-drone.md)
- [2.6 RViz](../phase-2-ros2/2.6-rviz-visualization.md) helps for the last section

Sections 1 to 4 don't need Gazebo. SITL and RViz are enough, and they keep the computer load low. Section 5 adds the 3D view.

---

## How It Fits Together

```
SITL drone 1 ── port 5762 ── MAVROS /drone1 ──┐
SITL drone 2 ── port 5772 ── MAVROS /drone2 ──┼── your node ── RViz
SITL drone 3 ── port 5782 ── MAVROS /drone3 ──┘
```

MAVProxy is connected to all three at the same time. You use it for the map, and to take over if your node stops.

---

[← Back to Home](../index.md) | [Next: 1. Start Three Drones →](start-three-drones.md)
