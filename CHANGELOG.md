# Changelog

**Author:** [Sidharth Mohan Nair](https://github.com/sidharthmohannair)

## 2026-12-23 – Phase 1 corrections

Flight behaviour re-tested in SITL with ArduCopter 4.5.7.

- 1.3: check out Copter-4.5.7 and update submodules before installing dependencies; expected outputs match the real ones
- 1.4: auto-disarm is 10 seconds, not 30 (text and arming screenshot label); set `rc 3 1500` before LOITER; correct `mode` output; mode names are not case-sensitive; console altitude is positive
- 1.6: RTL is command 20 and LAND is 21 (they were swapped); east side of the square is now 30 m; real `wp list` output; RTL altitude explained
- Phase 1 overview: Gazebo Harmonic, not Garden
- Diagrams: RTL altitude text in the flight modes chart and mission state flow
- Emoji markers removed from the Phase 1 tutorials
