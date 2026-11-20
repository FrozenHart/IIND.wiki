# ERP Module

## Purpose
The ERP is a **Python backend service** that receives client production orders and generates production plans.

## Role in Architecture
- Listens on **TCP port 6666** for JSON client orders.
- Parses and validates incoming order payloads.
- Calculates production plans using MPS (Master Production Schedule) logic.
- Writes plans and order state directly to PostgreSQL for persistence.
- Provides a **Streamlit dashboard** on port `8501` for monitoring orders and plans.

## Source Files

| File | Purpose |
|------|---------|
| `erp_server.py` | TCP server — listens on port 6666 for client JSON orders |
| `erp_dispatcher.py` | Dispatches received orders into the planning pipeline |
| `erp_mps.py` | Master Production Schedule — calculates production plans |
| `erp_gui.py` | Streamlit dashboard UI (port 8501) |
| `run_erp_programs.py` | Launcher — starts full stack or demo mode |

## Tech Stack
- Language: **Python**
- Communication: **TCP socket server (port 6666)**, JSON messages
- Data store: **PostgreSQL** (shared with MES)
- UI: **Streamlit** dashboard

## Inputs and Outputs
- Input: JSON order requests from clients.
- Output: Planned orders and related records in PostgreSQL.

## Dependencies
- PostgreSQL availability and schema consistency.
- Stable contract for JSON message format.

## Notes
- Run with `python run_erp_programs.py --mode all` for full stack, or `--mode demo` for auto-inserted demo orders.
- ERP and MES share a single database (`erp_db`).
- Keep this service stateless beyond runtime memory; persistence is handled by PostgreSQL.
