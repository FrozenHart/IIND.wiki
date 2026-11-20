# Shop Floor Module

## Purpose
The Shop Floor folder contains simulator assets, plant configuration files, and I/O/address mappings used by the PLC and integration layers.

## Role in Architecture
- Hosts files supporting the simulated production environment.
- Provides addressing and I/O mapping artifacts consumed by control software.
- Contains the plant floor simulator (Java-based) for testing PLC logic.
- Supports PLC integration and runtime behavior validation.

## Current Contents

| File | Purpose |
|------|---------|
| `plant.properties` | Plant floor configuration properties |
| `plant.properties.sh` | Shell script to set up plant properties |
| `sfs.jar` | Shop Floor Simulator (Java) |
| `jamod.jar` | Java Modbus library for simulator communication |
| `io.csv` | I/O mapping for simulator signals |
| `enderecos.csv` / `enderecos.txt` | Address mappings (PLC register to simulator) |
| `2025-2026_plant_floor.png` | Plant floor layout diagram |
| `teste1` | Test artifact for simulator validation |

## Tech Stack
- Configuration assets and simulator resources
- Interfaces mainly through **Modbus/TCP** mappings and plant configuration
- Java runtime required for the Shop Floor Simulator (`sfs.jar`)

## Inputs and Outputs
- Input: Configuration edits and simulator setup changes.
- Output: Runtime plant behavior for PLC/MES/SCADA integration testing.

## Dependencies
- Consistency between address mapping files and PLC program variables.
- Compatible simulator and runtime environment (Java).

## Notes
- Treat mapping/config files as source-of-truth artifacts.
- Validate changes with end-to-end communication checks.
- Ensure `enderecos.csv` matches the Modbus register layout in the PLC project.
