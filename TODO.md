# Crystal Privacy Filter Layer & RCA Implementation TODO

## MVP Roadmap

The following MVPs provide incremental, testable slices aligned with the Elastic tiered ingestion plan, enabling parallel workstreams and early feedback.

- MVP 1: Privacy Filter Baseline (maps to 1.1, 1.2, 1.3.4 subset)
  - Scope:
    - Implement baseline PII filters and field selection matrices.
    - Provide composable filter registry and in-memory secure mapping.
    - Unit tests for redaction patterns and field selection decisions.
  - Files:
    - `shared/src/types/observability.ts`
    - `main/src/services/privacy/filters/pii-filters.ts`
    - `main/src/services/privacy/filters/index.ts`
    - `main/src/services/privacy/field-selection.ts`
    - `main/src/services/privacy/__tests__/pii-filters.spec.ts`
  - Acceptance Criteria:
    - Given sample payloads with emails/keys/passwords, output is redacted.
    - Field selection yields expected Always/Never/Conditional results.

- MVP 2: Local Observability Baseline (maps to 1.3.1, 1.3.3 Tier 3 only)
  - Scope:
    - Initialize Elastic APM wrapper (dev mode), no external network required.
    - Implement `TieredIngestionRouter` to route all events to Tier 3 (local only).
    - Define local storage handler interface (no-op or in-memory queue).
    - Config surface for sampling and tier toggles.
  - Files:
    - `main/src/services/observability/apm/init-elastic-apm.ts`
    - `main/src/services/observability/tiered-ingestion-router.ts`
    - `main/src/services/observability/sinks/local-storage-handler.ts`
    - `main/src/config/observability.config.ts`
    - `shared/src/types/observability.ts`
  - Acceptance Criteria:
    - Calling `observabilityService.ingest(event)` returns a Tier 3 decision.
    - Router decisions are unit-testable and deterministic for sample events.

- MVP 3: Tiered Cloud Path + Sanitization (maps to 1.3.2, 1.3.3 Tier 1, 1.3.4)
  - Scope:
    - Introduce cloud ingestion client interface (no network; mock writer).
    - Apply multi-layer PII filtering + field selection for cloud-bound data.
    - Route error/critical events to Tier 1 with generated reference IDs.
  - Files:
    - `main/src/services/observability/sinks/cloud-ingestion-client.ts`
    - `main/src/services/observability/reference-id-mapper.ts`
    - `main/src/services/observability/aggregation-engine.ts` (stub)
    - `main/src/services/privacy/filters/pii-filters.ts` (extend)
    - `main/src/services/privacy/field-selection.ts` (extend)
  - Acceptance Criteria:
    - Unit tests show Tier 1 routing for errors with sanitized payloads.
    - Reference IDs are generated and mapped for local↔cloud correlation.

- MVP 4: Elastic→Neo4j Thin Slice (maps to 1.3.5, 2.2 bridge)
  - Scope:
    - Build a minimal bridge that transforms a mock trace into nodes/edges.
    - No live ES/Neo4j required: accept mock documents, return graph DTO.
  - Files:
    - `main/src/services/observability/elastic-to-neo4j-bridge.ts`
    - `main/src/services/observability/__tests__/bridge.spec.ts`
  - Acceptance Criteria:
    - Given a trace with spans, produce a consistent dependency graph DTO.

Notes:
- These MVPs are code-structure and test-first; wiring to real clusters/cloud can follow without refactors.
- Keep interfaces stable to allow parallel work across privacy, router, and sinks.

Docs:
- System architecture: docs/system-architecture.md
- MVP 1–3 diagram: docs/system-architecture-mvp.md

## Phase 1: Privacy Filter Layer & Observability Foundation

### 1.1 Core Privacy Infrastructure
- [ ] Create privacy filter base interfaces (`IPrivacyFilter`, `ISecureVault`)
- [ ] Implement secure vault for storing filtered/original data mappings
- [ ] Create privacy pattern registry (PII, API keys, credentials, etc.)
- [ ] Build privacy context analyzer (determine sensitivity levels)
- [ ] Implement privacy audit logger
- [ ] Create privacy filter configuration management

### 1.2 Privacy Filter Implementations
- [ ] **Input Privacy Filter** (`inputPrivacyFilter.ts`)
  - [ ] PII detection and redaction (emails, SSNs, credit cards)
  - [ ] API key anonymization with secure mapping
  - [ ] Credential filtering (passwords, tokens, certificates)
  - [ ] Context-aware filtering based on data sensitivity
- [ ] **Log Privacy Filter** (`contextAwareLogFilter.ts`)
  - [ ] Real-time log stream filtering
  - [ ] Stack trace sanitization
  - [ ] Environment variable filtering
  - [ ] Database query parameter redaction
- [ ] **RCA Context Filter** (`rcaContextFilter.ts`)
  - [ ] Telemetry data filtering for RCA engine
  - [ ] Graph node/edge privacy protection
  - [ ] Incident context sanitization

### 1.3 Observability Platform Implementation
**DECISION: Elastic Stack with Tiered Ingestion Architecture**

**Rationale**: After thorough analysis, Elastic Stack with tiered ingestion provides:
- Complete data control (100% stored locally)
- Privacy-compliant cloud usage (only 5-6% sanitized data to cloud)
- Built-in correlation for RCA (automatic trace.id propagation)
- Cost optimization (~$100-200/month vs $900+/month for full cloud)
- Managed Kibana and ML without maintenance overhead

#### Implementation Architecture:
- **Tier 1 (5% → Cloud)**: Critical errors & anomalies (sanitized)
- **Tier 2 (1% → Cloud)**: Aggregated metrics & trends
- **Tier 3 (100% → Local)**: Complete data with full fidelity

#### 1.3.1 Local Elastic Stack Deployment
- [ ] Deploy 3-node Elasticsearch cluster locally
  - [ ] Master node configuration (8GB RAM, 4 vCPU)
  - [ ] Data nodes configuration (2x 16GB RAM, 8 vCPU)
  - [ ] Configure index templates for daily rotation
  - [ ] Set up ILM policies for 30-day retention
- [ ] Install and configure APM Server locally
- [ ] Deploy Filebeat and Metricbeat agents
- [ ] Set up local Kibana instance for development

#### 1.3.2 Elastic Cloud Setup
- [ ] Provision Elastic Cloud account (14-day trial)
- [ ] Configure minimal cloud deployment
  - [ ] Small Elasticsearch instance for critical events
  - [ ] Managed Kibana for visualization
  - [ ] ML node for anomaly detection
- [ ] Set up secure connection from local to cloud
- [ ] Configure cross-cluster search

#### 1.3.3 Tiered Ingestion Router
- [ ] Implement `TieredIngestionRouter` class
  - [ ] Event classification logic
  - [ ] Tier assignment algorithm
  - [ ] Routing decision engine
- [ ] Build Tier 1 Critical Events handler
  - [ ] Error detection and classification
  - [ ] PII sanitization for cloud
  - [ ] Stack trace anonymization
  - [ ] Reference ID generation for local correlation
- [ ] Build Tier 2 Aggregation Engine
  - [ ] Minute-level aggregation buffers
  - [ ] Statistical calculations (p50, p95, p99)
  - [ ] Trend analysis preparation
  - [ ] Batch upload scheduler
- [ ] Build Tier 3 Local Storage handler
  - [ ] Complete data preservation
  - [ ] Daily index rotation
  - [ ] Compression strategies

#### 1.3.4 Privacy-Preserving Cloud Ingestion
- [ ] Implement multi-layer PII filtering
  - [ ] Email redaction patterns
  - [ ] SSN/Credit card detection
  - [ ] API key/token removal
  - [ ] Password sanitization
- [ ] Create field selection matrices
  - [ ] Always forward list (trace.id, error.type)
  - [ ] Never forward list (user.email, credentials)
  - [ ] Conditional forward logic
- [ ] Build reference ID system
  - [ ] Local-to-cloud ID mapping
  - [ ] Bidirectional lookup tables
  - [ ] TTL management

#### 1.3.5 RCA Integration with Tiered Data
- [ ] Implement dual-source query system
  - [ ] Cloud query for trends and ML insights
  - [ ] Local query for detailed investigation
  - [ ] Result correlation and merging
- [ ] Build distributed trace reconstruction
  - [ ] Trace assembly from local storage
  - [ ] Anomaly overlay from cloud ML
  - [ ] Timeline correlation
- [ ] Create RCA-specific dashboards
  - [ ] Local Kibana for sensitive data
  - [ ] Cloud Kibana for aggregated views
  - [ ] Unified RCA investigation view

### 1.4 Privacy Integration Testing
- [ ] Create privacy filter test suite
- [ ] Build privacy violation detection tests
- [ ] Implement performance impact assessment
- [ ] Create compliance verification framework

## Phase 2: RCA Engine (GraphDebugRival) Integration

### 2.1 Telemetry Ingestion System
- [ ] **Elastic APM Integration**
  - [ ] Configure APM agents for automatic tracing
  - [ ] Set up W3C trace context propagation
  - [ ] Implement custom transaction naming
  - [ ] Configure sampling rates (10% for normal, 100% for errors)
- [ ] **OpenTelemetry SDK Integration**
  - [ ] Configure OTel collectors/bridges to Elastic APM
  - [ ] Implement custom instrumentations for Crystal operations
  - [ ] Set up privacy-filtered telemetry pipelines
- [ ] **eBPF Probes** (for external program monitoring)
  - [ ] System call tracing
  - [ ] Network I/O monitoring
  - [ ] File system activity tracking
  - [ ] Process lifecycle monitoring
- [ ] **OTel Collector Configuration**
  - [ ] Privacy-aware data processing pipelines
  - [ ] Real-time stream processing with Apache Flink
  - [ ] Data enrichment and correlation

### 2.2 Topology Graph Builder
- [ ] **Neo4j Integration**
  - [ ] Graph schema design for system topology
  - [ ] Real-time graph updates from telemetry
  - [ ] Privacy-filtered node/edge creation
- [ ] **Elastic-to-Neo4j Bridge**
  - [ ] Query Elasticsearch for service dependencies
  - [ ] Transform traces to graph nodes/edges
  - [ ] Maintain trace.id correlation
- [ ] **Graph Agents Architecture**
  - [ ] Topology Explorer Agent
  - [ ] Anomaly Detective Agent
  - [ ] Root Cause Analyst Agent
  - [ ] Impact Assessor Agent
  - [ ] Remediation Planner Agent
- [ ] **Induced Subgraph Creation**
  - [ ] Incident-specific graph extraction
  - [ ] Temporal graph slicing
  - [ ] Privacy-aware graph analytics

### 2.3 RCA Analytics Engine
- [ ] **Statistical Anomaly Detection** (Merlion/Kats)
  - [ ] Time series analysis
  - [ ] Outlier detection algorithms
  - [ ] Trend analysis and forecasting
- [ ] **Cascading Analytics**
  - [ ] Fault propagation analysis
  - [ ] Dependency impact assessment
  - [ ] Performance degradation tracking
- [ ] **LangGraph Integration** for Agentic RCA
  - [ ] Multi-agent workflow orchestration
  - [ ] LLM-powered root cause reasoning
  - [ ] Automated incident report generation
- [ ] **PGRM (Promptable Reward Model) for RCA**
  - [ ] PGRM core (prompts, schemas, fusion logic)
  - [ ] Internal RCA PGRM judge adapter (local provider)
  - [ ] Thresholds and fusion weights (α, β, γ, τrca)
  - [ ] Small eval set (10–20) and calibration metrics
  - [ ] Config keys: `RCA_PGRM_ENABLED`, `RCA_PGRM_PROVIDER=local|http`, `RCA_PGRM_TAU_SIM`, `RCA_PGRM_TAU_RCA`

### 2.4 RCA Orchestration
- [ ] Create RCA pipeline coordinator
- [ ] Implement incident severity classification
- [ ] Build automated RCA report generation
- [ ] Create human handoff mechanisms

## Phase 3: Advanced MCP Services

### 3.1 Memory & Ticket Management MCP (OpenMemory)
- [ ] **OpsMemory Blackboard Implementation**
  - [ ] Shared memory space for agent coordination
  - [ ] Cross-session knowledge persistence
  - [ ] Privacy-filtered memory storage
- [ ] **Guardrails Policy Advisor**
  - [ ] PII policy enforcement
  - [ ] SLA timer management
  - [ ] Change window compliance
  - [ ] Automated policy violation detection
- [ ] **Ticket Semantic Search**
  - [ ] Vector database integration (Pinecone/Weaviate)
  - [ ] Embedding generation for tickets
  - [ ] Similarity search algorithms
  - [ ] Historical ticket pattern matching
  - [ ] Retrieval defaults: see 3.x Embeddings & Reranking (Cloud)

### 3.2 Knowledge Base MCP (老师傅 - Laoshi Fu)
- [ ] **Graph-RAG Implementation** (`youtu-graphrag`)
  - [ ] Knowledge graph construction from incidents
  - [ ] Vector-based graph traversal
  - [ ] Multi-hop reasoning capabilities
- [ ] **KBAgent Development**
  - [ ] Past incident search and retrieval
  - [ ] Method of Procedure (MoP) extraction
  - [ ] Resolution snippet generation
  - [ ] Success/failure pattern analysis
- [ ] **Integration with RCA Engine**
  - [ ] Automatic knowledge base updates
  - [ ] Similar incident detection
  - [ ] Remediation suggestion ranking
  - [ ] Retrieval defaults: see 3.x Embeddings & Reranking (Cloud)
- [ ] **PGRM Integration (External API)**
  - [ ] Retrieval gating via PGRM /judge/retrieval
  - [ ] RCA suspect/explanation rerank via PGRM /judge/rca
  - [ ] Config: endpoint, auth, batch APIs, thresholds (τsim, τrca)
  - [ ] Config keys: `PGRM_ENDPOINT`, `PGRM_AUTH`, `PGRM_TAU_SIM`, `PGRM_TAU_RCA`

### 3.x Embeddings & Reranking (Cloud)
- [ ] Configure default cloud RAG stack
  - [ ] Embeddings: `embeddinggemma-300m` (fast recall)
  - [ ] Reranker: `BAAI/bge-reranker-v2-m3` (cross-encoder)
- [ ] Retrieval flow
  - [ ] Sanitize text → embed query with embeddinggemma-300m
  - [ ] Elastic KNN (cosine, L2-normalized vectors) `top_k=200`
  - [ ] Optional hybrid: RRF merge with BM25
  - [ ] Rerank `top_k` with bge-rerank-v2-m3 → keep `top_n=20–40`
- [ ] Index mapping
  - [ ] `dense_vector` field with correct dimension and `index: true`
  - [ ] Store chunk text + metadata; add BM25 fields
  - [ ] Pre-normalize vectors for cosine similarity
- [ ] Privacy guardrails
  - [ ] Apply PII filters and field selection before embedding
  - [ ] Exclude secrets/IDs; prefer summaries/templates
- [ ] Config keys
  - [ ] `EMBEDDINGS_PROVIDER=vertex|hf|openai|ollama`
  - [ ] `EMBEDDINGS_MODEL=embeddinggemma-300m`
  - [ ] `RERANK_PROVIDER=hf-inference|sagemaker|vertex`
  - [ ] `RERANK_MODEL=BAAI/bge-reranker-v2-m3`
  - [ ] `RETRIEVE_K=200`, `RERANK_K=40`

### 3.3 Federated Learning MCP
- [ ] **Anonymous Pattern Extraction**
  - [ ] API error pattern anonymization
  - [ ] Privacy-preserving feature extraction
  - [ ] Differential privacy implementation
- [ ] **Federation Network**
  - [ ] Decentralized learning protocol
  - [ ] Model aggregation mechanisms
  - [ ] Privacy-preserving model updates
- [ ] **Query Interface**
  - [ ] Similar pattern matching
  - [ ] Prevention code retrieval
  - [ ] Cross-organization learning

### 3.4 MCP Interoperability
- [ ] Create unified MCP service registry
- [ ] Implement cross-MCP communication protocols
- [ ] Build MCP service discovery
- [ ] Create MCP health monitoring

## Phase 4: Orchestration & Automation

### 4.1 Crystal Orchestrator Enhancement
- [ ] **Clear Layer Separation**
  - [ ] Crystal internal operations interfaces
  - [ ] External program operation interfaces
  - [ ] Sandbox boundary definitions
- [ ] **Program Sandbox Implementation**
  - [ ] Isolated execution environments
  - [ ] Resource limitation controls
  - [ ] Privacy-filtered I/O monitoring
- [ ] **Signal Router**
  - [ ] Multi-source signal aggregation
  - [ ] Priority-based routing
  - [ ] Context-aware filtering

### 4.2 RCA Operator Agent
- [ ] **Signal Analysis**
  - [ ] Alarm burst detection
  - [ ] Anomaly pattern recognition
  - [ ] Forecast flag analysis
- [ ] **Priority System**
  - [ ] Issue severity classification
  - [ ] SLA impact assessment
  - [ ] Business criticality scoring
- [ ] **Runbook Selector**
  - [ ] Automated runbook matching
  - [ ] Context-aware selection
  - [ ] Success probability ranking
- [ ] **Ticket Decision Engine**
  - [ ] Automated vs manual escalation
  - [ ] Stakeholder notification
  - [ ] Approval workflow integration

### 4.3 Automated Remediation
- [ ] **Claude Code Integration**
  - [ ] Privacy-filtered context passing
  - [ ] Automated fix generation
  - [ ] Solution verification
- [ ] **Remediation Orchestrator**
  - [ ] Multi-step fix coordination
  - [ ] Rollback mechanisms
  - [ ] Success validation
- [ ] **Human Handoff**
  - [ ] Manual intervention triggers
  - [ ] Context preservation
  - [ ] Approval workflows

## Phase 5: Integration & Deployment

### 5.1 System Integration
- [ ] End-to-end privacy filter testing
- [ ] RCA engine performance optimization
- [ ] MCP service integration testing
- [ ] Automated remediation validation

### 5.2 Monitoring & Observability
- [ ] Privacy compliance monitoring
- [ ] RCA engine health metrics
- [ ] MCP service performance tracking
- [ ] System-wide observability dashboard
- [ ] PGRM metrics and drift
  - [ ] Judge latency, accept/reject rates
  - [ ] Calibration checks (reliability), drift alerts

### 5.3 Documentation & Training
- [ ] Architecture documentation
- [ ] Privacy compliance guidelines
- [ ] Operator training materials
- [ ] Incident response playbooks

## Updated Cost Projections

### Infrastructure Costs
- **Local Elasticsearch Cluster**: ~$500-700/month (VMs/hardware)
- **Elastic Cloud (Minimal)**: ~$100-200/month
  - Critical events storage: ~$50/month
  - Managed Kibana: ~$50/month
  - ML node: ~$100/month
- **Total**: ~$600-900/month (vs $2000+ for full cloud)

### Data Volume Planning
- **Daily Ingestion**: 100GB total
  - Tier 1 to Cloud: 5GB (5%)
  - Tier 2 to Cloud: 1GB aggregates
  - Tier 3 Local: 100GB (100%)
- **Monthly Cloud Storage**: ~180GB
- **Monthly Local Storage**: ~3TB (with replication: 6TB)

## Key Design Decisions Updated

1. **Observability Platform**: Elastic Stack with Tiered Ingestion
   - Local storage for data sovereignty
   - Cloud for managed services and ML
   - Automatic correlation via trace.id

2. **Privacy Architecture**: Three-tier filtering
   - Tier 1: Sanitized critical events
   - Tier 2: Statistical aggregates only
   - Tier 3: Complete local storage

3. **RCA Data Sources**: Dual-source strategy
   - Local Elasticsearch for detailed investigation
   - Cloud Elastic for ML insights and trends
   - Neo4j for advanced graph algorithms when needed

4. **Cost Optimization**: 94% reduction in cloud costs
   - Only 6% of data goes to cloud
   - Aggressive PII filtering
   - Smart aggregation strategies

## Success Criteria

- [ ] Zero PII leakage in all data pipelines
- [ ] <5 second RCA initial response time
- [ ] >90% automated remediation success rate
- [ ] Full audit trail for all privacy operations
- [ ] Seamless integration with existing Crystal workflows

## Dependencies

- Neo4j (graph database)
- Apache Flink (stream processing)
- Elastic Stack (Elasticsearch, Kibana, APM Server, Beats)
- Redis (caching layer)
- Vector database (Pinecone/Weaviate)
- Ollama (local LLM)
- Elastic APM + OpenTelemetry (telemetry)
- LangGraph (agent orchestration)

## Risk Mitigation

- Privacy violation detection and automatic remediation
- RCA engine fallback to manual processes
- MCP service circuit breakers
- Comprehensive logging and audit trails
- Regular privacy compliance audits
