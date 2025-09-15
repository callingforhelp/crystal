# Crystal System Architecture — MVP 1–3 Focus

This simplified view highlights only the components used in MVP 1–3: privacy filters, in-process log digestion, tiered routing (Tier 3 only at first), and APM initialization. No cloud dependency is required for MVP 1–2; MVP 3 introduces a mock cloud sink and sanitization.

## Components (MVP 1–3)

```mermaid
flowchart LR
  subgraph App[Crystal App]
    FE[Frontend]
    MAIN[Main Process]
    FE -->|IPC| MAIN
  end

  subgraph Obs[Observability (Main)]
    LDS[LogDigestionService]
    PF[Privacy Filters + Field Selection]
    TIR[TieredIngestionRouter]
    LSH[Local Storage Handler (iface)]
    CCI[Cloud Ingestion Client (mock iface)]
  end

  subgraph APM[Tracing]
    APMAgent[Elastic APM Agent (init wrapper)]
  end

  App -->|logs/events| LDS --> PF --> TIR
  MAIN --> APMAgent

  %% MVP Routing
  TIR -->|Tier 3 (local only)| LSH
  TIR -. MVP3: critical sanitized .-> CCI

  classDef comp fill:#1e90ff22,stroke:#1e90ff,stroke-width:1px;
  class App,Obs,APM comp;
  %% Note: PGRM is not part of MVP 1–3 (introduced later in RCA & MCP)
```

## Sequence (MVP 1–3)

```mermaid
sequenceDiagram
  autonumber
  participant MAIN as Main (TS)
  participant LDS as LogDigestionService
  participant PF as Privacy Filters
  participant TIR as TieredIngestionRouter
  participant LSH as Local Storage (iface)
  participant CCI as Cloud Client (mock)

  MAIN->>LDS: emit(log/event)
  LDS->>PF: sanitize()
  PF-->>LDS: sanitized payload
  LDS->>TIR: classify()
  Note over TIR: MVP 2 → always Tier 3
  TIR->>LSH: write(full-fidelity)
  Note over TIR,CCI: MVP 3 → if critical, sanitize+refId then mock forward
  TIR-->>CCI: write(sanitized, refId) (mock)
```

## Scope by MVP
- MVP 1: Implement `PF` (filters + field selection), types, and tests.
- MVP 2: Implement `APMAgent` init, `LDS`, `TIR` (Tier 3 only), and `LSH` interface.
- MVP 3: Add `CCI` interface (mock), critical-event routing, sanitization + reference IDs.
