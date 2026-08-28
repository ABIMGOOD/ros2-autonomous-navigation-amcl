# ROS 2 Autonomous Navigation & AMCL

A ROS 2 mobile robot navigation project implementing 2D LiDAR-based mapping, AMCL localization, and autonomous navigation using Nav2 in Gazebo.

## Overview

This project explores the core components of autonomous mobile robot navigation using a TurtleBot3 simulation.

The workflow covers:

- 2D environment mapping using LiDAR
- Saving and loading occupancy grid maps
- Robot localization using AMCL
- Navigation using ROS 2 Navigation2 (Nav2)
- Global and local costmaps
- Path planning and velocity control
- Simulation using Gazebo
- Parameter tuning for improved navigation behaviour

## Navigation Pipeline

```text
Gazebo Simulation
       │
       ▼
   TurtleBot3
       │
       ▼
      LiDAR
       │
       ▼
  2D SLAM / Mapping
       │
       ▼
  Occupancy Grid Map
   (.pgm + .yaml)
       │
       ▼
      AMCL
       │
       ▼
      Nav2
       │
       ├── Global Costmap
       ├── Local Costmap
       ├── Global Planner
       └── Controller
       │
       ▼
Autonomous Navigation

## Technologies

ROS 2
TurtleBot3
Gazebo
Navigation2 (Nav2)
AMCL
LiDAR
2D SLAM
RViz2
Python
YAML


## Repository Structure

ros2-autonomous-navigation-amcl/
│
├── config/
│   └── nav2_params_fix.yaml
│
├── maps/
│   ├── my_map.pgm
│   └── my_map.yaml
│
├── samples/
│   └── ...
│
├── .gitignore
└── README.md



## Map

The saved occupancy grid was generated from the simulated LiDAR data.

Map resolution:
  0.05 m/cell

Map size:

106 × 112 cells

The map is stored as:

maps/my_map.pgm
maps/my_map.yaml



## Nav2 Configuration

The repository includes a custom Nav2 parameter configuration used during the navigation experiments.

The configuration includes adjustments to:

Controller frequency
Velocity thresholds
Local costmap inflation
Global costmap inflation
Robot radius
Planner frequency

Example:

controller_frequency: 20.0
robot_radius: 0.15
inflation_radius: 0.20

See:

config/nav2_params_fix.yaml



## Visual SLAM Demo

The following clip shows the TurtleBot4 navigating the simulated warehouse while RTAB-Map builds the environment map.

![Visual SLAM Demo](samples/visual_slam_demo.gif)


## Running the Simulation

nstall the required TurtleBot3 and Nav2 ROS 2 packages first.

Set the TurtleBot3 model:

export TURTLEBOT3_MODEL=burger

Launch the Gazebo simulation:

ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

In another terminal, source your ROS 2 environment and launch Navigation2:

ros2 launch turtlebot3_navigation2 navigation2.launch.py \
  map:=/path/to/ros2-autonomous-navigation-amcl/maps/my_map.yaml \
  use_sim_time:=True

Replace /path/to/ros2-autonomous-navigation-amcl with the location of the repository on your system.


## Localization

AMCL uses the saved occupancy grid together with the TurtleBot3 LiDAR measurements and odometry to estimate the robot's pose within the map.

The localization process allows Nav2 to plan and execute paths relative to the known environment.

## Results

The project successfully demonstrated:

LiDAR-based 2D mapping
Loading a previously generated map
AMCL-based localization
Nav2 path planning
Local and global costmap operation
Autonomous movement of the simulated TurtleBot3
Future Improvements

Potential extensions include:

Improved AMCL parameter tuning
Dynamic obstacle avoidance
Custom navigation behaviours
Integration with visual SLAM
RGB-D / stereo camera integration
Integration with a custom UGV platform
Deployment on physical robot hardware


## Author

Goodness Adeboye

Robotics | ROS 2 | Autonomous Systems | Computer Vision



