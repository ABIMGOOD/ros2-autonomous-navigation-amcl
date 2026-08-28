# ROS 2 Autonomous Navigation & AMCL

A ROS 2 mobile robot navigation project implementing **2D LiDAR-based mapping, AMCL localization, and autonomous navigation using Nav2 in Gazebo**.

## Overview

This project explores the core components of autonomous mobile robot navigation using a simulated TurtleBot3.

The workflow covers:

* 2D environment mapping using LiDAR
* Saving and loading occupancy grid maps
* Robot localization using AMCL
* Autonomous navigation using ROS 2 Navigation2 (Nav2)
* Global and local costmaps
* Path planning and velocity control
* Gazebo simulation
* Nav2 parameter tuning for improved navigation behaviour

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
```

## Demonstration

### LiDAR Mapping

The mapping demonstration shows the TurtleBot3 using simulated LiDAR data to build a 2D occupancy grid of the environment.

![LiDAR Mapping Demo](samples/lidar_mapping_demo.gif)

**Mapping progress:**

![LiDAR Mapping Progress](samples/lidar_mapping_progress.png)

**Generated map:**

![LiDAR Mapping Result](samples/lidar_mapping_result.png)

---

### Autonomous Navigation

After generating the map, the saved occupancy grid is loaded by Nav2. AMCL estimates the robot's pose while Nav2 plans and executes a path through the environment.

![LiDAR Navigation Demo](samples/lidar_navigation_demo.gif)

**Navigation in progress:**

![LiDAR Navigation Progress](samples/lidar_navigation_progress.png)

**Navigation result:**

![LiDAR Navigation Result](samples/lidar_navigation_result.png)

The short demonstration videos are also available in the [`samples`](samples/) directory.

## Technologies

* **ROS 2**
* **TurtleBot3**
* **Gazebo**
* **Navigation2 (Nav2)**
* **AMCL**
* **LiDAR**
* **2D SLAM**
* **RViz2**
* **Python**
* **YAML**

## Repository Structure

```text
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
│   ├── lidar_mapping_demo.gif
│   ├── lidar_mapping_demo.mp4
│   ├── lidar_mapping_progress.png
│   ├── lidar_mapping_result.png
│   ├── lidar_navigation_demo.gif
│   ├── lidar_navigation_demo.mp4
│   ├── lidar_navigation_progress.png
│   └── lidar_navigation_result.png
│
├── .gitignore
└── README.md
```

## Map

The saved occupancy grid was generated from simulated LiDAR data.

**Map resolution:** `0.05 m/cell`

**Map size:** `106 × 112 cells`

The map consists of:

```text
maps/my_map.pgm
maps/my_map.yaml
```

The `.pgm` file contains the occupancy grid image, while the `.yaml` file contains the map metadata used by ROS 2.

## Nav2 Configuration

The repository includes a custom Nav2 parameter configuration used during the navigation experiments.

The configuration includes adjustments to:

* Controller frequency
* Velocity thresholds
* Local costmap inflation
* Global costmap inflation
* Robot radius
* Planner frequency

Example parameters:

```yaml
controller_frequency: 20.0
robot_radius: 0.15
inflation_radius: 0.20
```

The full configuration is available at:

```text
config/nav2_params_fix.yaml
```

## Running the Simulation

Install the required TurtleBot3 and Nav2 ROS 2 packages before running the simulation.

### 1. Set the TurtleBot3 model

```bash
export TURTLEBOT3_MODEL=burger
```

### 2. Launch the Gazebo simulation

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 3. Launch Nav2 with the saved map

In another terminal, source your ROS 2 environment and run:

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py \
  map:=/path/to/ros2-autonomous-navigation-amcl/maps/my_map.yaml \
  use_sim_time:=True
```

Replace `/path/to/ros2-autonomous-navigation-amcl` with the location of the repository on your system.

## Localization with AMCL

AMCL (Adaptive Monte Carlo Localization) uses the saved occupancy grid together with the TurtleBot3's LiDAR measurements and odometry to estimate the robot's pose within the known environment.

Once localized, the robot can use Nav2 to plan and execute navigation paths relative to the saved map.

## Results

The project successfully demonstrated:

* LiDAR-based 2D environment mapping
* Saving and loading an occupancy grid map
* AMCL-based robot localization
* Nav2 global and local costmaps
* Global path planning
* Velocity control
* Autonomous movement of the simulated TurtleBot3
* Integration of mapping, localization and navigation into a complete ROS 2 workflow

## Future Improvements

Potential extensions include:

* Improved AMCL parameter tuning
* Dynamic obstacle avoidance
* Custom navigation behaviours
* Integration with visual SLAM
* RGB-D / stereo camera integration
* Integration with a custom UGV platform
* Deployment on physical robot hardware

## Author

**Goodness Adeboye**

Robotics | ROS 2 | Autonomous Systems | Computer Vision
