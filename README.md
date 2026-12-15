# Maze Navigation and Item Collection in Gazebo

A simulated TurtleBot3 Waffle Pi that solves a maze, finds and collects a red item, and drives out the exit with no human input. Built for CSCI 585 (Fall 2026) by Jesse Ortiz and Hyesung Bae.

The same mission runs in two navigation modes:

- **Reactive:** a right-hand wall follower on the LIDAR, with a camera-guided approach to the item.
- **Planned:** Nav2 on a saved Cartographer map, localized with AMCL.

## How it works

1. **Follow walls:** keep the right wall at 0.45 m using the LIDAR.
2. **Approach:** when the camera sees red, steer toward the item until it is centred and 0.30 m away.
3. **Collect:** remove the item with Gazebo's `/delete_entity` service.
4. **Exit:** keep following walls; stop when more than half the LIDAR beams see open space.

| Node | Job |
|---|---|
| `item_detector` | Finds the red item in each camera frame (HSV threshold, largest blob) and publishes `/item/detection` |
| `mission_node` | Runs the state machine, drives the robot (reactive mode) or sends Nav2 goals (planned mode), and logs each run to CSV |

## Requirements

- Ubuntu 22.04 (native, or WSL2 on Windows 11 with WSLg)
- ROS 2 Humble
- Gazebo Classic 11
- TurtleBot3 packages, Nav2, Cartographer, OpenCV and `cv_bridge`

Set the robot model in every terminal (or add it to `~/.bashrc`):

```bash
export TURTLEBOT3_MODEL=waffle_pi
```

## Setup

```bash
make deps    # once: installs Gazebo, TurtleBot3, Nav2, Cartographer, cv_bridge
make build   # builds the maze_collector package
```

## Running

Start the simulator in one terminal:

```bash
make sim
```

Then start a mission in a second terminal:

```bash
make mission       # reactive wall-follower mode
make nav-mission   # Nav2 mode, using maps/maze_map4.yaml
```

To watch what the detector sees:

```bash
ros2 run rqt_image_view rqt_image_view /item/debug_image
```

The mission deletes the item, so restart `make sim` before each new run.

## Tests and metrics

```bash
make prototype   # 2D Python prototype, no ROS needed
make detector    # offline detector test on saved frames
make sil         # compiled mission_node against the prototype physics
make metrics     # summary of every run in logs/*.csv
```

## Results

| Mode | Runs completed | Mean time | Collisions |
|---|---|---|---|
| Reactive | 10 of 10 | 72.5 s (SD 0.36 s) | 0 |
| Nav2 | 4 of 5 | 60.0 s (successful runs) | 0 |

Known limitation: during the approach the visual servo ignores walls, and the robot came within 0.036 m of one at a single corner.

## Repository layout

```
Makefile                      build, run and test targets
maze_collector/
  src/mission_node.cpp        state machine, wall follower, visual servo, exit test, logging
  src/item_detector.cpp       red item detection
  launch/                     simulator and mission launch files
  config/                     all gains and thresholds (mission_params.yaml), Nav2 settings
  worlds/maze.world           generated maze and item
maps/
  maze_map3.pgm/.yaml         raw Cartographer map
  maze_map4.pgm/.yaml         edited map used by Nav2
prototype/                    2D simulator, maze definition, world generator, detector test
tools/                        software-in-the-loop simulator, metrics.py
```

### About the maps

`maze_map4` differs from the raw `maze_map3` in 22 cells: the item's 6 cells were cleared, because it is removed mid-run, and a 0.8 m stretch of inner wall that Cartographer left unknown was filled in from the maze definition. Both are kept so the edits can be checked.

## Credits

Built on the ROBOTIS TurtleBot3 simulation packages, ROS 2, Gazebo, OpenCV, Cartographer and Nav2. The mission and detection code is our own.
