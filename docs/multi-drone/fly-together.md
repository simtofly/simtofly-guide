---
title: "Control Multiple ArduPilot Drones with One ROS2 Node"
description: "Write a ROS2 Python node that arms, takes off, moves and lands three ArduPilot drones together with MAVROS, and lands them safely when something fails."
---

# 3. Fly Three Drones with One ROS2 Node

One Python node arms, takes off, moves and lands all three drones. If something goes wrong, it lands every drone it can still reach.

**Time:** 60 minutes

---

## One Shared Map

Each drone measures its position from **its own** start point. Before takeoff, all three report `x = 0, y = 0`, although they stand 5 m apart. If you send the same target to all of them, each one flies to a different place.

The code adds the start position of each drone, so all of them use one shared map:

| Drone | Says | Start position | In the shared map |
|---|---|---|---|
| drone1 | East 0 | 0 | 0 |
| drone2 | East 0 | 5 | 5 |
| drone3 | East 0 | 10 | 10 |

In simulation we know the start positions exactly. With real drones you need to measure them, usually with GPS. Normal GPS can be wrong by a few metres, so keep real drones much further apart than 5 m.

---

## Write the Fleet Code

This file holds everything the drones have in common. Section 4 uses it again.

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/multi_drone/fleet.py
```

```python
#!/usr/bin/env python3
import math
import signal
import time

import rclpy
from geometry_msgs.msg import PoseStamped, TwistStamped
from mavros_msgs.msg import State
from mavros_msgs.srv import CommandBool, CommandTOL, SetMode
from rclpy.node import Node
from rclpy.qos import qos_profile_sensor_data
from rclpy.signals import SignalHandlerOptions

# Name and start position of each drone in the shared map: (east, north) in metres
DRONES = {
    'drone1': (0.0, 0.0),
    'drone2': (5.0, 0.0),
    'drone3': (10.0, 0.0),
}
DATA_TIMEOUT = 2.0  # a drone is lost if its last position is older, in seconds


class Drone:
    """Topics and services of one drone."""

    def __init__(self, node, name, start):
        self.name = name
        self.start = start
        self.state = State()
        self.position = None  # (east, north, up) in the shared map
        self.velocity = (0.0, 0.0)  # (east, north) in m/s
        self.last_pose = 0.0  # time of the last position message
        self.orientation = None

        node.create_subscription(State, f'/{name}/state', self.on_state, 10)
        node.create_subscription(
            PoseStamped, f'/{name}/local_position/pose',
            self.on_pose, qos_profile_sensor_data)
        node.create_subscription(
            TwistStamped, f'/{name}/local_position/velocity_local',
            self.on_velocity, qos_profile_sensor_data)
        self.setpoint_pub = node.create_publisher(
            PoseStamped, f'/{name}/setpoint_position/local', 10)
        self.mode_client = node.create_client(SetMode, f'/{name}/set_mode')
        self.arm_client = node.create_client(CommandBool, f'/{name}/cmd/arming')
        self.takeoff_client = node.create_client(CommandTOL, f'/{name}/cmd/takeoff')

    def on_state(self, msg):
        self.state = msg

    def on_pose(self, msg):
        p = msg.pose.position
        self.position = (p.x + self.start[0], p.y + self.start[1], p.z)
        self.orientation = msg.pose.orientation
        self.last_pose = time.time()

    def on_velocity(self, msg):
        self.velocity = (msg.twist.linear.x, msg.twist.linear.y)

    def send_position(self, east, north, up):
        """Send a target in the shared map."""
        target = PoseStamped()
        target.header.frame_id = 'map'
        target.pose.position.x = east - self.start[0]
        target.pose.position.y = north - self.start[1]
        target.pose.position.z = float(up)
        target.pose.orientation = self.orientation  # keep current heading
        self.setpoint_pub.publish(target)


class Fleet(Node):
    """All drones together. Every step waits until all drones are done."""

    def __init__(self, node_name):
        super().__init__(node_name)
        self.drones = [Drone(self, name, start) for name, start in DRONES.items()]
        self.stop = False
        self.may_be_armed = False
        signal.signal(signal.SIGINT, self.on_ctrl_c)

    def log(self, text):
        self.get_logger().info(text)

    def on_ctrl_c(self, signum, frame):
        self.stop = True

    def spin(self):
        """Receive data for a moment, then check for Ctrl+C."""
        rclpy.spin_once(self, timeout_sec=0.05)
        if self.stop:
            self.stop = False
            raise RuntimeError('Ctrl+C')

    def wait_until(self, condition, timeout, what):
        """Wait until condition(drone) is true for every drone."""
        end = time.time() + timeout
        while True:
            waiting = [d.name for d in self.drones if not condition(d)]
            if not waiting:
                return
            if time.time() > end:
                raise RuntimeError(f'Timeout: {what} ({", ".join(waiting)})')
            self.spin()

    def hold(self, seconds):
        """Wait, but keep receiving data."""
        end = time.time() + seconds
        while time.time() < end:
            self.spin()

    def call_all(self, client_name, request):
        """Call the same service on every drone at once."""
        futures = {}
        for drone in self.drones:
            client = getattr(drone, client_name)
            if not client.wait_for_service(timeout_sec=5.0):
                raise RuntimeError(f'{client.srv_name} not available. Is MAVROS running?')
            futures[drone.name] = client.call_async(request)
        end = time.time() + 6
        while not all(f.done() for f in futures.values()) and time.time() < end:
            self.spin()
        return {name: f.result() if f.done() else None for name, f in futures.items()}

    def wait_ready(self):
        self.wait_until(lambda d: d.state.connected, 15, 'MAVROS connection')
        self.wait_until(lambda d: d.position is not None, 60, 'position data')
        self.log(f'{len(self.drones)} drones connected')

    def set_mode(self, mode):
        self.call_all('mode_client', SetMode.Request(custom_mode=mode))
        self.wait_until(lambda d: d.state.mode == mode, 5, f'mode {mode}')
        self.log(f'All in {mode}')

    def arm(self, timeout=90):
        """Arm all drones or none. ArduPilot refuses while GPS is not ready."""
        end = time.time() + timeout
        while True:
            # The state topic can be a second old, so count the drones as armed from here
            self.may_be_armed = True
            answers = self.call_all('arm_client', CommandBool.Request(value=True))
            refused = [name for name, a in answers.items() if a is None or not a.success]
            if not refused:
                self.wait_until(lambda d: d.state.armed, 5, 'armed state')
                self.log('All armed')
                return
            answers = self.call_all('arm_client', CommandBool.Request(value=False))
            self.may_be_armed = any(a is None or not a.success for a in answers.values())
            if time.time() > end:
                raise RuntimeError(f'Arming refused: {", ".join(refused)}')
            self.log(f'Not ready: {", ".join(refused)}. Trying again...')
            self.hold(3)

    def takeoff(self, altitude):
        self.log(f'Taking off to {altitude} m')
        answers = self.call_all('takeoff_client', CommandTOL.Request(altitude=float(altitude)))
        refused = [name for name, a in answers.items() if a is None or not a.success]
        if refused:
            raise RuntimeError(f'Takeoff refused: {", ".join(refused)}')
        self.wait_until(lambda d: d.position[2] > altitude - 0.5, 30, 'takeoff')
        self.log('All in the air')

    def goto(self, targets, tolerance=0.5):
        """Send every drone to its own (east, north, up) and wait for all."""
        end = time.time() + 60
        while any(math.dist(d.position, targets[d.name]) > tolerance for d in self.drones):
            if time.time() > end:
                raise RuntimeError('Timeout: goto')
            for drone in self.drones:
                drone.send_position(*targets[drone.name])
            self.hold(0.5)

    def land(self):
        """Land every drone that still answers, even if another one is lost."""
        self.log('Landing')
        reachable = []
        for drone in self.drones:
            if time.time() - drone.last_pose < DATA_TIMEOUT:
                reachable.append(drone)
            else:
                self.get_logger().error(f'{drone.name} is lost. Land it from MAVProxy')
        end = time.time() + 60
        # Done when the drone reports LAND and is disarmed. Before LAND, its state may be old
        while any(d.state.armed or d.state.mode != 'LAND' for d in reachable):
            if time.time() > end:
                self.get_logger().error('Not all drones landed. Use MAVProxy')
                return
            for drone in reachable:
                if drone.state.mode != 'LAND':
                    drone.mode_client.call_async(SetMode.Request(custom_mode='LAND'))
            self.hold(1.0)
        self.log(f'{len(reachable)} drones landed and disarmed')


def run(fleet_class, mission):
    """Start a node, fly the mission, and always land if something goes wrong."""
    # Keep ROS2 running after Ctrl+C, so the node can still send the LAND command
    rclpy.init(signal_handler_options=SignalHandlerOptions.NO)
    fleet = fleet_class()
    try:
        mission(fleet)
    except RuntimeError as error:
        signal.signal(signal.SIGINT, signal.SIG_IGN)  # a second Ctrl+C must not stop LAND
        fleet.stop = False
        fleet.get_logger().error(f'Stopped: {error}')
        if fleet.may_be_armed or any(d.state.armed for d in fleet.drones):
            fleet.land()
    finally:
        fleet.destroy_node()
        rclpy.shutdown()
```

### How It Works

- **All or none:** if one drone refuses to arm, the others are disarmed and the node tries again. Otherwise two drones would fly while the third stays on the ground.
- **Check, don't trust:** after arming, the node waits until each drone really reports `armed`.
- **Targets are repeated:** `goto` sends the target twice per second, so one lost message does not stop the mission.
- **Always land:** after Ctrl+C or an error, `land` handles every drone that still sends its position. Ctrl+C itself only sets `stop`, and `spin` ends the flight between two messages, as in 2.4.
- **Old state messages:** `may_be_armed` is set before arming, and `land` waits until each drone reports `LAND` and disarmed. This way Ctrl+C also works right after arming, when the state topic can still show the old values.

---

## Write the Flight

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/multi_drone/fly_together.py
```

```python
#!/usr/bin/env python3
from multi_drone.fleet import Fleet, run


class FlyTogether(Fleet):
    def __init__(self):
        super().__init__('fly_together')

    def move_all(self, east, north, up):
        """Move every drone by the same amount from its start position."""
        self.log(f'Moving to East={east} North={north} Up={up}')
        self.goto({d.name: (d.start[0] + east, d.start[1] + north, up)
                   for d in self.drones})
        self.log('All arrived')


def mission(fleet):
    fleet.wait_ready()
    fleet.set_mode('GUIDED')
    fleet.arm()
    fleet.takeoff(5)
    fleet.move_all(0, 15, 5)
    fleet.hold(2)
    fleet.move_all(0, 15, 8)
    fleet.hold(2)
    fleet.move_all(0, 0, 5)
    fleet.land()


def main():
    run(FlyTogether, mission)


if __name__ == '__main__':
    main()
```

---

## Register and Build

In `setup.py`:

```python
    entry_points={
        'console_scripts': [
            'fly_together = multi_drone.fly_together:main',
        ],
    },
```

```bash
cd ~/simtofly_ws/ros2_ws
colcon build --packages-select multi_drone
source install/setup.bash
```

---

## Fly

Start the drones and MAVROS as in [section 2](connect-mavros.md). **Terminal 3:**

```bash
source ~/simtofly_ws/ros2_ws/install/setup.bash
ros2 run multi_drone fly_together
```

**Expected output:**

```
[INFO] [fly_together]: 3 drones connected
[INFO] [fly_together]: All in GUIDED
[INFO] [fly_together]: All armed
[INFO] [fly_together]: Taking off to 5 m
[INFO] [fly_together]: All in the air
[INFO] [fly_together]: Moving to East=0 North=15 Up=5
[INFO] [fly_together]: All arrived
[INFO] [fly_together]: Moving to East=0 North=15 Up=8
[INFO] [fly_together]: All arrived
[INFO] [fly_together]: Moving to East=0 North=0 Up=5
[INFO] [fly_together]: All arrived
[INFO] [fly_together]: Landing
[INFO] [fly_together]: 3 drones landed and disarmed
```

![Three drones flying together](images/3_fly_together.png)

If you just started SITL, the first line can take about 40 seconds. The node waits until all drones have GPS.

---

## Test the Emergency Stop

Run it again and press **Ctrl+C** while the drones are in the air:

```
[ERROR] [fly_together]: Stopped: Ctrl+C
[INFO] [fly_together]: Landing
[INFO] [fly_together]: 3 drones landed and disarmed
```

![Ctrl+C lands all three drones](images/3_ctrl_c.png)

Test this before you write your own flights. With several drones you cannot save each one by hand.

---

## Troubleshooting

### `Timeout: position data (drone1, drone2, drone3)`

MAVROS is connected, but the drones send no position. Check `fleet.parm` in [section 1](start-three-drones.md).

### `Not ready` never stops

Read the message from that drone in the MAVROS terminal. See also [Drone Arms but Won't Take Off](../troubleshooting/drone-arms-but-wont-take-off.md).

---

[← Back: 2. Connect MAVROS](connect-mavros.md) | [Next: 4. Formation →](formation.md)
