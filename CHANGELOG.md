# Changelog

**Author:** [Sidharth Mohan Nair](https://github.com/sidharthmohannair)

## 2026-12-23 – Phase 2: 2.1 updated; 2.2 to 2.7 added

MAVROS steps tested in SITL with ArduCopter 4.5.7 and MAVROS 2.14.0.

- 2.1: explanations use drone examples; `ros2 --version` replaced (it does not exist); real node names and `colcon build` output; repository key fix matches the install step; diagram titles no longer overlap
- 2.2: new MAVROS setup tutorial with outputs from a real run
- 2.3: first ROS2 package and telemetry node, with the QoS setting MAVROS needs
- 2.4: flight control node (arm, takeoff, three points, land, safe stop with Ctrl+C), flown in SITL
- 2.5: mission node with a YAML file, file check and low battery return, flown in SITL
- 2.6: path, waypoint markers, RViz settings and launch file
- 2.7: recording, replay and CSV export
- Screenshots added to 2.1 to 2.7, taken while following the pages step by step with `sim_vehicle.py`, map and console
- 1.6: mission screenshots retaken with the corrected file
- README and home page: Phase 2 marked complete, old dates removed, untested hardware claims removed
- Bullet lists that showed as one paragraph on the website fixed on all pages; broken links fixed
- 2.1 to 2.7 added to the website menu

## 2026-12-23 – Phase 1 corrections

Flight behaviour re-tested in SITL with ArduCopter 4.5.7.

- 1.3: check out Copter-4.5.7 and update submodules before installing dependencies; expected outputs match the real ones
- 1.4: auto-disarm is 10 seconds, not 30 (text and arming screenshot label); set `rc 3 1500` before LOITER; correct `mode` output; mode names are not case-sensitive; console altitude is positive
- 1.6: RTL is command 20 and LAND is 21 (they were swapped); east side of the square is now 30 m; real `wp list` output; RTL altitude explained
- Phase 1 overview: Gazebo Harmonic, not Garden
- Diagrams: RTL altitude text in the flight modes chart and mission state flow
- Emoji markers removed from the Phase 1 tutorials
