---
title: "Three ArduPilot Drones in Gazebo Harmonic with ROS2"
description: "Run three ArduPilot SITL drones in one Gazebo Harmonic world: one model and one port per drone, then fly the same ROS2 formation in 3D."
---

# 5. See the Drones in Gazebo

The same three drones and the same Python code, now in a 3D world. This section is optional. It needs Gazebo from [1.5](../phase-1-simulation/1.5-gazebo-simulation.md) and more computer power than RViz.

**Time:** 30 minutes

![Three drones flying in formation in Gazebo](images/5_gazebo_formation.png)

---

## One Port per Drone

Gazebo and ArduPilot exchange data for every drone on its own port. The Iris model always uses 9002, so three copies of it would all talk to drone 1. ArduPilot adds 10 for each drone, and the models must match:

| | Drone 1 | Drone 2 | Drone 3 |
|---|---|---|---|
| Model | `iris_1` | `iris_2` | `iris_3` |
| Port to Gazebo | 9002 | 9012 | 9022 |
| Position in the world | x = 0 | x = 5 | x = 10 |
| Port for MAVROS | 5762 | 5772 | 5782 |

---

## Make Three Models

```bash
cd ~/simtofly_ws/multi_sim
mkdir -p models
for i in 1 2 3; do
  cp -r ~/simtofly_ws/ardupilot_gazebo/models/iris_with_ardupilot models/iris_$i
  sed -i "s/<fdm_port_in>9002</<fdm_port_in>$((8992 + 10 * i))</" models/iris_$i/model.sdf
done
grep fdm_port_in models/iris_*/model.sdf
```

```
models/iris_1/model.sdf:      <fdm_port_in>9002</fdm_port_in>
models/iris_2/model.sdf:      <fdm_port_in>9012</fdm_port_in>
models/iris_3/model.sdf:      <fdm_port_in>9022</fdm_port_in>
```

---

## Make the World

Copy the runway world from 1.5 and open the copy:

```bash
cp ~/simtofly_ws/ardupilot_gazebo/worlds/iris_runway.sdf three_drones.sdf
nano three_drones.sdf
```

At the end of the file, find this drone and delete it:

```xml
    <include>
      <uri>model://iris_with_gimbal</uri>
      <pose degrees="true">0 0 0.195 0 0 90</pose>
    </include>
```

Put these three in its place:

```xml
    <include>
      <uri>model://iris_1</uri>
      <name>drone1</name>
      <pose degrees="true">0 0 0.195 0 0 90</pose>
    </include>

    <include>
      <uri>model://iris_2</uri>
      <name>drone2</name>
      <pose degrees="true">5 0 0.195 0 0 90</pose>
    </include>

    <include>
      <uri>model://iris_3</uri>
      <name>drone3</name>
      <pose degrees="true">10 0 0.195 0 0 90</pose>
    </include>
```

The first number of `pose` is the position to the east. It is the same 0, 5 and 10 m as in `DRONES` in `fleet.py`.

---

## Make the Parameter File

```bash
cp fleet.parm gazebo.parm
nano gazebo.parm
```

Add these two lines. They tell ArduPilot that the Iris is a quadcopter in X shape:

```
FRAME_CLASS 1
FRAME_TYPE 1
```

---

## Start Everything

**Terminal 1: Gazebo**

```bash
cd ~/simtofly_ws/multi_sim
export GZ_SIM_RESOURCE_PATH=$PWD/models:$GZ_SIM_RESOURCE_PATH
gz sim -v4 -r three_drones.sdf
```

Drones 2 and 3 stand behind drone 1 at first. Turn the view with the mouse until you see all three. The speed at the bottom right stays near 25% until ArduPilot is connected.

**Terminal 2: ArduPilot**

```bash
cd ~/simtofly_ws/multi_sim
sim_vehicle.py -v ArduCopter -f JSON -n 3 --auto-sysid --add-param-file=$PWD/gazebo.parm --map --console
```

Two things are different from [section 1](start-three-drones.md):

- `-f JSON` takes the movement of the drones from Gazebo.
- `--auto-offset-line` is gone, because the world file already places the drones.

**Terminal 3: MAVROS**

```bash
ros2 launch multi_drone mavros.launch.py
```

**Terminal 4: fly**

```bash
ros2 run multi_drone fly_together
```

![Three drones in the air in Gazebo](images/5_gazebo_air.png)

After they have landed, fly the formation:

```bash
ros2 run multi_drone formation
```

```
[formation]: Leader to East=5.0 North=0.0
[formation]: Largest formation error: 1.4 m
[formation]: Closest distance between drones: 6.0 m
[formation]: Going back to the start positions
[formation]: Landing
[formation]: 3 drones landed and disarmed
```

The Python code did not change. It only talks to MAVROS, so it does not know which simulator is behind it.

---

## Troubleshooting

### `PANIC: Failed to load defaults`

You used `-f gazebo-iris` as in 1.5. In Copter 4.5.7, `sim_vehicle.py` builds a wrong path for its second settings file when it starts several drones. Use `-f JSON` and the two `FRAME` lines.

### The speed stays near 25%

Gazebo is waiting for a drone that is not connected. Check that three ArduCopter windows are open and that the three ports in the models are different.

### `Unable to find uri[model://iris_1]`

Gazebo does not know your `models` folder. Run the `export` line in the same terminal, inside `~/simtofly_ws/multi_sim`.

### Gazebo is slow with three drones

Close RViz and the map. The code also works without the Gazebo window: `gz sim -s -r three_drones.sdf`.

---

[← Back: 4. Formation](formation.md) | [Back to Overview](README.md)
