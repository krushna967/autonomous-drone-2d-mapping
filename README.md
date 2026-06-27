# Autonomous Drone 2D Mapping using ROS 2, PX4 and SLAM Toolbox

## Project Overview

This project demonstrates autonomous 2D mapping using a PX4 simulated drone equipped with a 2D LiDAR sensor in Gazebo Harmonic.

The simulation integrates ROS 2 Humble, PX4 Autopilot, MAVROS, ROS-Gazebo Bridge, and SLAM Toolbox to generate a real-time occupancy grid map of a custom indoor environment.

---

## Features

- PX4 SITL Simulation
- Gazebo Harmonic
- Custom Indoor World (`indoor_room.sdf`)
- 2D LiDAR Integration
- ROS 2 Humble
- MAVROS Communication
- SLAM Toolbox
- Real-time 2D Mapping
- TF Frame Publishing
- Odometry Flattening

---

## Software Requirements

- Ubuntu 22.04
- ROS 2 Humble
- PX4 Autopilot
- Gazebo Harmonic
- MAVROS
- ros_gz_bridge
- SLAM Toolbox

---

## Repository Structure

```
autonomous-drone-2d-mapping/
├── odom_flatten/
├── worlds/
├── images/
├── docs/
└── scripts/
```

---

## Simulation Workflow

1. Launch PX4 SITL
2. Start ROS-Gazebo Clock Bridge
3. Bridge LiDAR topic
4. Relay LiDAR data to `/scan`
5. Launch MAVROS
6. Publish static TF frames
7. Run odometry flatten node
8. Launch SLAM Toolbox
9. Visualize mapping in RViz

---

## Results

(Add Gazebo, RViz, and generated map screenshots here.)

---

## Future Improvements

- Autonomous waypoint navigation
- Obstacle avoidance
- Nav2 integration
- Real drone deployment
