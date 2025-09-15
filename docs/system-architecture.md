# Crystal System Architecture (Proposed)

This diagram reflects the updated plan: Elastic Stack with tiered ingestion, dual-source RCA, and privacy-first processing. It shows core components, data flows, and where embeddings are used (Phase 3+).

## Components Overview

```mermaid
flowchart LR
  subgraph ElectronApp[Crystal App (Electron)]
    FE[Frontend (React/Vite)]
    MAIN[Main Process (TS)]
    FE -->|IPC| MAIN
  end

  subgraph Observability[Observability (Main)]
    LDS[LogDigestionService]
    PF[Privacy Filters + Field Selection]
    TIR[TieredIngestionRouter]
    AGG[Aggregation Engine]
  end

  ElectronApp -->|logs/events| LDS
  LDS --> PF --> TIR
  TIR -->|Tier 3 (100% local)| LES[(Local Elasticsearch Cluster)]
  AGG -.->|Tier 2 (aggregates)| EC[(Elastic Cloud Minimal)]
  TIR -->|Tier 1 (critical sanitized)| EC

  subgraph IngestEdge[Ingest Edge]
    FB[Filebeat/Elastic Agent]
    IP[ES Ingest Pipelines (grok/gsub/drop_fields)]
  end

  FB -->|system/service logs| LES
  LES --> IP

  subgraph APM[Tracing]
    APMAgent[Elastic APM Agents]
    APMServer[APM Server (local)]
  end

  MAIN -->|W3C tracecontext| APMAgent --> APMServer --> LES

  subgraph RCA[RCA & Graph]
    DQ[Dual-Source Query Layer]
    NEO[(Neo4j)]
    BRIDGE[Elastic→Neo4j Bridge]
    PGRMint[PGRM Judge (internal)]
  end

  LES --> DQ
  EC --> DQ
  DQ -->|service deps/traces| BRIDGE --> NEO

  subgraph KB[老师傅 (MCP) — Knowledge Base & RAG]
    IDX[KB/Ticket Indexers]
    EMB[Embeddings (embeddinggemma-300m)]
    RERANK[Reranker (bge-rerank-v2-m3)]
    ESIDX[(Elastic Index with dense_vector)]
    PGRMext[PGRM Service (external API)]
  end

  PF -->|sanitized text| IDX --> EMB --> ESIDX
  DQ -->|query text| EMB --> ESIDX -->|KNN| RERANK --> PGRMext --> DQ
  DQ -->|suspects+explanations| PGRMint --> DQ

  classDef comp fill:#1e90ff22,stroke:#1e90ff,stroke-width:1px;
  classDef store fill:#3cb37122,stroke:#3cb371,stroke-width:1px;
  class ElectronApp,Observability,APM,RCA,KB,IngestEdge comp;
  class LES,EC,NEO,ESIDX store;
  %% Note: PGRMext lives outside the Crystal app (external service)
```

## Ingestion and RCA Sequence

```mermaid
sequenceDiagram
  autonumber
  participant FE as Frontend
  participant MAIN as Main (TS)
  participant LDS as LogDigestionService
  participant PF as Privacy Filters
  participant TIR as TieredIngestionRouter
  participant LES as Local Elasticsearch
  participant EC as Elastic Cloud (Minimal)
  participant DQ as Dual-Source Query
  participant PGRMext as PGRM Service (external)
  participant PGRMint as PGRM Judge (internal)

  FE->>MAIN: User action triggers error/log
  MAIN->>LDS: emit({ level, message, err, ctx })
  LDS->>PF: sanitize(payload)
  PF-->>LDS: sanitized payload (+trace.id)
  LDS->>TIR: classify(sanitized)
  alt Critical/Error
    TIR->>LES: index full-fidelity (Tier 3)
    TIR->>EC: index sanitized + refId (Tier 1)
  else Info/Debug
    TIR->>LES: index full-fidelity (Tier 3)
  end

  rect rgb(245,245,245)
  Note over LES,EC: Later during investigation
  DQ->>EC: trends/ML anomaly query (cloud)
  DQ->>LES: full details and traces (local)
  DQ-->>DQ: correlate via trace.id/refId
  end

  rect rgb(240,248,255)
  Note over DQ,PGRMext: 老师傅 retrieval gating (external)
  DQ->>PGRMext: /judge/retrieval on top-N candidates
  PGRMext-->>DQ: accept/reject + scores
  end

  rect rgb(248,240,255)
  Note over DQ,PGRMint: Internal RCA suspect judging
  DQ->>PGRMint: suspects + short explanations
  PGRMint-->>DQ: scores + brief reasons
  end
```

## Notes
- Privacy is enforced in-process (PF) and at the ingest edge (ES ingest pipelines).
- Tiered routing: Tier 3 always local; Tier 1/2 are sanitized subsets.
- Embeddings are used only for RAG/KG search (Phase 3+), not for ingestion.
- Elastic’s APM provides W3C trace context to correlate logs, metrics, traces.
