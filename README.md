# SiLPiLHiL

SiLPiLHiL is a lightweight HIL prototype for comparing RTK trajectory planning and vehicle-control behaviour between a Docker simulation environment and an Orin lower computer.

This repository contains the core reusable code only. It is intentionally separated from the full Autoware workspace so the common algorithm/protocol parts can evolve independently from platform-specific integration code.

## Scope

- `core/hil_transport`: UDP transport and binary protocol definitions shared by Docker gateway, Orin program, and map editor integration.
- `core/hil_core`: ROS-independent C++17 algorithms for trajectory storage, planning, control, speed limiting, vehicle kinematics, and consistency metrics.
- `core/hil_gateway`: ROS 2 Jazzy node that bridges Autoware/RTK topics to UDP for the Docker simulation side.
- `core/hil_orin`: Bare C++17 program for Orin/ROS1-side testing without ROS dependency.
- `map_editor_integration`: HiL-specific map editor client/server snippets for map request handling and compare-mode state collection.
- `examples`: UDP simulator and launch-file example showing how the gateway can be enabled from `rtk_nav.launch.xml`.
- `docs`: Protocol and verification manuals.

## Intended Data Flow

```text
Map Editor ---------------- UDP 5501 ---------------- Orin hil_orin
  |                                                  ^
  | GLOBAL_TRAJ / MAP_META                           |
  v                                                  |
Map Editor <--- VEHICLE_STATE / CONTROL_CMD --- Orin hil_orin
  |                                                  ^
  | ROS 2 topics                                     |
  v                                                  |
Docker hil_gateway --- UDP 5500 ----------------------
```

## Core Packages

The packages under `core/` are designed to be copied into a ROS 2 workspace for `hil_transport`, `hil_core`, `hil_gateway`, and optionally used directly by `hil_orin` through plain CMake.

Typical build inside a ROS 2 Jazzy container:

```bash
source /opt/ros/jazzy/setup.bash
colcon build --packages-select hil_transport hil_core hil_gateway
```

For Orin, `hil_orin` can be built with plain C++17 tooling:

```bash
cd core/hil_orin
mkdir -p build && cd build
cmake ..
make -j"$(nproc)"
```

## Documentation

- Protocol: `docs/hil_protocol_manual.md`
- End-to-end verification: `docs/hil_e2e_verification_manual.md`
- Debugging notes: `docs/hil_debug_manual.md`
- Cross-platform plan: `docs/hil_cross_platform_plan.md`

## Notes

This repository does not include generated binaries, Docker images, maps, logs, or full Autoware source trees. It only stores the reusable HiL core and integration examples needed to rebuild those dependencies in the target environments.
