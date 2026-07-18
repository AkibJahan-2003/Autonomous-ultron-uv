# Development Process and Engineering Challenges

## 1. Requirements and Hazard Framing

The project began by defining an indoor hospital-support use case, the need for autonomous navigation, and the hazards created by mobile machinery and UV-C radiation.

## 2. Mobile Base and Embedded Control

A differential-drive base was assembled with motor drivers, wheel encoders, an IMU, battery/current monitoring, and an Arduino-based control loop.

### Challenge: Reliable low-level timing

**Issue:** Encoder interrupts, motor PWM, serial parsing, and emergency-stop behavior compete for limited embedded resources.

**Response:** The firmware architecture separated interrupt-driven events from slower supervisory logic and added watchdog and fault-state handling.

## 3. Sensor Integration

LiDAR and depth sensing were added to support obstacle detection and indoor navigation.

### Challenge: High depth-camera processing load

**Issue:** Full-resolution depth processing is expensive on a Jetson Nano.

**Response:** The design reduces depth information to a navigation-focused scan representation and limits edge processing to safety-relevant tasks.

## 4. ROS 2 Communication and QoS

Sensor drivers, odometry, command topics, and safety topics were connected through ROS 2.

### Challenge: QoS mismatch and silent data loss

**Issue:** Sensor streams and control topics have different reliability and latency requirements.

**Response:** The system defines explicit reliability policies and checks topic compatibility rather than relying on defaults.

## 5. Two-Layer Compute Split

### Challenge: Jetson Nano resource limits

**Issue:** Running drivers, depth processing, SLAM, Nav2, EKF, and RViz on one 4 GB edge computer creates CPU and memory pressure.

**Response:** Hardware-facing and safety nodes remain onboard, while SLAM, localization, planning, and visualization run on a remote workstation.

## 6. Remote ROS 2 Transport

### Challenge: ROS 2 discovery across different networks

**Issue:** Default discovery is not designed for arbitrary VPN and NAT environments.

**Response:** The architecture uses Zenoh routing over a private encrypted network and pins compatible middleware versions.

## 7. Fail-Safe Behavior

### Challenge: Safe operation during network loss

**Issue:** A remote planner must not be a single point of failure for stopping the robot.

**Response:** Final command gating, heartbeat checks, command timeouts, and embedded watchdog behavior remain local to the robot.

## 8. Documentation Control

### Challenge: Roadmap claims can exceed demonstrated capability

**Issue:** The project vision includes dual robots, AI risk scoring, and multimodal disinfection, while the current prototype primarily demonstrates the navigation platform.

**Response:** Public documentation labels every feature as implemented, under development, planned, or awaiting validation.
