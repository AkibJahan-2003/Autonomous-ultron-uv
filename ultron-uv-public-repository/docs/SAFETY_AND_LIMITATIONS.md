# Safety and Limitations

## Prototype Status

Ultron UV is an engineering research prototype. It has not been represented here as a certified medical device, sterilization system, or production-ready hospital robot.

## UV-C Hazard

UV-C radiation may cause eye and skin injury and may degrade materials. UV-C operation requires controlled access, interlocks, validated human detection, emergency shutdown, exposure measurement, and qualified review.

This public repository must not contain instructions that encourage unqualified users to build or activate a hazardous UV-C source.

## Mobile-Robot Hazard

A mobile robot can collide, tip, trap cables, damage equipment, or injure people. Testing should begin:

- With wheels raised or motors disconnected
- At low speed
- In a clear non-clinical area
- With a physical emergency stop
- With a trained observer
- Without UV-C activation

## Network Limitations

Remote planning and supervision introduce delay and failure modes. The final motor command must be bounded by onboard safety logic. Network reconnection must not automatically resume hazardous motion.

## Perception Limitations

LiDAR and depth sensors can miss transparent, reflective, dark, narrow, low, or dynamically moving obstacles. Sensor redundancy does not replace physical testing and conservative operating limits.

## Clinical and Disinfection Limitations

The project documents a proposed infection-control support platform. Disinfection effectiveness depends on wavelength, irradiance, distance, exposure time, shadowing, airflow, surface properties, organism, and environmental conditions. These must be validated independently before clinical use.
