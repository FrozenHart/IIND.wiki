# MES Module

## Purpose
The MES is a **Python orchestration layer** that executes prioritization logic and controls production flow through the PLC.

## Role in Architecture
- Reads ERP-generated orders from PostgreSQL.
- Applies prioritization and scheduling logic to minimize costs.
- Assigns unloading docks for finished workpieces.
- Sends commands to PLC using **OPC-UA**.
- Hosts the main graphical interface for monitoring order status and machine statistics.
- Provides real-time production monitoring and logging.

## Source Files

| File | Purpose |
|------|---------|
| `mes_scheduler.py` | Priority scheduling algorithm — decides which order to execute next |
| `mes_server.py` | Internal server for MES service coordination |
| `mes_dashboard.py` | Streamlit dashboard UI (port 8502) for production monitoring |
| `mes_monitor.py` | Real-time monitoring of machine states and production flow |
| `mes_service.py` | Core service loop — orchestrates the MES execution cycle |
| `mes_logger.py` | Structured logging for production events |
| `mes_recipe_engine.py` | Recipe engine — translates orders into machine instructions |
| `plc_client.py` | OPC-UA client — sends commands to and reads data from the PLC |
| `run_mes_programs.py` | Launcher — starts MES full stack |

## Tech Stack
- Language: **Python**
- Data source: **PostgreSQL** (shared with ERP)
- Control protocol: **OPC-UA** (to CODESYS PLC)
- UI: **Streamlit** dashboard (port 8502)

## Inputs and Outputs
- Input: Orders and plans persisted by ERP in PostgreSQL.
- Output: Control commands to PLC via OPC-UA and status visualization for operators.

## Dependencies
- PostgreSQL connectivity.
- OPC-UA endpoint exposed by PLC/CODESYS runtime.

## Notes
- Run with `python run_mes_programs.py --mode all` from the MES directory.
- Prioritization policy changes should be versioned and documented.
- UI state reflects database truth whenever possible.
