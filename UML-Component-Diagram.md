# UML Component Diagram (High-Level Architecture)

This diagram shows the structural modules within the C++ ERP and Python MES, and how they connect to the PostgreSQL database and PLC.

```mermaid
flowchart TD
    subgraph "ERP System (C++)"
        TCP[TCP Listener Port 6666]
        JSON[JSON Parser]
        Planner[Production & Purchasing Planner]
        DB_CPP[DB Connector]

        TCP --> JSON
        JSON --> Planner
        Planner --> DB_CPP
    end

    subgraph "PostgreSQL Database (Persistence)"
        DB[(Shared Database)]
    end

    subgraph "MES System (Python)"
        DB_PY[DB Connector]
        Scheduler[Priority Scheduler Algorithm]
        UI[Graphical User Interface]
        OPC_Client[OPC-UA Client]

        DB_PY --> Scheduler
        Scheduler --> OPC_Client
        Scheduler --> UI
    end

    subgraph "Shop Floor"
        PLC[Codesys PLC - OPC-UA Server]
    end

    Client((Clients)) -- "JSON Files" --> TCP
    DB_CPP -- "Read/Write Orders" --> DB
    DB -- "Read Orders / Write Stats" --> DB_PY
    OPC_Client -- "OPC-UA over IP" --> PLC
```

## Key Takeaways

- Decoupling: PostgreSQL between ERP and MES supports disconnected operation and recovery without data loss.
- Clear Responsibilities: ERP handles order intake and high-level planning; MES handles execution algorithms and shop-floor UI.
