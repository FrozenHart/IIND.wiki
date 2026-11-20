# Cloud Dashboard Module

## Purpose
The Cloud Dashboard module publishes tool and machine usage metrics from the shop floor to a cloud-based IIoT dashboard.

## Role in Architecture
- Collects usage/statistical data from the production line.
- Pushes telemetry to **ThingsBoard** (cloud IoT platform) using **MQTT**.
- Displays machine status, tool usage, and processing times on a web dashboard.

## Implementation (`mqtt_bridge/`)

| File | Purpose |
|------|---------|
| `mqtt_publisher.py` | MQTT client — reads PLC and DB data, publishes to ThingsBoard |
| `setup_thingsboard.py` | One-time setup script for ThingsBoard device provisioning |
| `thingsboard_tokens.json` | ThingsBoard device access tokens (per device) |
| `thingsboard_mes_dashboard.json` | ThingsBoard dashboard JSON — import into ThingsBoard for the MES view |
| `MQTT_implementation.md` | Detailed notes on the MQTT bridge implementation |

## Tech Stack
- Language: **Python**
- Protocol: **MQTT**
- Cloud platform: **ThingsBoard**
- Data source: **PLC** via OPC-UA or Modbus/TCP

## Inputs and Outputs
- Input: Machine and tool usage statistics from the production line.
- Output: MQTT telemetry published to ThingsBoard for dashboard visualization.

## Dependencies
- Network connectivity to the ThingsBoard MQTT broker.
- Valid device tokens in `thingsboard_tokens.json`.
- PLC runtime (for telemetry data).

## Dashboards

### ThingsBoard Cloud Dashboards

| Dashboard | Device | JSON File |
|-----------|--------|-----------|
| ERP Dashboard (existing) | `ERP_Monitor` | Configured manually in ThingsBoard |
| **MES Dashboard** | `MES_Monitor` | `thingsboard_mes_dashboard.json` |

To import the MES dashboard:
1. Log in to `thingsboard.cloud`
2. Navigate to **Dashboards** → **Import dashboard**
3. Upload `thingsboard_mes_dashboard.json`
4. Verify the entity alias `MES_Monitor` resolves to the correct device

### Embedded Dashboards (Streamlit)

| Dashboard | URL | Module |
|-----------|-----|--------|
| ERP Dashboard | `http://localhost:8501` | `ERP/erp_gui.py` |
| MES Dashboard | `http://localhost:8502` | `MES/mes_dashboard.py` |

## Notes
- Ensure retry/backoff and buffering for transient connectivity issues.
- Keep payload schema stable for downstream dashboards.
- Telemetry is pushed at least once per simulated working day (every 60 seconds).
