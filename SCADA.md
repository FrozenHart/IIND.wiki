# SCADA Module

## Purpose
The SCADA module provides a **Python operator interface** for cell-level supervision and operating mode management.

## Role in Architecture
- Connects to PLC via **Modbus/TCP**.
- Monitors one selected cell at a time (**C1 to C6**).
- Allows operator mode switching: automatic, manual, maintenance.
- Logs historical events and triggers alarms (e.g., workpiece idle > 10s after processing).

## Delivery
- The SCADA module is packaged as a **zip archive**: `SCADA.zip`
- Contains Python source code, assets, and runtime configuration.
- Extract and run the Python application to launch the SCADA interface.

## Tech Stack
- Language: **Python**
- Protocol: **Modbus/TCP**
- UI: Dedicated SCADA GUI

## Inputs and Outputs
- Input: Real-time PLC data points for selected cell.
- Output: Operator commands and mode changes written to PLC.

## Dependencies
- Reliable Modbus/TCP communication with PLC.
- Shared tag/register mapping between PLC and SCADA (see `Modbus_TCP_Slave.csv` in PLC module).

## Notes
- Keep SCADA responsibilities focused on supervision and manual intervention.
- Avoid duplicating MES planning logic in this module.
- Modbus register addresses must match the PLC's `Modbus_TCP_Slave.csv` mapping.
