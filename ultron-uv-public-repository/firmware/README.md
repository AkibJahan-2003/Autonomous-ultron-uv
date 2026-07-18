# Firmware Publication Boundary

Publish firmware only after review for:

- Credentials or embedded identifiers
- Exact private pin assignments or unpublished hardware design details
- Safety-critical constants
- Proprietary control logic
- Third-party code license requirements

A safer public release starts with interface documentation, packet formats using synthetic examples, unit tests, and a simulator before publishing the complete production firmware.
