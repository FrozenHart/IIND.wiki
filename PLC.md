# PLC Module

## Purpose
The PLC module contains the low-level automation logic for physical process control.

## Role in Architecture
- Implements control logic in **CODESYS** using **IEC 61131**.
- Executes deterministic machine control and sequencing.
- Connects to Shop Floor Simulator via **Modbus/TCP**.
- Receives high-level commands from MES (OPC-UA) and mode/control interactions from SCADA (Modbus/TCP).
- Publishes telemetry data via **MQTT**.

## Key Files

| File | Purpose |
|------|---------|
| `PLC.project` | Main CODESYS project file |
| `PLC.export` | Exported PLC program |
| `Modbus_TCP_Slave.csv` | Modbus/TCP register mapping for SCADA communication |
| `Modbus_TCP_Slave_edited.csv` | Edited/working version of the Modbus mapping |
| `GVL_MQTT.iecst` | Global variable list for MQTT telemetry data |
| `PRG_MQTT.iecst` | MQTT publishing program |

## Tech Stack
- Platform: **CODESYS PLC runtime**
- Standard: **IEC 61131** (Structured Text)
- Protocols: **Modbus/TCP** (SCADA), **OPC-UA** (MES), **MQTT** (Cloud Dashboard)

## Inputs and Outputs
- Input: Commands from MES (OPC-UA), supervision actions from SCADA (Modbus/TCP).
- Output: Actuator/control states, process variables, and telemetry to higher layers.

## Dependencies
- Correct simulator mapping and PLC variable/register mapping.
- Stable protocol contracts with MES and SCADA.

## Notes
- Prioritize fail-safe behavior and predictable state transitions.
- Keep I/O maps synchronized with Shop Floor configuration.
- Modbus register mapping in `Modbus_TCP_Slave.csv` must stay in sync with SCADA reads/writes.
