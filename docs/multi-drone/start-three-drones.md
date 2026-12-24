---
title: "Run Multiple ArduPilot SITL Drones at Once"
description: "Start three ArduPilot SITL drones with one sim_vehicle.py command, each with its own ID, port and start position, and control them from MAVProxy."
---

# 1. Start Three Drones in ArduPilot SITL

One command starts three simulated drones, each with its own ID, port and start position.

**Time:** 30 minutes

---

## What Each Drone Needs

| | Drone 1 | Drone 2 | Drone 3 |
|---|---|---|---|
| System ID | 1 | 2 | 3 |
| Start position | 0 m | 5 m east | 10 m east |
| Port for MAVProxy | 5760 | 5770 | 5780 |
| Port for MAVROS | 5762 | 5772 | 5782 |

The system ID is the number inside every MAVLink message that says which drone it belongs to. Two drones with the same ID cannot be told apart.

---

## Create a Folder and a Parameter File

Every drone saves its own settings and logs, so give them a separate folder:

```bash
mkdir -p ~/simtofly_ws/multi_sim
cd ~/simtofly_ws/multi_sim
nano fleet.parm
```

```
SR1_EXT_STAT 2
SR1_EXTRA1 10
SR1_POSITION 10
```

These lines tell each drone to send its position 10 times per second on the MAVROS port. Without them, that port sends no position until something asks for it.

---

## Start the Drones

```bash
cd ~/simtofly_ws/multi_sim
sim_vehicle.py -v ArduCopter -n 3 --auto-sysid --auto-offset-line 90,5 -L CMAC --add-param-file=$PWD/fleet.parm --map --console
```

| Option | Meaning |
|---|---|
| `-n 3` | Start three drones |
| `--auto-sysid` | Give them the IDs 1, 2 and 3 |
| `--auto-offset-line 90,5` | Place them in a line: direction 90° (east), 5 m apart |
| `-L CMAC` | Start location. The line option needs one |
| `--add-param-file` | Use the file you just made |

Three small ArduCopter windows open, together with the map and the console. On the map the drones cover each other at first. Zoom in on them with the mouse wheel until you see all three.

![Three simulated drones in a line on the MAVProxy map](images/1_three_drones.png)

---

## Control One Drone

MAVProxy sends your commands to one drone at a time. Choose drone 2 and wait until the console shows `EKF3 IMU0 is using GPS`. This takes about 40 seconds after the start:

```bash
vehicle 2
```

```bash
mode GUIDED
arm throttle
takeoff 5
```

Only drone 2 climbs. Land it again:

```bash
mode LAND
```

![Only drone 2 takes off after choosing it in MAVProxy](images/1_vehicle_2.png)

Remember `vehicle` and `mode LAND`. This is how you land a drone by hand if your own code stops.

---

## Troubleshooting

### `location needed for auto-offset-line`

Add `-L CMAC` to the command.

### Only one drone is on the map

The other two are probably hidden behind it. Zoom in. If they are still at the same place, check that `--auto-offset-line 90,5` is in the command.

### A second `sim_vehicle.py` stops the first one

This is normal. At the start, `sim_vehicle.py` closes every ArduCopter that is already running. Start all drones with one command.

---

[← Back to Overview](README.md) | [Next: 2. Connect MAVROS →](connect-mavros.md)
