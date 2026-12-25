---
title: "Leader-Follower Drone Formation with ROS2 and ArduPilot"
description: "Build a simple leader-follower formation with three ArduPilot drones in ROS2: follower positions, delay correction, distance checks and an RViz view."
---

# 4. Leader-Follower Formation

Drone 2 flies a square. Drones 1 and 3 follow it in a V shape. You see all three in RViz.

**Time:** 60 minutes

---

## The Idea

Each follower has a fixed place next to the leader:

| Drone | Role | Place |
|---|---|---|
| drone2 | Leader | Flies the square |
| drone1 | Follower | 5 m west and 5 m south of the leader |
| drone3 | Follower | 5 m east and 5 m south of the leader |

Five times per second the node reads where the leader **is** and sends each follower to its place.

The middle drone is the leader for a reason. The followers only move 5 m back to reach their places, so no drone has to cross the path of another one.

---

## Followers Are Always Late

If you send a follower to its exact place, it stays behind. By the time it gets there, the leader has moved on. At 2 m/s the followers were 2.4 m behind on average.

The fix is to aim a little ahead: the speed of the leader, multiplied by a lead time. The same square with four values:

| Lead time | Average error | Largest error |
|---|---|---|
| 0 s | 2.4 m | 3.2 m |
| 1.0 s | 0.8 m | 1.3 m |
| **1.5 s** | **0.5 m** | **1.3 m** |
| 2.0 s | 1.1 m | 2.1 m |

1.5 seconds was best for this simulation. A different drone or speed needs its own test. The largest errors happen at the corners, where the leader suddenly changes direction.

---

## Write the Formation Node

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/multi_drone/formation.py
```

```python
#!/usr/bin/env python3
import math
import time

from multi_drone.fleet import DATA_TIMEOUT, Fleet, run

LEADER = 'drone2'  # the middle drone, so no drone has to cross another one
# Place of each follower, measured from the leader: (east, north) in metres
FORMATION = {
    'drone1': (-5.0, -5.0),
    'drone3': (5.0, -5.0),
}
SPEED = 2.0         # leader speed in m/s
LEAD_TIME = 1.5     # aim this many seconds ahead of the leader
MIN_DISTANCE = 2.5  # stop if two drones come closer than this


class Formation(Fleet):
    def __init__(self):
        super().__init__('formation')
        self.leader = next(d for d in self.drones if d.name == LEADER)
        self.followers = [d for d in self.drones if d.name != LEADER]
        self.max_error = 0.0
        self.closest = 1000.0

    def check_safety(self):
        for drone in self.drones:
            if time.time() - drone.last_pose > DATA_TIMEOUT:
                raise RuntimeError(f'No position from {drone.name}')
        for i, a in enumerate(self.drones):
            for b in self.drones[i + 1:]:
                distance = math.dist(a.position, b.position)
                self.closest = min(self.closest, distance)
                if distance < MIN_DISTANCE:
                    raise RuntimeError(f'{a.name} and {b.name} are too close')

    def follow(self, up):
        """Send every follower to its place next to the leader."""
        for drone in self.followers:
            east, north = FORMATION[drone.name]
            place = (self.leader.position[0] + east,
                     self.leader.position[1] + north, up)
            # Followers react late, so send the place where they should be soon
            drone.send_position(
                place[0] + self.leader.velocity[0] * LEAD_TIME,
                place[1] + self.leader.velocity[1] * LEAD_TIME, up)
            self.max_error = max(self.max_error, math.dist(drone.position, place))

    def lead(self, east, north, up):
        """Move the leader slowly to a point while the others follow."""
        self.log(f'Leader to East={east} North={north}')
        begin = self.leader.position
        length = math.dist(begin[:2], (east, north))
        start_time = time.time()
        while True:
            done = min((time.time() - start_time) * SPEED / max(length, 0.1), 1.0)
            self.leader.send_position(
                begin[0] + (east - begin[0]) * done,
                begin[1] + (north - begin[1]) * done, up)
            self.follow(up)
            self.check_safety()
            if done == 1.0 and math.dist(self.leader.position, (east, north, up)) < 0.5:
                return
            if time.time() - start_time > length / SPEED + 20:
                raise RuntimeError('Timeout: leader did not arrive')
            self.hold(0.2)


def mission(fleet):
    fleet.wait_ready()
    fleet.set_mode('GUIDED')
    fleet.arm()
    fleet.takeoff(5)

    fleet.log('Going into formation')
    east, north = fleet.leader.start
    places = {LEADER: (east, north, 5)}
    for name, (d_east, d_north) in FORMATION.items():
        places[name] = (east + d_east, north + d_north, 5)
    fleet.goto(places)

    fleet.max_error = 0.0
    for corner in [(0, 20), (20, 20), (20, 0), (0, 0)]:
        fleet.lead(east + corner[0], north + corner[1], 5)
    fleet.log(f'Largest formation error: {fleet.max_error:.1f} m')
    fleet.log(f'Closest distance between drones: {fleet.closest:.1f} m')

    fleet.log('Going back to the start positions')
    fleet.goto({d.name: (*d.start, 5) for d in fleet.drones})
    fleet.land()


def main():
    run(Formation, mission)


if __name__ == '__main__':
    main()
```

`check_safety` runs five times per second. It stops the flight and lands the drones if a position is older than 2 seconds, or if two drones come closer than 2.5 m.

---

## Show the Fleet in RViz

This node draws each drone, its name and its path in the shared map:

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/multi_drone/fleet_view.py
```

```python
#!/usr/bin/env python3
import rclpy
from geometry_msgs.msg import Point, PoseStamped
from multi_drone.fleet import DRONES
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from rclpy.qos import qos_profile_sensor_data
from visualization_msgs.msg import Marker, MarkerArray

COLORS = [(1.0, 0.3, 0.3), (0.3, 1.0, 0.3), (0.3, 0.6, 1.0)]  # red, green, blue


class FleetView(Node):
    """Show every drone, its name and its path in the shared map."""

    def __init__(self):
        super().__init__('fleet_view')
        self.positions = {}
        self.paths = {name: [] for name in DRONES}
        for name in DRONES:
            self.create_subscription(
                PoseStamped, f'/{name}/local_position/pose',
                lambda msg, name=name: self.on_pose(name, msg),
                qos_profile_sensor_data)
        self.publisher = self.create_publisher(MarkerArray, '/fleet/markers', 10)
        self.create_timer(0.2, self.publish)

    def on_pose(self, name, msg):
        p, start = msg.pose.position, DRONES[name]
        point = Point(x=p.x + start[0], y=p.y + start[1], z=p.z)
        self.positions[name] = point
        self.paths[name] = (self.paths[name] + [point])[-1000:]

    def marker(self, name, number, shape, size):
        m = Marker(ns=name, id=shape, type=shape)
        m.header.frame_id = 'map'
        m.pose.orientation.w = 1.0
        m.scale.x = m.scale.y = m.scale.z = size
        m.color.r, m.color.g, m.color.b = COLORS[number % len(COLORS)]
        m.color.a = 1.0
        return m

    def publish(self):
        markers = MarkerArray()
        for number, name in enumerate(DRONES):
            if name not in self.positions:
                continue
            p = self.positions[name]
            body = self.marker(name, number, Marker.SPHERE, 1.2)
            body.pose.position = p
            text = self.marker(name, number, Marker.TEXT_VIEW_FACING, 1.3)
            text.pose.position = Point(x=p.x, y=p.y, z=p.z + 1.8)
            text.text = name
            path = self.marker(name, number, Marker.LINE_STRIP, 0.15)
            path.points = self.paths[name]
            markers.markers += [body, text, path]
        self.publisher.publish(markers)


def main():
    rclpy.init()
    try:
        rclpy.spin(FleetView())
    except (KeyboardInterrupt, ExternalShutdownException):
        pass


if __name__ == '__main__':
    main()
```

RViz settings:

```bash
mkdir ~/simtofly_ws/ros2_ws/src/multi_drone/rviz
nano ~/simtofly_ws/ros2_ws/src/multi_drone/rviz/fleet.rviz
```

```yaml
Panels:
  - Class: rviz_common/Displays
    Name: Displays
Visualization Manager:
  Class: ""
  Displays:
    - Class: rviz_default_plugins/Grid
      Name: Grid
      Enabled: true
      Cell Size: 5
      Plane Cell Count: 14
    - Class: rviz_default_plugins/MarkerArray
      Name: Fleet
      Enabled: true
      Topic:
        Value: /fleet/markers
  Global Options:
    Fixed Frame: map
    Background Color: 48; 48; 48
    Frame Rate: 30
  Tools:
    - Class: rviz_default_plugins/MoveCamera
  Views:
    Current:
      Class: rviz_default_plugins/Orbit
      Name: Current View
      Distance: 50
      Pitch: 0.7
      Yaw: 4.3
      Focal Point: {X: 6, Y: 5, Z: 3}
Window Geometry:
  Width: 1200
  Height: 800
```

Launch file for both:

```bash
nano ~/simtofly_ws/ros2_ws/src/multi_drone/launch/view.launch.py
```

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('multi_drone'), 'rviz', 'fleet.rviz')
    return LaunchDescription([
        Node(package='multi_drone', executable='fleet_view'),
        Node(package='rviz2', executable='rviz2', arguments=['-d', config]),
    ])
```

---

## Register and Build

In `setup.py`, add below the `launch` line in `data_files`:

```python
        ('share/' + package_name + '/rviz', glob('rviz/*.rviz')),
```

And the two new programs:

```python
    entry_points={
        'console_scripts': [
            'fly_together = multi_drone.fly_together:main',
            'formation = multi_drone.formation:main',
            'fleet_view = multi_drone.fleet_view:main',
        ],
    },
```

```bash
cd ~/simtofly_ws/ros2_ws
colcon build --packages-select multi_drone
source install/setup.bash
```

---

## Fly the Formation

| Terminal | Command |
|---|---|
| 1 | The three drones ([section 1](start-three-drones.md)) |
| 2 | `ros2 launch multi_drone mavros.launch.py` |
| 3 | `ros2 launch multi_drone view.launch.py` |
| 4 | `ros2 run multi_drone formation` |

Source the workspace first in terminals 2, 3 and 4:

```bash
source ~/simtofly_ws/ros2_ws/install/setup.bash
```

**Expected output of terminal 4:**

```
[INFO] [formation]: Going into formation
[INFO] [formation]: Leader to East=5.0 North=20.0
[INFO] [formation]: Leader to East=25.0 North=20.0
[INFO] [formation]: Leader to East=25.0 North=0.0
[INFO] [formation]: Leader to East=5.0 North=0.0
[INFO] [formation]: Largest formation error: 1.4 m
[INFO] [formation]: Closest distance between drones: 5.8 m
[INFO] [formation]: Going back to the start positions
[INFO] [formation]: Landing
[INFO] [formation]: 3 drones landed and disarmed
```

![Leader and followers in RViz](images/4_formation.png)

Green is the leader. Red and blue are the followers.

---

## What If One Drone Is Lost?

In this test, the MAVROS of drone 3 was stopped in flight. The node noticed it and landed the other two:

```
[ERROR] [formation]: Stopped: No position from drone3
[INFO] [formation]: Landing
[ERROR] [formation]: drone3 is lost. Land it from MAVProxy
[INFO] [formation]: 2 drones landed and disarmed
```

![Drone 3 is lost and the other two land](images/4_lost_drone.png)

Drone 3 no longer receives commands from ROS2, so it stays in the air at its last target. MAVProxy has its own connection. Land it from there:

```bash
vehicle 3
mode LAND
```

---

## Fly More Than Three Drones

Four things must match: the simulator, the launch file, the start positions and the formation. This example uses five drones.

**1. Simulator:** use `-n 5` instead of `-n 3` in the `sim_vehicle.py` command.

**2. `mavros.launch.py`:** add the new numbers. The ports 5792 and 5802 follow from them.

```python
    for number in (1, 2, 3, 4, 5):
```

**3. `fleet.py`:** add the start positions, 5 m apart as in the simulator.

```python
DRONES = {
    'drone1': (0.0, 0.0),
    'drone2': (5.0, 0.0),
    'drone3': (10.0, 0.0),
    'drone4': (15.0, 0.0),
    'drone5': (20.0, 0.0),
}
```

**4. `formation.py`:** make the middle drone the leader and give every follower a place.

```python
LEADER = 'drone3'
FORMATION = {
    'drone1': (-10.0, -10.0),
    'drone2': (-5.0, -5.0),
    'drone4': (5.0, -5.0),
    'drone5': (10.0, -10.0),
}
```

Build again, then restart the simulator, MAVROS and RViz:

```bash
cd ~/simtofly_ws/ros2_ws
colcon build --packages-select multi_drone
source install/setup.bash
```

`fly_together` needs no other change. In RViz the three colors repeat, so use the names to tell the drones apart.

Five drones flew both programs in simulation, with a largest formation error of 1.3 m. More than five is not tested. Add a few at a time and watch the CPU and memory of your computer.

---

## Before You Try This with Real Drones

This section is tested in simulation only. Real drones need more than this code:

- Accurate positions, for example RTK GPS. Normal GPS is not good enough for 5 m spacing
- A radio link that you have tested at the full distance
- A pilot with an RC transmitter for each drone
- ArduPilot failsafes and a geofence on every drone

---

## Try It Yourself

- Change `FORMATION` to a line or a wider V
- Set `LEAD_TIME = 0` and watch the followers fall behind in RViz
- Change the corners in `mission` to a triangle. Check that no paths cross

---

## Troubleshooting

### `drone1 and drone2 are too close`

Your new formation or path brings two drones closer than `MIN_DISTANCE`. Change the places, not the limit.

### RViz is empty

Start MAVROS before RViz, and check that both terminals have sourced the workspace.

---

[← Back: 3. Fly Together](fly-together.md) | [Next: 5. Gazebo →](gazebo.md)
