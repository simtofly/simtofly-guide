---
title: "MAVROS with Multiple Drones in ROS2 Humble"
description: "Connect several ArduPilot SITL drones to ROS2 Humble with one MAVROS per drone, separate namespaces and one launch file, without the high CPU load."
---

# 2. Connect Each Drone to Its Own MAVROS

Every drone gets its own MAVROS and its own topic names: `/drone1/state`, `/drone2/state` and `/drone3/state`.

**Time:** 45 minutes

---

## Two Mistakes to Avoid

Both happened while testing this section.

### Sharing one MAVProxy connection

In 2.2, MAVROS received its data through MAVProxy. With three drones, MAVProxy sends the messages of **all** drones to **every** MAVROS. The answers get mixed up: the node was told that drone 2 had armed, but it had not.

So here every MAVROS connects directly to its own drone.

### Loading every plugin three times

MAVROS has more than 50 plugins, and most are not needed here. Measured on a 16-core laptop with three MAVROS running:

| Plugins | CPU for one MAVROS | Answer time of a service |
|---|---|---|
| All | More than 200% (over 2 full cores) | Often several seconds |
| Only the 5 we need | About 1% | About 0.01 seconds |

Slow answers are dangerous here, because ArduPilot disarms after 10 seconds on the ground.

---

## Create the Package

The Phase 2 package stays as it is. The code for several drones goes into a new one:

```bash
cd ~/simtofly_ws/ros2_ws/src
ros2 pkg create --build-type ament_python multi_drone --dependencies rclpy geometry_msgs mavros_msgs visualization_msgs
mkdir multi_drone/launch
```

---

## Write the Launch File

One launch file starts all three:

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/launch/mavros.launch.py
```

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node

# Only the MAVROS plugins this section needs. All of them, three times, is too much work.
PLUGINS = ['sys_status', 'sys_time', 'command', 'local_position', 'setpoint_position']


def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('mavros'), 'launch', 'apm_config.yaml')
    drones = []
    for number in (1, 2, 3):
        port = 5762 + 10 * (number - 1)  # own connection to each drone
        drones.append(Node(
            package='mavros', executable='mavros_node',
            namespace=f'drone{number}', output='screen',
            parameters=[config, {
                'fcu_url': f'tcp://127.0.0.1:{port}',
                'tgt_system': number,
                'plugin_denylist': ['*'],
                'plugin_allowlist': PLUGINS,
            }]))
    return LaunchDescription(drones)
```

- `fcu_url`: the port of this drone, 5762, 5772 or 5782
- `tgt_system`: the system ID of this drone
- `namespace`: the first part of every topic name

---

## Register and Build

In `~/simtofly_ws/ros2_ws/src/multi_drone/setup.py`, add this as the first line:

```python
from glob import glob
```

And this line in `data_files`, below the `package.xml` line:

```python
        ('share/' + package_name + '/launch', glob('launch/*.launch.py')),
```

```bash
cd ~/simtofly_ws/ros2_ws
colcon build --packages-select multi_drone
source install/setup.bash
```

---

## Run It

**Terminal 1:** the three drones, as in [section 1](start-three-drones.md).

**Terminal 2:**

```bash
source ~/simtofly_ws/ros2_ws/install/setup.bash
ros2 launch multi_drone mavros.launch.py
```

Look for one line for each drone:

```
[drone1.mavros]: CON: Got HEARTBEAT, connected. FCU: ArduPilot
[drone2.mavros]: CON: Got HEARTBEAT, connected. FCU: ArduPilot
[drone3.mavros]: CON: Got HEARTBEAT, connected. FCU: ArduPilot
```

![MAVROS connected to all three drones](images/2_mavros.png)

**Terminal 3:** check that the position arrives:

```bash
ros2 topic hz /drone2/local_position/pose
```

It should show about 10 messages per second. Press Ctrl+C to stop.

---

## Check That Commands Reach the Right Drone

Change the mode of drone 3 only:

```bash
ros2 service call /drone3/set_mode mavros_msgs/srv/SetMode "{base_mode: 0, custom_mode: 'GUIDED'}"
```

After two seconds, compare drone 2 and drone 3:

```bash
ros2 topic echo /drone2/state --field mode --once
ros2 topic echo /drone3/state --field mode --once
```

```
STABILIZE
---
GUIDED
---
```

![Only drone 3 changed to GUIDED](images/2_check_mode.png)

Do this check every time you add a drone. With real drones, a command that reaches the wrong one is a serious problem.

---

## Troubleshooting

### `connected: false` for one drone

Its port or system ID is wrong, or an old MAVROS is still using the port. Stop all of them with Ctrl+C and start the launch file again.

### Connected, but no position

Check that `fleet.parm` is in the `sim_vehicle.py` command. It turns on the position messages for this port.

---

[← Back: 1. Start Three Drones](start-three-drones.md) | [Next: 3. Fly Together →](fly-together.md)
