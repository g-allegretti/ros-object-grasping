# ROS Object Grasping — Niryo One + Intel RealSense + Jetson Nano

## Demo

**Live demo:**

| | | |
|---|---|---|
| ![](docs/video/frame_06.jpg) | ![](docs/video/frame_16.jpg) | ![](docs/video/frame_19.jpg) |

**System overview:**

| | | |
|---|---|---|
| ![](docs/slide-05.png) | ![](docs/slide-08.png) | ![](docs/slide-09.png) |
| ![](docs/slide-10.png) | ![](docs/slide-11.png) | |



Autonomous pick-and-place system built with ROS. A 6-DOF robotic arm identifies coloured objects on a table using a depth camera and a fine-tuned neural network, computes the grasp pose via inverse kinematics, and sorts the objects into matching boxes — all without human intervention.

## Demo

> Gazebo simulation screenshots and RViz visualizations are available in the [`docs/`](docs/) folder.
> Live demo videos from the lab are available in the original presentation.

## Hardware

| Component | Role |
|---|---|
| **Niryo One** (6-DOF arm) | Physical manipulator |
| **Intel RealSense D435** | RGB video + stereo depth (point cloud) |
| **NVIDIA Jetson Nano** | On-board compute for vision + engine nodes |
| **PC** | Visual monitoring (`visual_verbose` node) |

## Architecture

The system is a ROS graph of four communicating nodes:

```
Jetson Nano                     Niryo One (internal ROS stack)
┌──────────────┐                ┌──────────────────────────┐
│  vision_node │──image_topic──▶│                          │
│              │──cloudpoint_t──▶   trajectory_listener    │
│  engine_node │──operation_t──▶│   (MoveIt + ros_control) │
│              │◀─op_result_t───│                          │
│ robot_manager│──robotic_traj─▶│                          │
└──────────────┘                └──────────────────────────┘
        │
        └──visual_verbose──▶ PC (monitoring)
```

### Vision Node
- Acquires RGB frames and point-cloud depth from the RealSense D435 (stereo depth technology).
- Runs **MobileNet SSD v2** fine-tuned on 8 classes (4 coloured balls + 4 matching boxes), pre-trained on COCO (input: 300×300).
- Publishes detected object centroids + class IDs via `net_topic`.

### Engine Node
- Central orchestrator running on the Jetson Nano.
- Implements the task loop: scan → detect → select optimal grasp target → command robot.
- Selects the nearest ball–box pair using a `shortest_path` heuristic (minimises end-effector travel distance).
- Handles re-scan (`relink`) when the scene changes between cycles.

### Robot Manager Node
- Translates high-level commands (AUTOMOVE, MOVE POSE, open/close gripper, calibration) into Niryo One API calls.
- Computes grasp transforms via **custom inverse kinematics** (`ik_solver.py`) using homogeneous transformation matrices.
- Exposes an interactive CLI for manual control and debugging.

### Trajectory Listener (Niryo One)
- Receives joint trajectories via ROS topics and executes them through MoveIt + `ros_control`.
- Interfaces with Niryo One's internal stack (Dynamixel TTL bus, CAN bus, hardware drivers).

## Key Design Constraints

- **Camera on end-effector**: the only camera is mounted at the tip of the arm, so the robot must move to a scan pose before detecting objects — no fixed overhead camera.
- **Dynamic balls**: objects can be added, removed, or repositioned between operating cycles.
- **Fixed boxes**: box positions are registered at startup and assumed static thereafter.

## Tech Stack

```
Python 3.6 · ROS (catkin) · TensorFlow 1.x · OpenCV · Intel RealSense SDK
MoveIt · NVIDIA Jetson Nano · Niryo One ROS stack
```

## Repository Structure

```
ROSrobotic_arm_demo_jetson/
└── src/
    ├── engine_pkg/          # Task orchestration, scene reasoning
    │   └── src/engine.py
    ├── robot_manager_pkg/   # IK solver, Niryo One control interface
    │   └── src/robotic_talker.py
    │   └── src/inverse_kinematic/ik_solver.py
    └── vision_pkg/          # MobileNet SSD inference, RealSense acquisition
        └── src/deepnet.py
        └── src/realsense.py
```

## How to Run

```bash
# Prerequisites: ROS Melodic, Niryo One ROS stack, RealSense SDK, TensorFlow 1.x
source /opt/ros/melodic/setup.bash
cd ROSrobotic_arm_demo_jetson
catkin build
source devel/setup.bash

# Launch full system
roslaunch engine_pkg engine.launch

# Vision only
roslaunch vision_pkg vision.launch

# Robot manager (interactive CLI)
rosrun robot_manager_pkg robotic_talker.py
```

## Academic Context

| | |
|---|---|
| **Course** | Cognitive Robotics, A.Y. 2018/2019 |
| **Institution** | University of Salerno — DIEM / MIVIA Lab |
| **Hardware** | Niryo One · Intel RealSense D435 · NVIDIA Jetson Nano |

## License

MIT
