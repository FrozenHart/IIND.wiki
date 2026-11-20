# UML Sequence Diagram (Execution Flow)

This diagram maps the chronological flow from client order intake to MES-driven PLC execution.

```mermaid
sequenceDiagram
    participant C as Client
    participant ERP as ERP (C++)
    participant DB as PostgreSQL
    participant MES as MES (Python)
    participant PLC as PLC (Codesys)

    C->>ERP: Send JSON Order (TCP:6666)
    ERP->>ERP: Parse JSON & Validate
    ERP->>DB: Save Order (Ensure Persistence)
    Note over DB: Order Status: Pending

    loop Every Day / Cycle
        MES->>DB: Query Pending Orders
        DB-->>MES: Return Pending Orders
        MES->>MES: Prioritize Orders to Minimize Costs
        MES->>MES: Assign Unloading Dock
        MES->>PLC: Send Execution Commands (OPC-UA)
    end

    loop Real-Time Production
        PLC-->>MES: Send Machine Status & Sensor Data (OPC-UA)
        MES->>DB: Update Machine Statistics & Order Status
        MES->>MES: Update Graphical UI
    end
```

## Key Takeaways

- Decoupling: Persistent order/state handling in PostgreSQL allows stop/resume behavior across ERP and MES.
- Clear Responsibilities: ERP owns incoming order processing and planning; MES owns scheduling, execution commands, and operational visualization.
