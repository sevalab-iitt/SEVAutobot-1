# JetAuto Pro
### ROS-Based Autonomous Mobile Robotics Platform

<p align="center">
  <img width="650" alt="JetAuto Pro Mobile Robot" src="https://sevalab-iitt.github.io/project%20equipments/ground%20robo.JPG" />
</p>

<p align="center">
  <strong>An extensible robotics platform for autonomous navigation, computer vision, 3D perception, and robotic manipulation.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Ubuntu-orange" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Framework-ROS-blue" alt="ROS" />
  <img src="https://img.shields.io/badge/Compute-NVIDIA%20Jetson-76B900" alt="NVIDIA Jetson" />
  <img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey" alt="AGPL 3.0" />
</p>

---

## Table of Contents

- [Overview](#overview)
- [Platform Overview](#platform-overview)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Hardware Architecture](#hardware-architecture)
- [Software Architecture](#software-architecture)
- [Functional Capabilities](#functional-capabilities)
- [Applications](#applications)
- [System Requirements](#system-requirements)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Technical Documentation](#technical-documentation)
- [References](#references)
- [License](#license)

---

## Overview

**JetAuto Pro** is an autonomous mobile robotics platform developed by **Hiwonder** for robotics education, experimentation, and research. It combines an NVIDIA Jetson embedded computing platform with a mecanum-wheel mobile chassis, multiple sensors, and a 6-degree-of-freedom (6DOF) robotic arm.

Built around the Robot Operating System (ROS), the platform provides a foundation for developing and experimenting with autonomous navigation, simultaneous localization and mapping (SLAM), computer vision, 3D perception, and robotic manipulation.

Its modular hardware and software architecture allows individual components to be configured, extended, and integrated into more advanced robotic applications.

This repository documents the platform, its ROS-based software architecture, hardware configuration, implementation details, experiments, and development workflows.

## Platform Overview

JetAuto Pro brings together several robotics subsystems into a single mobile platform.

| Subsystem | Role |
|---|---|
| Mobile chassis | Provides movement and mobility |
| Embedded computing | Executes ROS nodes and onboard applications |
| LiDAR sensor | Provides 2D distance measurements for mapping and navigation |
| RGB-D camera | Captures visual and depth information |
| Wheel encoders | Provide motor rotation feedback |
| IMU | Provides inertial measurements |
| Robotic arm | Supports robotic manipulation experiments |
| ROS framework | Coordinates communication between hardware and software components |

Together, these subsystems provide a foundation for developing intelligent mobile robotic applications.

## Project Objectives

The primary objectives of working with JetAuto Pro include:

- Understanding and developing ROS-based robotic systems.
- Implementing LiDAR-based mapping and localization.
- Developing autonomous navigation and path-planning workflows.
- Exploring RGB-D perception and 3D point-cloud processing.
- Integrating sensor data for environmental understanding.
- Investigating motor feedback, encoder measurements, and motion control.
- Exploring embedded AI and computer vision applications.
- Establishing a modular foundation for future autonomous robotics development.

## Key Features

| Feature | Description |
|---|---|
| Omnidirectional mobility | Mecanum-wheel configuration supports forward, backward, lateral, and rotational movement. |
| Embedded AI computing | NVIDIA Jetson provides onboard processing capabilities. |
| ROS integration | Modular communication and control through ROS packages, nodes, topics, and services. |
| LiDAR sensing | Supports 2D environmental scanning, mapping, and localization. |
| RGB-D perception | Combines colour images with depth information for spatial perception. |
| Wheel encoder feedback | Provides motor rotation measurements for motion analysis and odometry development. |
| Robotic manipulation | Integrated 6DOF arm supports manipulation and pick-and-place development. |
| Remote access | Supports remote development and operation through SSH and remote desktop tools. |
| Extensible architecture | Supports custom ROS packages, algorithms, sensor integrations, and control workflows. |

*Note: The availability and operational status of individual capabilities depend on hardware configuration, software integration, and validation.*

## Hardware Architecture

The platform combines the following hardware components:

| Component | Function |
|---|---|
| NVIDIA Jetson Nano | Embedded computing and ROS execution |
| Mecanum-wheel chassis | Omnidirectional robot movement |
| Encoder-equipped motors | Motor actuation and rotation feedback |
| RPLIDAR A1 | 2D laser scanning |
| Orbbec Astra Pro Plus | RGB-D image and depth acquisition |
| USB camera | Additional visual input |
| 6DOF robotic arm | Robotic manipulation |
| Servo controller | Robotic arm joint actuation |
| IMU | Inertial sensing |
| Battery system | Electrical power supply |
| Wireless network interface | Remote communication and development |

### Sensor Configuration

The primary sensors support different aspects of environmental perception.

- **RPLIDAR A1:** Produces 2D laser scan measurements used by mapping and navigation systems.
- **Orbbec Astra Pro Plus:** Provides RGB images, depth images, and registered point-cloud data.
- **Wheel encoders:** Provide rotation measurements that can be used for motion estimation and odometry.
- **IMU:** Provides inertial measurements for orientation and motion-related applications.

## Software Architecture

The software environment is built around ROS and its modular communication architecture.

### Core Technologies

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Operating system |
| ROS Melodic | Robot middleware and communication framework |
| Python | Robotics scripting and application development |
| C++ | ROS nodes and performance-oriented development |
| OpenCV | Image processing and computer vision |
| RViz | Robot state, sensor, map, and navigation visualization |
| Gazebo | Robot simulation |
| CUDA | GPU computing support where applicable |
| SLAM packages | Mapping and localization |
| ROS Navigation Stack | Path planning and navigation control |

### ROS Communication

ROS provides communication between the robot's sensors, processing modules, and actuators through:

- **Nodes:** Individual processes responsible for specific tasks.
- **Topics:** Message-based communication between nodes.
- **Services:** Request-response communication.
- **Actions:** Goal-oriented communication for longer-running tasks.
- **TF:** Coordinate-frame management for the robot and its sensors.

This architecture allows different subsystems to operate independently while exchanging information through defined interfaces.

## Functional Capabilities

JetAuto Pro provides a foundation for developing the following robotic functionalities:

### 1. Mobile Robot Control
- Forward and backward movement.
- Rotational and lateral movement using mecanum wheels.
- Velocity command processing.
- Motor controller communication.

### 2. Mapping and Localization
- LiDAR-based environmental scanning.
- Occupancy-grid map generation.
- Simultaneous Localization and Mapping (SLAM).
- Robot localization within a previously generated map.

### 3. Autonomous Navigation
- Goal-based navigation.
- Global and local path planning.
- Velocity command generation.
- Navigation monitoring and visualization.

### 4. RGB-D Perception
- RGB image acquisition.
- Depth image acquisition.
- Registered depth processing.
- 3D point-cloud generation.

### 5. Point-Cloud Processing
- Depth-based filtering.
- Voxel-grid downsampling.
- Statistical outlier removal.
- Spatial clustering and geometric analysis.

### 6. Robotic Manipulation
- Joint-level servo control.
- Motion planning.
- Vision-guided manipulation.
- Pick-and-place application development.

*These are development areas supported by the platform, not a claim that every capability is fully implemented or validated in this repository.*

## Applications

JetAuto Pro can be used as a development platform for:

- Autonomous mobile robotics.
- Indoor navigation and mapping.
- SLAM and localization research.
- Computer vision and RGB-D perception.
- 3D point-cloud processing.
- Embedded AI experimentation.
- Robotic manipulation and pick-and-place systems.
- Warehouse and service robotics prototypes.
- Human–robot interaction research.
- Robotics education and practical training.

## System Requirements

Before operating the robot, verify the following:

### Hardware Requirements

- JetAuto Pro robot with a functional battery.
- Connected LiDAR and camera sensors.
- Functional motor controller and communication interface.
- Stable network connection between the robot and development computer.

### Software Requirements

- Ubuntu-compatible ROS environment.
- Configured ROS workspace.
- Required ROS packages and dependencies.
- Python and C++ development tools.
- RViz for visualization and debugging.

### Pre-operation Checklist

- [ ] Battery is charged and connected.
- [ ] Robot is placed on a stable surface.
- [ ] LiDAR is powered and publishing scan data.
- [ ] RGB-D camera is connected and publishing data.
- [ ] Robot and host computer are connected to the same network.
- [ ] SSH access to the robot is available.
- [ ] ROS environment is configured correctly.
- [ ] Required ROS packages have been built successfully.

## Getting Started

### 1. Connect to the Robot

Connect the development computer and JetAuto Pro to the same network.

Access the robot through SSH:

```bash
ssh jetauto@<robot-ip-address>
```

Replace `<robot-ip-address>` with the robot's actual network address.

### 2. Configure the ROS Environment

Source the appropriate ROS installation and workspace setup file:

```bash
source /opt/ros/melodic/setup.bash
source ~/jetauto_ws/devel/setup.bash
```

Verify the ROS environment:

```bash
echo $ROS_DISTRO
rosnode list
rostopic list
```

### 3. Start the Robot

Start the hardware and sensor services using the configured robot startup procedure.

For this project configuration, hardware bringup is managed separately from navigation. Avoid launching duplicate hardware controllers or sensor nodes.

### 4. Start Navigation

Use the project-specific navigation launch configuration:

```bash
roslaunch jetauto_slam navigation_only.launch
```

This launch configuration is intended for the existing hardware bringup and navigation setup.

For complete startup procedures, network configuration, sensor verification, and troubleshooting, refer to the technical documentation.

> **Important:** Launch configurations can vary between JetAuto Pro software distributions. Always verify the installed packages and configuration before executing commands.

## Repository Structure

The repository is organized to keep source code, configuration, documentation, and supporting resources separate.

```text
JetAuto-Pro/
│
├── docs/
│   ├── index.md
│   ├── getting-started/
│   ├── hardware/
│   ├── robotics/
│   ├── ros/
│   ├── perception/
│   ├── navigation/
│   └── troubleshooting/
│
├── config/
│   └── robot and sensor configurations
│
├── launch/
│   └── ROS launch configurations
│
├── scripts/
│   └── utility and testing scripts
│
├── src/
│   └── ROS packages and source code
│
├── mkdocs.yml
├── README.md
└── LICENSE
```

*The directory structure may differ depending on the repository version and workspace organization.*

## Technical Documentation

Detailed technical documentation is maintained in the `docs/` directory.

It covers the following areas:

| Documentation Section | Contents |
|---|---|
| Getting Started | Environment setup, installation, and initial configuration |
| Hardware | Sensors, motors, controllers, and hardware interfaces |
| ROS Architecture | Nodes, topics, services, actions, and communication |
| TF and Coordinate Frames | Frame hierarchy and transform relationships |
| SLAM and Localization | GMapping, RTAB-Map, saved maps, and localization |
| Navigation | Move Base, planners, costmaps, and goal execution |
| RGB-D Perception | Camera configuration, depth data, and point clouds |
| Point-Cloud Processing | Filtering, segmentation, and clustering |
| Calibration | Encoder measurements and sensor configuration |
| Troubleshooting | Common errors, diagnostics, and solutions |

For the complete documentation website, refer to the project documentation hosted through GitHub Pages.

## References

- [Hiwonder Official Website](https://www.hiwonder.com)
- [Robot Operating System (ROS)](https://www.ros.org)
- [ROS Melodic Documentation](http://wiki.ros.org/melodic)
- [NVIDIA Jetson Developer Resources](https://developer.nvidia.com/embedded-computing)
- [OpenCV Documentation](https://docs.opencv.org/)
- [Orbbec Official Website](https://www.orbbec.com/)

## License

This project is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

You may use, modify, and redistribute the software in accordance with the terms of the license. If you modify the software and make it available to users over a network, the AGPL-3.0 requires you to make the corresponding source code available under the same license.

See the [`LICENSE`](./LICENSE) file or the [official AGPL-3.0 license text](https://www.gnu.org/licenses/agpl-3.0.html) for complete terms.

---

<p align="center">
  <strong>JetAuto Pro — Building and Exploring Autonomous Robotics Systems</strong>
</p>
