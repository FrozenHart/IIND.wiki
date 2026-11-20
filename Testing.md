# Testing & Test Orders

## Purpose
The `MES_ERP_Tests/` directory contains test JSON order files and a test client script for validating the ERP order intake and MES scheduling pipeline.

## Source Files

| File | Purpose |
|------|---------|
| `test_client.py` | Python script that sends a sample order to the ERP server via TCP port 6666 |
| `test_order_single.json` | Single client order with one product type |
| `test_order_all_types.json` | Single order containing all 6 workpiece types (RWW, SWW, RWM, SWM, RMM, SMM) |
| `test_order_urgent.json` | Rush order with tight 1-day deadline and high penalty |
| `test_order_high_volume.json` | Large quantity order (8 RWM + 6 SWW) |
| `test_order_tight_deadline.json` | High-penalty order with 2-day deadline |
| `test_orders_batch.json` | Multiple orders submitted together (batch scenario) |
| `test_orders_diferent_types.json` | Single batch with mixed product types |
| `test_orders_mixed_batch.json` | Multiple clients with varying urgency/penalty levels |

## How to Use

### Prerequisites
- ERP server must be running: `python run_erp_programs.py --mode all`

### Send a single test order
```powershell
python test_client.py
```
This sends a predefined order (OrderID 101) to `127.0.0.1:6666`.

### Send orders from JSON files
Use any TCP client (e.g., `nc`, `PowerShell`) to pipe a JSON file to port 6666:
```powershell
Get-Content test_order_single.json -Raw | ForEach-Object {
    $tcp = New-Object System.Net.Sockets.TcpClient('127.0.0.1', 6666)
    $stream = $tcp.GetStream()
    $bytes = [System.Text.Encoding]::UTF8.GetBytes($_)
    $stream.Write($bytes, 0, $bytes.Length)
    $stream.Close()
    $tcp.Close()
}
```

### Order JSON Format

Each order follows this structure:

```json
{
  "name": "Client Name",
  "NIF": 123456789,
  "OrderID": 1001,
  "orders": [
    {
      "type": "RWW",
      "quantity": 5,
      "DDate": 10,
      "Penalty": 2.0
    }
  ]
}
```

- `type`: Workpiece type (`RWW`, `SWW`, `RWM`, `SWM`, `RMM`, `SMM`)
- `DDate`: Delivery date in days from now (1 day = 60 seconds simulation time)
- `Penalty`: Euro penalty per day of delay
- Multiple order entries can be grouped under a single `OrderID`
- Batch files (arrays of orders) send multiple OrderIDs at once

## Notes
- The test orders simulate various scheduling scenarios: urgency, high volume, mixed types, and penalty optimization.
- After sending, verify order intake in the ERP dashboard (`http://localhost:8501`) or query PostgreSQL directly.
