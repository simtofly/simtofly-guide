---
title: "ArduPilot Drone Arms but Won't Take Off from ROS2"
description: "Your ArduPilot drone arms from ROS2 and MAVROS but stays on the ground? Send the takeoff command before any position. Causes, checks and tested fix."
---

# Drone Arms but Won't Take Off from ROS2

Your ROS2 code runs without errors. The motors arm, the drone stays on the ground, and about 10 seconds later it disarms. The same drone takes off normally from MAVProxy.

**Most likely cause:** the code sends a position, but never sends the takeoff command. ArduPilot does not take off from a position setpoint.

---

## Quick Fix

Use this order:

1. Wait until GPS is ready
2. Change to GUIDED mode
3. Arm
4. **Call the takeoff service**
5. Wait until the drone is in the air
6. Send positions

Try it from the terminal first, with SITL and MAVROS running ([2.2 MAVROS Setup](../phase-2-ros2/2.2-mavros-setup.md)):

```bash
ros2 service call /mavros/set_mode mavros_msgs/srv/SetMode "{base_mode: 0, custom_mode: 'GUIDED'}"
```

Then arm and take off together, so the drone does not disarm in between:

```bash
ros2 service call /mavros/cmd/arming mavros_msgs/srv/CommandBool "{value: true}" && \
ros2 service call /mavros/cmd/takeoff mavros_msgs/srv/CommandTOL "{altitude: 5.0}"
```

**Expected output:**

```
mavros_msgs.srv.CommandBool_Response(success=True, result=0)
mavros_msgs.srv.CommandTOL_Response(success=True, result=0)
```

If the drone climbs now, ArduPilot and MAVROS are fine and the problem is the order in your code.

---

## What We Tested

Each case was run in SITL with the same drone and a 5 m target:

| What the code did | Result |
|---|---|
| Armed, then only sent positions | Stayed at 0 m, disarmed after 10 seconds |
| Called takeoff after the drone had disarmed | `success=False, result=4` |
| Called takeoff in STABILIZE mode | `success=False, result=4` |
| Armed before GPS was ready | `success=False, result=4`, never armed |
| GUIDED, arm, takeoff | Climbed to 5 m |

`result=4` means ArduPilot refused the command.

---

## Fix It in Python

This is the working order from [2.4 Arm, Take Off and Fly from ROS2](../phase-2-ros2/2.4-controlling-drone.md), where you find the complete node:

```python
node.set_mode('GUIDED')
node.arm()
node.takeoff(5)       # service /mavros/cmd/takeoff, waits until the drone is up
node.hold(3)
node.goto(5, 5, 5)    # topic /mavros/setpoint_position/local
```

Many examples online send positions all the time and never call takeoff. They are usually written for PX4 and its OFFBOARD mode, which works differently.

---

## Still on the Ground?

### The drone never arms

Look at the MAVROS terminal or the MAVProxy console. This message means GPS is not ready yet:

```
Arm: Need Position Estimate
```

After starting SITL, wait for this line. It took about 40 seconds in our tests:

```
EKF3 IMU0 is using GPS
```

In your code, repeat the arm call every 2 seconds until it returns `success=True`. Do not turn off the arming checks: they tell you what is wrong.

### The mode did not change

`mode_sent=True` only means that MAVROS sent the request. In our tests it was also returned when the drone stayed in STABILIZE. Check the real mode:

```bash
ros2 topic echo /mavros/state --field mode
```

It must show `GUIDED` before you arm. The topic updates about once per second. Press Ctrl+C to stop.

### Takeoff comes too late

ArduPilot disarms after 10 seconds on the ground (parameter `DISARM_DELAY`). Call takeoff right after arming. If the drone has already disarmed, arm it again first.

### It disarms at once, not after 10 seconds

This is a different problem, often a failsafe. Read the message just before `Disarming motors` in the MAVProxy console.

---

**Tested with:** ArduCopter 4.5.7 in SITL, ROS2 Humble and MAVROS 2.14. Not tested on a real drone. If you have this problem on real hardware, remove the propellers before you look for the cause.

---

[Full lesson: 2.4 Arm, Take Off and Fly from ROS2 →](../phase-2-ros2/2.4-controlling-drone.md)
