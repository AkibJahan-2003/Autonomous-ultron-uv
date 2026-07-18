# Public System Architecture

## Design Objective

The architecture keeps hardware interaction and final safety enforcement on the robot while moving computationally expensive navigation and visualization workloads to a remote workstation.

## Edge Layer

The edge layer is responsible for:

- Sensor acquisition
- Serial communication with the embedded controller
- Motor-command forwarding
- Local safety arbitration
- Command and sensor timeout handling
- Heartbeat generation
- Device-level logging

Typical public modules include:

```text
lidar_driver
kinect_or_depth_driver
depth_to_scan
serial_bridge
safety_gate
static_tf_publishers
```

## Embedded Layer

The embedded controller is responsible for:

- Motor PWM and direction control
- Encoder counting
- IMU and analog monitoring
- Hardware watchdog behavior
- Emergency-stop handling
- Low-level fault states

The public repository should expose interfaces and test doubles before releasing deployment-specific firmware.

## Remote Compute Layer

The remote layer is responsible for:

- Mapping and localization
- Path planning and local control
- Sensor fusion
- Visualization
- Supervisory commands
- Telemetry review

## Network Layer

ROS 2 messages are routed through Zenoh over an encrypted private network. Public examples must use placeholders such as:

```text
tcp/YOUR_VPN_IP:YOUR_ZENOH_PORT
```

Never publish real peer addresses, account identifiers, or access-control configuration.

## Safety Boundary

The final motor command must pass through an onboard safety gate. Loss of network, stale command data, sensor failure, emergency stop, or embedded fault should result in a safe stop. Exact deployment thresholds and calibration values belong in private configuration unless intentionally approved for release.
