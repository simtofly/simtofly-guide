# Changelog

**Author:** [Sidharth Mohan Nair](https://github.com/sidharthmohannair)

## 2026-12-26 – Link to the finished code

- README, home page, Phase 2 and Multi-Drone overviews: link to the new `simtofly-ros2` repository

## 2026-12-26 – MAVROS 2.15.1 and newer

- 2.2, 2.3 and the Phase 2 overview: the MAVROS command now has `namespace:=mavros`. Since version 2.15.1, MAVROS no longer uses `/mavros` by default, so a new installation did not have the topics used in this guide. Tested with MAVROS 2.14 and 2.17
- New troubleshooting page: MAVROS shows `connected: false`, with every cause tested in simulation

## 2026-12-26 – Ctrl+C right after arming

- 2.4 and 2.5: important fix. If Ctrl+C came just as the drone was armed, the node could end without LAND, and the drone took off and stayed in the air. The node now lands it in this case too. **If you copied the code earlier, copy `flight_control.py` and `mission_node.py` again**
- Multi-Drone: same fix in `fleet.py`. There the drones stayed armed on the ground for about 10 seconds
- A second Ctrl+C no longer stops the landing. Tested in simulation

## 2026-12-25 – Three drones in Gazebo

- New Multi-Drone section 5: three ArduPilot drones in one Gazebo world, flown with the unchanged ROS2 code. Tested in simulation
- 2.5: `mission_node` shows a clear message when the mission file is empty or not written correctly
- Phase 3 and Phase 4 removed from the website menu until they have content

## 2026-12-25 – Throttle before arming

- 1.4: send `rc 3 1000` before arming a second time. Without it, arming fails with `Throttle (RC3) is not neutral`
- 1.6: command order in the direct AUTO method corrected. The old order did not arm
- 2.5: note added that the low battery test needs SITL without Gazebo

## 2026-12-24 – Multi-Drone section

- New section: start three SITL drones, connect one MAVROS per drone, fly them together, leader-follower formation in RViz, steps for more drones. Tested in simulation with three and five drones
- 2.4 and 2.5: Ctrl+C handling made safer. Before, Ctrl+C at a bad moment could stop the node from receiving data, so it could not confirm the landing

## 2026-12-24 – Phase 1 shortened, search titles added

- 1.1 to 1.6: repeated and filler sections removed; all screenshots and working commands kept
- 1.1: Phase 1 time is 4-6 hours, as on the other pages; WSL2 and Ubuntu 24.04 marked as not tested
- 1.3: wrong folder in the compiler error fix corrected
- 1.4: wait for the GPS after launch (about 40 seconds in our test)
- 1.5: Gazebo Harmonic and Garden support status corrected
- 1.6: distance per degree of longitude corrected for the SITL start point; mission items in the log are `CMD`, not `MISSION`
- Every page has its own search title and description; page addresses are unchanged
- Link previews with title and picture added for shared pages
- README and home page shortened
- Video of the ROS2 mission added to 2.6, the home page and the README
- Pictures added to Phase 1 on the home page and in the README; new picture for link previews
- New Troubleshooting section with the first page: drone arms but won't take off from ROS2, each case tested in SITL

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
