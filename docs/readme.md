# JetAuto Pro — Technical Documentation

<p align="center">
  <strong>Technical Reference, System Architecture, Implementation and Development Guide</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Documentation-Technical%20Guide-blue" alt="Technical Documentation" />
  <img src="https://img.shields.io/badge/Framework-ROS%20Melodic-blue" alt="ROS Melodic" />
  <img src="https://img.shields.io/badge/Platform-Jetson%20Nano-76B900" alt="Jetson Nano" />
  <img src="https://img.shields.io/badge/Status-Under%20Development-orange" alt="Under Development" />
</p>

---

## About This Documentation

This directory contains the technical documentation for the **JetAuto Pro autonomous mobile robotics platform** and its associated software development.

The documentation covers the robot's hardware configuration, ROS architecture, sensor integration, mapping and localization, autonomous navigation, RGB-D perception, point-cloud processing, motor control, and experimental results.

It is intended to serve as a central technical reference for understanding the system, reproducing development procedures, investigating implementation details, and extending the robot's capabilities.

The documentation focuses on both the underlying robotics concepts and their practical implementation on the JetAuto Pro platform.

## Documentation Structure

The documentation is organized into dedicated sections to make individual subsystems easier to understand and maintain.

| Section | Description |
|---|---|
| Getting Started | Environment setup, prerequisites, workspace configuration, and initial operation |
| Hardware | Robot specifications, sensors, actuators, and hardware interfaces |
| ROS Architecture | ROS nodes, topics, services, actions, and system communication |
| Robotics Fundamentals | Core concepts related to mobile robotics and robot operation |
| SLAM and Localization | Mapping approaches, GMapping, RTAB-Map, map management, and localization |
| Navigation | Navigation stack, planners, costmaps, goal execution, and motion control |
| Perception | RGB-D camera configuration, depth processing, and environmental perception |
| Point-Cloud Processing | Point-cloud acquisition, filtering, downsampling, and geometric clustering |
| Calibration | Encoder measurements, sensor configuration, and calibration procedures |
| Troubleshooting | Diagnostic procedures, known issues, and solutions |

Refer to the individual documentation pages for detailed explanations, implementation procedures, configuration examples, and test results.

## System Overview

The documented system is based on the following hardware and software configuration.

### Hardware

- NVIDIA Jetson Nano embedded computer
- JetAuto Pro mecanum-wheel mobile chassis
- RPLIDAR A1 2D LiDAR
- Orbbec Astra Pro Plus RGB-D camera
- Additional USB camera
- Encoder-equipped motors
- IMU and motor controller
- Integrated 6DOF robotic arm

### Software

- Ubuntu 18.04
- ROS Melodic
- Python and C++
- OpenCV
- RViz
- Gazebo
- GMapping
- RTAB-Map
- ROS Navigation Stack
- Point-cloud processing libraries

*The documented configuration reflects the project environment. Individual capabilities and configurations may vary across software versions and hardware setups.*

## Major Technical Areas

### 1. Robot Hardware and ROS Integration

Understand the physical components of JetAuto Pro and how they interface with the ROS software environment.

Topics include:
- Hardware architecture
- Sensor configuration
- Motor controller communication
- ROS workspace organization
- Node and topic communication
- TF frame hierarchy

### 2. SLAM and Mapping

Explore how the robot builds a representation of its surroundings using sensor measurements.

Topics include:
- Mapping fundamentals
- Occupancy-grid maps
- GMapping
- RTAB-Map
- Map saving and loading
- Localization using previously generated maps

### 3. Autonomous Navigation

Understand how the robot moves towards specified destinations using the ROS Navigation Stack.

Topics include:
- Navigation architecture
- Global and local costmaps
- Global and local planners
- Move Base
- Velocity command routing
- Single-goal navigation
- Multi-point navigation

### 4. RGB-D Perception

Explore how the depth camera captures visual and spatial information.

Topics include:
- RGB image acquisition
- Depth image acquisition
- Depth registration
- Camera coordinate frames
- PointCloud2 data
- 3D environmental representation

### 5. Point-Cloud Processing

Understand the processing pipeline used to extract geometric information from RGB-D sensor data.

Topics include:
- Point-cloud acquisition
- Depth-range filtering
- Voxel-grid downsampling
- Statistical outlier removal
- Spatial search using KD-trees
- Euclidean clustering
- Cluster visualization

### 6. Motion Feedback and Calibration

Explore the motor feedback system and the development of encoder-based motion estimation.

Topics include:
- Encoder motor communication
- I²C interface
- Raw encoder count acquisition
- Four-wheel encoder measurements
- Distance calibration experiments
- Mecanum motion and odometry development

## How to Use This Documentation

The documentation is designed to support different types of readers and development activities.

**For beginners**
- Start with the introductory and getting-started sections.
- Understand the robot's hardware components.
- Learn the basic ROS architecture before exploring individual subsystems.

**For developers**
- Refer to the relevant subsystem documentation.
- Follow the implementation and configuration instructions.
- Use the troubleshooting pages when diagnosing problems.
- Consult the source-code references where available.

**For researchers**
- Review the system architecture and methodology.
- Examine experimental configurations and recorded results.
- Refer to the limitations and future-development sections when evaluating the current implementation.

## Running the Documentation Locally

The documentation website is built using **MkDocs with the Material theme**.

### Prerequisites

Install Python and the required documentation packages.

```bash
pip install mkdocs mkdocs-material
```

If the repository includes a `requirements.txt` file, install the pinned dependencies instead:

```bash
pip install -r requirements.txt
```

### Start the Local Development Server

From the repository root:

```bash
mkdocs serve
```

Open the following address in your browser:

```text
http://127.0.0.1:8000/
```

MkDocs automatically rebuilds the website when documentation files are modified.

### Build the Documentation

To generate the static website:

```bash
mkdocs build
```

The generated website is placed in the `site/` directory by default.

### Preview Before Publishing

Before publishing changes:

1. Run the local development server.
2. Navigate through the documentation sections.
3. Verify internal links and images.
4. Check code blocks, tables, and diagrams.
5. Confirm that all referenced pages exist.
6. Build the documentation and resolve any warnings.

## Documentation Conventions

To maintain consistency throughout the documentation, follow these conventions:

- Use descriptive headings and logical section hierarchies.
- Explain technical concepts before introducing implementation details.
- Include code examples where they improve understanding.
- Use diagrams and annotated screenshots to explain system architecture and workflows.
- Include relevant ROS commands, topic names, parameters, and configuration paths.
- Distinguish between implemented, tested, partially validated, and planned functionality.
- Record experimental observations and limitations accurately.
- Include references to relevant source files and related documentation pages.
- Use consistent terminology across all sections.

## Project Status and Technical Accuracy

This documentation describes the development and experimentation performed on the JetAuto Pro platform.

Not every capability supported by the hardware is necessarily implemented or fully validated in the current software configuration.

In particular, the following development areas should be evaluated separately:

- Mapping and localization
- Autonomous navigation and multi-point goal execution
- RGB-D acquisition and point-cloud processing
- Geometric point-cloud clustering
- Encoder-based motion estimation
- Perception integration with navigation and obstacle avoidance

Experimental results should be interpreted according to their actual validation status. Planned functionality must not be presented as completed implementation.

## Contributing and Maintenance

When updating the documentation:

1. Place new content in the appropriate subsystem directory.
2. Follow the existing Markdown structure and formatting conventions.
3. Update navigation entries in `mkdocs.yml` when adding new pages.
4. Use relative paths for internal documentation links and local images.
5. Verify all changes using `mkdocs serve`.
6. Run `mkdocs build` before committing changes.

Keep documentation synchronized with the actual source code, hardware configuration, and experimental results.

## Related Resources

- [Project Repository](../)
- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [ROS Melodic Documentation](http://wiki.ros.org/melodic)
- [NVIDIA Jetson Developer Resources](https://developer.nvidia.com/embedded-computing)

---

<p align="center">
  <strong>JetAuto Pro — Technical Documentation</strong>
  <br />
  <sub>Understanding, developing, and extending an autonomous mobile robotics platform.</sub>
</p>
