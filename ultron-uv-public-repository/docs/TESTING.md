# Testing Plan

## 1. Static Checks

- Configuration schema validation
- Python linting and type checks
- C/C++ compilation with warnings enabled
- Launch-file parsing
- Environment-variable presence checks
- Secret and private-file scan

## 2. Unit Tests

Recommended targets:

- Serial packet encoder/decoder
- Checksum and malformed-packet handling
- Safety state machine
- Command timeout
- Sensor timeout
- Velocity clamping
- Configuration parsing
- Coordinate and unit conversions

## 3. ROS 2 Integration Tests

Verify:

- Required nodes start successfully
- Expected topics and services exist
- QoS is compatible
- TF tree is connected
- Odometry and IMU timestamps are valid
- Stale sensor data triggers a safe state
- Invalid commands are rejected
- Navigation commands pass through the safety gate

## 4. Network Failure Tests

Test controlled cases:

- Remote computer disconnected
- Router process stopped
- VPN link interrupted
- Command publisher stopped
- High latency and packet loss

Expected behavior: the robot reaches and remains in a safe stopped state without automatically resuming.

## 5. Hardware-in-the-Loop Tests

- Motor direction and polarity
- Encoder direction and counts
- Emergency stop
- Watchdog timeout
- Battery and current monitoring
- USB disconnect/reconnect behavior
- Thermal and power stability
- Low-speed obstacle approach

## 6. Navigation Tests

- Mapping repeatability
- Localization recovery
- Narrow corridor behavior
- Static and moving obstacles
- Goal cancellation
- Planner/controller failure
- Safe restart after fault clearance

## 7. UV-C Validation Boundary

UV-C validation is not a normal software test. It requires qualified personnel, calibrated instruments, controlled access, documented interlocks, and institutional safety approval. Keep detailed UV-C procedures in controlled documentation.

## Evidence to Publish

Public evidence may include:

- Test names and pass/fail status
- Non-sensitive aggregate latency and CPU/memory results
- Sanitized maps of a mock test area
- RViz screenshots from a synthetic or approved environment
- Short video of low-speed navigation with UV-C disabled
