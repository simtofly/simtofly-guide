---
title: "MAVROS Shows connected: false with ArduPilot and ROS2"
description: "MAVROS says connected: false or the /mavros/state topic is missing? Find the cause from one line in the MAVROS log. Tested with ArduPilot SITL and ROS2 Humble."
---

# MAVROS Shows connected: false

MAVROS starts without a clear error, but `/mavros/state` shows `connected: false`, or the topic does not exist at all.

**The MAVROS terminal already tells you why.** You only need to know which line to look for.

---

## What a Good Start Looks Like

```bash
ros2 launch mavros apm.launch namespace:=mavros fcu_url:=udp://:14550@127.0.0.1:14555
```

These lines appear between many others:

```
link[1000] opened successfully
link[1000] detected remote address 1.1
CON: Got HEARTBEAT, connected. FCU: ArduPilot
```

| Line | Meaning |
|---|---|
| `link[1000] opened` | The port is open. The drone may still be missing |
| `link[1000] detected remote address 1.1` | Data arrives from system 1, the drone |
| `Got HEARTBEAT, connected` | MAVROS accepted this drone |

`link[1001] ... 1.191` is MAVROS itself, not the drone.

---

## Find Your Cause

| What you see | Cause |
|---|---|
| `link[1000] opened`, but no `link[1000] detected remote address` | [No data arrives](#no-data-arrives) |
| `detected remote address 1.1`, but no `HEARTBEAT` line | [Wrong system ID](#wrong-system-id) |
| `serial:open: No such file or directory` | [No address given](#no-address-given) |
| `udp:bind: Address already in use` | [Another program uses the port](#another-program-uses-the-port) |
| `GeographicLib exception` and `process has died` | [Map data missing](#map-data-missing) |
| `HEARTBEAT` line is there, but no `/mavros/state` topic | [Topics have another name](#topics-have-another-name) |
| It was `true` before | [Connection lost](#connection-lost) |

---

## No Data Arrives

MAVROS listens, but nothing is sent to its port. Check in this order:

**1. Is SITL running?** The MAVProxy terminal must show a prompt such as `STABILIZE>`.

**2. Is it the right port?** `sim_vehicle.py` sends the drone data to port 14550. With `udp://:14560@...`, MAVROS opens the port without an error and waits forever.

**3. Is another MAVROS running?**

```bash
pgrep -af mavros_node
```

This must show one line. Two MAVROS can both open port 14550 without an error, but only one gets the data. Close the old one with Ctrl+C in its terminal.

**4. Did you use `tcp://127.0.0.1:5760`?** MAVProxy already uses this connection. MAVROS shows `opened successfully` and then receives nothing. Use the UDP address above, or the second port of the simulator:

```bash
ros2 launch mavros apm.launch namespace:=mavros fcu_url:=tcp://127.0.0.1:5762
```

---

## Wrong System ID

The data arrives, but MAVROS waits for another drone. The number in `remote address 1.1` is the drone: here it is system 1. Give MAVROS the same number:

```bash
ros2 launch mavros apm.launch namespace:=mavros fcu_url:=udp://:14550@127.0.0.1:14555 tgt_system:=1
```

This happens often with several drones. See [Connect MAVROS](../multi-drone/connect-mavros.md) in the Multi-Drone section.

---

## No Address Given

```
link[1000] open failed: DeviceError:serial:open: No such file or directory
```

Without `fcu_url`, MAVROS looks for a flight controller on the USB port `/dev/ttyACM0`. For SITL, always give the address. Check the spelling too: it is `fcu_url:=`, with a colon and an equals sign.

---

## Another Program Uses the Port

```
link[1000] open failed: DeviceError:udp:bind: Address already in use
```

Find the program:

```bash
ss -lunp | grep 14550
```

A ground station such as QGroundControl also uses port 14550. Close it, or send the data to a second port from the MAVProxy terminal and use that one for MAVROS:

```
output add 127.0.0.1:14560
```

```bash
ros2 launch mavros apm.launch namespace:=mavros fcu_url:=udp://:14560@127.0.0.1:14565
```

---

## Map Data Missing

```
UAS: GeographicLib exception: File not readable ... egm96-5.pgm
[ERROR] [mavros_node-1]: process has died
```

MAVROS stops at once, so there are no topics. Install the data and start MAVROS again:

```bash
sudo /opt/ros/humble/lib/mavros/install_geographiclib_datasets.sh
```

---

## Topics Have Another Name

MAVROS is connected, but this appears:

```
WARNING: topic [/mavros/state] does not appear to be published yet
```

Look for the real name:

```bash
ros2 topic list | grep state
```

**If it shows `/state`:** you have MAVROS 2.15.1 or newer and started it without `namespace:=mavros`. Older versions added `/mavros` by themselves, so many examples online leave it out. Start MAVROS again with the command at the top of this page.

**If it shows nothing:** compare this in both terminals. The value must be the same, or empty in both:

```bash
echo $ROS_DOMAIN_ID
```

---

## Connection Lost

When the drone stops sending, `connected` changes to `false` after 10 seconds. If you start SITL again, MAVROS connects by itself.

Do not check this with `--once`. MAVROS keeps old state messages for new subscribers, so `--once` can show `true` after the connection is lost. Watch the topic instead and read the last line:

```bash
ros2 topic echo /mavros/state --field connected
```

---

## What We Tested

We caused each problem on purpose with ArduCopter 4.5.7 in SITL and ROS2 Humble:

| Case | Result |
|---|---|
| SITL not running | `connected: false`, no `remote address` line |
| Wrong UDP port | Same |
| TCP port 5760 while MAVProxy uses it | Same |
| TCP port 5762 | `connected: true` |
| `tgt_system:=2` for drone 1 | `remote address 1.1`, never connected |
| No `fcu_url` | `serial:open` error |
| Port taken by another program | `bind` error |
| Second port with `output add` | `connected: true` |
| Map data not readable | MAVROS stopped |
| Different `ROS_DOMAIN_ID` | Topic not found |
| MAVROS 2.17 without `namespace:=mavros` | Topics without `/mavros` |
| SITL stopped during use | `false` after 10 seconds |

Tested with MAVROS 2.14, and the case without `namespace:=mavros` with 2.17. Not tested with a real flight controller or with QGroundControl.

---

[MAVROS Setup, step by step →](../phase-2-ros2/2.2-mavros-setup.md)
