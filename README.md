# System Architecture
## Intelligent Real Estate Data Automation System

> Based on SRS v3.1 (Simplified for WhatsApp-Only Workflow)

---

## 1. Architecture Overview

```mermaid
graph TB
    subgraph DataSource["📱 Data Sources"]
        WA[("WhatsApp Groups<br/>Orascom, Emaar,<br/>Palm Hills, Sodic")]
    end

    subgraph Ingestion["🔌 Ingestion Layer"]
        EVO["Evolution API<br/>Webhook Receiver"]
        GV["Group<br/>Verification"]
        QUEUE["Message Queue"]
    end

    subgraph Processing["⚙️ Processing Engine"]
        ROUTER["File Type Router"]
        
        subgraph Modules["Processing Modules"]
            MA["Module A<br/>Excel Handler"]
            MB["Module B<br/>PDF Handler"]
            MC["Module C<br/>Text Handler"]
            MD["Module D<br/>Image Handler"]
        end
        
        VAL["Validation Layer"]
        ER["Entity Resolution<br/>(4-Layer)"]
        CD["Conflict Detection"]
    end

    subgraph Database["💾 Data Layer"]
        PG[("PostgreSQL<br/>Master DB")]
        REDIS[("Redis<br/>Cache")]
        FILES[("File Storage<br/>Cloud/Local")]
    end

    subgraph Interface["🖥️ User Interface"]
        SEARCH["Search API<br/>Natural Language"]
        BROKER["Broker<br/>Dashboard"]
        ADMIN["Admin<br/>Dashboard"]
    end

    WA --> EVO
    EVO --> GV
    GV -->|Verified| QUEUE
    GV -->|Unknown| ADMIN
    QUEUE --> ROUTER
    ROUTER --> MA & MB & MC & MD
    MA & MB & MC & MD --> VAL
    VAL --> ER
    ER --> CD
    CD -->|Auto-Update| PG
    CD -->|Large Change| ADMIN
    PG --> SEARCH
    SEARCH --> BROKER
    REDIS -.-> SEARCH
    FILES -.-> MB & MD

    style DataSource fill:#e1f5fe
    style Ingestion fill:#fff3e0
    style Processing fill:#f3e5f5
    style Database fill:#e8f5e9
    style Interface fill:#fce4ec
```

---

## 2. Component Architecture

### 2.1 Ingestion Layer

```mermaid
flowchart LR
    subgraph WhatsApp["WhatsApp Integration"]
        A["Evolution API<br/>Webhook"] --> B{"Group<br/>Verified?"}
        B -->|Yes| C["Download<br/>& Store File"]
        B -->|No| D["Queue for<br/>Admin Approval"]
        C --> E["Calculate<br/>SHA-256 Hash"]
        E --> F{"Duplicate<br/>Check"}
        F -->|New| G["Route to<br/>Processor"]
        F -->|Duplicate| H["Log &<br/>Skip"]
    end

    style A fill:#00897b,color:#fff
    style G fill:#4caf50,color:#fff
    style D fill:#ff9800,color:#fff
    style H fill:#9e9e9e,color:#fff
```

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **Evolution API Webhook** | Receives WhatsApp messages & files | HTTP/REST Endpoint |
| **Group Verifier** | Validates sender group against approved list | PostgreSQL lookup |
| **File Storage** | Stores files with structure: `Data/WhatsApp/{Group}/{Date}/{File}` | Cloud Storage / Local FS |
| **Duplicate Detector** | Prevents reprocessing using SHA-256 hash | Redis + PostgreSQL |

---

### 2.2 Processing Engine

#### Module Architecture

```mermaid
graph TB
    subgraph Router["File Type Router"]
        R["Incoming File"]
        R --> PDF{"PDF?"}
        R --> EXCEL{"Excel?"}
        R --> TEXT{"Text?"}
        R --> IMG{"Image?"}
    end

    PDF -->|Yes| B["Module B<br/>PDF Handler"]
    EXCEL -->|Yes| A["Module A<br/>Excel Handler"]
    TEXT -->|Yes| C["Module C<br/>Text Handler"]
    IMG -->|Yes| D["Module D<br/>Image Handler"]

    subgraph ModuleB["Module B - PDF Handler"]
        B --> B1["Text Extraction<br/>(PyMuPDF)"]
        B1 --> B2{"Word Count?"}
        B2 -->|">1000"| B3["Full Text → LLM"]
        B2 -->|"<100"| B4["Gold Page → Vision"]
        B3 --> B5["Structured JSON<br/>Unit Data"]
        B4 --> B5
    end

    subgraph ModuleA["Module A - Excel Handler"]
        A --> A1["Extract Headers<br/>+ 3 Sample Rows"]
        A1 --> A2["LLM Column<br/>Mapping"]
        A2 --> A3{"Confidence<br/>>80%?"}
        A3 -->|Yes| A4["Process All Rows"]
        A3 -->|No| A5["Flag for Review"]
    end

    subgraph ModuleC["Module C - Text Handler"]
        C --> C1["Regex Entity<br/>Extraction"]
        C1 --> C2["Context Window<br/>(Last 5 msgs)"]
        C2 --> C3{"Confidence<br/>≥70%?"}
        C3 -->|Yes| C4["Create Pending<br/>Change"]
        C3 -->|No| C5["Log & Ignore"]
    end

    subgraph ModuleD["Module D - Image Handler"]
        D --> D1["Vision Model<br/>Classification"]
        D1 --> D2{"Type?"}
        D2 -->|"Marketing"| D3["Save to<br/>Media Assets"]
        D2 -->|"Data Table"| D4["OCR → Module C"]
    end

    style B fill:#2196f3,color:#fff
    style A fill:#4caf50,color:#fff
    style C fill:#ff9800,color:#fff
    style D fill:#9c27b0,color:#fff
```

---

### 2.3 Entity Resolution (4-Layer System)

```mermaid
flowchart TD
    NEW["New Unit Data"] --> L1

    subgraph Layer1["Layer 1: Exact Match (Free)"]
        L1["LOWER(TRIM(name))"]
        L1 -->|Match| R1["✅ Map to Existing<br/>Confidence: 100%"]
        L1 -->|No Match| L2
    end

    subgraph Layer2["Layer 2: Normalized Match (Free)"]
        L2["Remove spaces/special chars"]
        L2 -->|Match| R2["✅ Map to Existing<br/>Confidence: 95%"]
        L2 -->|No Match| L3
    end

    subgraph Layer3["Layer 3: Semantic Similarity"]
        L3["Sentence Transformers<br/>(Local Embeddings)"]
        L3 -->|">95%"| R3["✅ Map to Existing<br/>Confidence: 90%"]
        L3 -->|"85-95%"| L4
        L3 -->|"<85%"| NEW2["✅ Create New Unit"]
    end

    subgraph Layer4["Layer 4: Attribute Comparison (Free)"]
        L4["Compare: Type, Price,<br/>Area, Location"]
        L4 --> SCORE["Calculate Score<br/>(0-100 points)"]
        SCORE -->|"≥90"| R4["✅ Auto-Map"]
        SCORE -->|"70-90"| REV["⚠️ Review Required"]
        SCORE -->|"<70"| NEW3["✅ Create New Unit"]
    end

    style Layer1 fill:#e8f5e9
    style Layer2 fill:#e3f2fd
    style Layer3 fill:#fff3e0
    style Layer4 fill:#fce4ec
```

---

### 2.4 Conflict Detection Flow

```mermaid
flowchart TD
    DATA["Incoming Data"] --> COMPARE["Compare with<br/>Existing Record"]
    
    COMPARE --> CHECK{"Price Change<br/>%?"}
    
    CHECK -->|"≤15%"| AUTO["✅ Auto-Update<br/>(Small Change)"]
    CHECK -->|">15%"| FLAG["⚠️ Flag for Review"]
    
    subgraph SpecialCases["Special Cases"]
        SC1["SOLD → AVAILABLE<br/>🔴 URGENT Review"]
        SC2["Manual Override Field<br/>🟠 Admin Approval"]
        SC3["Area Change >20%<br/>🟡 Likely Different Units"]
    end
    
    FLAG --> QUEUE["Review Queue"]
    QUEUE --> ADMIN["Admin Decision"]
    ADMIN -->|Approve| UPDATE["Update Database"]
    ADMIN -->|Reject| KEEP["Keep Existing"]
    
    AUTO --> LOG["Log Change<br/>to History"]
    UPDATE --> LOG

    style AUTO fill:#4caf50,color:#fff
    style FLAG fill:#ff9800,color:#fff
    style SC1 fill:#f44336,color:#fff
```

---

## 3. Data Architecture

### 3.1 Database Schema (Core Tables)

```mermaid
erDiagram
    PROJECTS ||--o{ UNITS : contains
    PROJECTS ||--o{ WHATSAPP_GROUPS : linked_to
    UNITS ||--o{ UNIT_HISTORY : has
    UNITS ||--o{ CONFLICTS : has
    UNITS ||--o{ MEDIA_ASSETS : has
    WHATSAPP_GROUPS ||--o{ INGESTION_LOG : receives
    WHATSAPP_GROUPS ||--o{ PENDING_CHANGES : creates

    PROJECTS {
        int id PK
        varchar name
        varchar developer
        varchar location
        varchar project_status
        tsvector search_vector
    }

    UNITS {
        int id PK
        int project_id FK
        varchar unit_name
        varchar base_type
        decimal price_total
        decimal total_area_sqm
        int bedrooms
        jsonb search_tags
        varchar status
        int confidence_score
        boolean manual_override
        timestamp updated_at
    }

    UNIT_HISTORY {
        int id PK
        int unit_id FK
        varchar field_name
        text old_value
        text new_value
        varchar changed_by
        jsonb row_snapshot
        timestamp changed_at
    }

    WHATSAPP_GROUPS {
        int id PK
        varchar group_jid
        varchar group_name
        varchar developer_name
        boolean verified
        boolean is_active
    }

    CONFLICTS {
        int id PK
        int unit_id FK
        varchar field_name
        text existing_value
        text new_value
        decimal change_percentage
        varchar priority
        varchar status
        timestamp review_sla
    }

    PENDING_CHANGES {
        int id PK
        int target_unit_id FK
        varchar field_to_change
        text proposed_value
        jsonb extracted_entities
        int confidence_score
        varchar status
        timestamp expires_at
    }

    SYNONYMS {
        int id PK
        varchar term1
        varchar term2
        int project_id FK
        boolean approved
    }
```

### 3.2 Data Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: Unit Created
    
    AVAILABLE --> RESERVED: Hold Placed
    RESERVED --> AVAILABLE: Hold Released
    RESERVED --> SOLD: Contract Signed
    AVAILABLE --> SOLD: Direct Sale
    
    SOLD --> ARCHIVED: After 90 days
    ARCHIVED --> PURGED: After 365 days
    
    AVAILABLE --> NOT_AVAILABLE: Withdrawn
    NOT_AVAILABLE --> AVAILABLE: Re-listed

    state SOLD {
        [*] --> ActiveSold
        ActiveSold --> RecentSold: 90 days
    }
    
    state ARCHIVED {
        [*] --> Stored
        Stored --> SoftDeleted: 365 days
    }
```

---

## 4. Infrastructure Architecture

### 4.1 Deployment Topology

```mermaid
graph TB
    subgraph Cloud["☁️ Cloud Infrastructure"]
        LB["Load Balancer<br/>SSL Termination"]
        
        subgraph AppCluster["Application Cluster"]
            API1["API Server 1"]
            API2["API Server 2"]
            WORKER1["Processing Worker 1"]
            WORKER2["Processing Worker 2"]
        end
        
        subgraph DataCluster["Data Cluster"]
            PG_PRIMARY[("PostgreSQL<br/>Primary")]
            PG_REPLICA[("PostgreSQL<br/>Replica")]
            REDIS_CLUSTER[("Redis<br/>Cluster")]
        end
        
        subgraph Storage["Storage"]
            S3["Object Storage<br/>(Files/Media)"]
            BACKUP["Backup Storage<br/>(Daily/Hourly)"]
        end
        
        subgraph External["External Services"]
            EVO_API["Evolution API<br/>(WhatsApp)"]
            LLM_API["LLM API<br/>(Gemini/OpenAI)"]
            EMBED["Embeddings<br/>(Local Sentence-Transformers)"]
        end
    end

    USERS["👥 Brokers/Admins"] --> LB
    WA["📱 WhatsApp"] --> EVO_API
    EVO_API --> LB
    
    LB --> API1 & API2
    API1 & API2 --> REDIS_CLUSTER
    API1 & API2 --> PG_PRIMARY
    PG_PRIMARY --> PG_REPLICA
    
    WORKER1 & WORKER2 --> PG_PRIMARY
    WORKER1 & WORKER2 --> S3
    WORKER1 & WORKER2 --> LLM_API
    WORKER1 & WORKER2 --> EMBED
    
    PG_PRIMARY --> BACKUP
    S3 --> BACKUP

    style Cloud fill:#e3f2fd
    style AppCluster fill:#fff3e0
    style DataCluster fill:#e8f5e9
    style Storage fill:#fce4ec
    style External fill:#f3e5f5
```

### 4.2 Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Backend API** | FastAPI (Python) | REST API, Webhook handling |
| **Task Queue** | Celery + Redis | Async file processing |
| **Database** | PostgreSQL 15+ | Primary data store with JSONB, Full-text search |
| **Cache** | Redis | Session, rate limiting, conversation context |
| **File Storage** | S3-compatible / Local | PDF, Excel, Images storage |
| **LLM** | Gemini 1.5 Flash / GPT-4o-mini | Text extraction, search parsing |
| **Embeddings** | Sentence-Transformers (local) | Entity resolution similarity |
| **PDF Processing** | PyMuPDF | Text extraction |
| **Frontend** | React / Next.js | Broker & Admin dashboards |
| **Monitoring** | Prometheus + Grafana | Metrics, alerts |

---

## 5. API Architecture

### 5.1 Core Endpoints

```mermaid
graph LR
    subgraph Public["Public APIs"]
        P1["POST /api/search<br/>Natural language search"]
        P2["GET /api/units/{id}<br/>Unit details"]
        P3["GET /api/projects<br/>List projects"]
    end

    subgraph Webhook["Webhook APIs"]
        W1["POST /webhooks/whatsapp<br/>Evolution API callback"]
    end

    subgraph Admin["Admin APIs"]
        A1["GET /admin/review-queue<br/>Pending conflicts"]
        A2["POST /admin/conflicts/{id}/resolve<br/>Approve/Reject"]
        A3["POST /admin/groups/verify<br/>Approve WhatsApp group"]
        A4["POST /admin/units/{id}/rollback<br/>Restore previous state"]
        A5["GET /admin/analytics<br/>Dashboard metrics"]
    end

    style Public fill:#4caf50,color:#fff
    style Webhook fill:#2196f3,color:#fff
    style Admin fill:#ff9800,color:#fff
```

### 5.2 Search API Flow

```mermaid
sequenceDiagram
    participant B as Broker
    participant API as Search API
    participant LLM as LLM Service
    participant DB as PostgreSQL
    participant Cache as Redis

    B->>API: POST /api/search<br/>{"query": "3BR pool under 10M"}
    
    API->>Cache: Check query cache
    Cache-->>API: Cache miss
    
    API->>LLM: Parse natural language
    LLM-->>API: {base_type: "3BR", features: ["pool"], max_price: 10M}
    
    API->>DB: Execute ranked SQL query
    DB-->>API: 15 matching units
    
    API->>Cache: Store results (5 min TTL)
    API-->>B: {results: [...], total: 15, time_ms: 245}
```

---

## 6. Security Architecture

```mermaid
graph TB
    subgraph External["External Security"]
        TLS["TLS 1.3<br/>All connections"]
        WEBHOOK_SIG["Webhook Signature<br/>Verification"]
    end

    subgraph Auth["Authentication"]
        OAUTH["OAuth 2.0 / JWT"]
        SESSION["8-hour Sessions"]
        MFA["Optional MFA<br/>(Admin)"]
    end

    subgraph Authz["Authorization"]
        BROKER["Broker Role<br/>Search + View"]
        ADMIN["Admin Role<br/>Full Access"]
        API_KEY["API Keys<br/>Service-to-Service"]
    end

    subgraph Data["Data Protection"]
        ENCRYPT_REST["Encryption at Rest<br/>(Database)"]
        ENCRYPT_FIELDS["Field-level Encryption<br/>(Sensitive Data)"]
        AUDIT["Complete Audit Trail<br/>(7 Year Retention)"]
    end

    External --> Auth --> Authz --> Data

    style External fill:#f44336,color:#fff
    style Auth fill:#ff9800,color:#fff
    style Authz fill:#2196f3,color:#fff
    style Data fill:#4caf50,color:#fff
```

---

## 7. Monitoring & Observability

### 7.1 Key Metrics Dashboard

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **Search Response Time** | < 2 seconds (p95) | > 5 seconds |
| **Processing Success Rate** | > 95% | < 90% |
| **Review Queue Size** | < 10 items | > 50 items |
| **API Cost (Daily)** | < $10 USD | > $24 USD (80% budget) |
| **Webhook Latency** | < 3 seconds | > 10 seconds |
| **Database Connections** | < 80% pool | > 90% pool |

### 7.2 Alert Channels

```mermaid
graph LR
    ALERT["Alert Triggered"] --> SEV{"Severity?"}
    
    SEV -->|Critical| SMS["📱 SMS + Email"]
    SEV -->|High| EMAIL["📧 Email + Slack"]
    SEV -->|Medium| SLACK["💬 Slack Only"]
    SEV -->|Low| LOG["📝 Log Only"]

    style SMS fill:#f44336,color:#fff
    style EMAIL fill:#ff9800,color:#fff
    style SLACK fill:#2196f3,color:#fff
    style LOG fill:#9e9e9e,color:#fff
```

---

## 8. Scalability Considerations

### 8.1 Capacity Planning

| Resource | Phase 1 (Pilot) | Phase 2 (Rollout) | Phase 3 (Scale) |
|----------|-----------------|-------------------|-----------------|
| **Units** | 500 | 10,000 | 100,000 |
| **Brokers** | 20 | 100 | 500 |
| **Files/Day** | 50 | 200 | 1,000 |
| **Searches/Day** | 200 | 1,000 | 10,000 |
| **API Cost/Month** | $100 | $200 | $300 |

### 8.2 Scaling Strategy

```mermaid
graph TB
    subgraph Horizontal["Horizontal Scaling"]
        H1["Add API Servers<br/>(Behind LB)"]
        H2["Add Processing Workers<br/>(Celery)"]
        H3["Read Replicas<br/>(PostgreSQL)"]
    end

    subgraph Vertical["Vertical Scaling"]
        V1["Increase DB Resources<br/>(CPU/RAM)"]
        V2["Expand Redis Memory"]
    end

    subgraph Optimization["Optimization"]
        O1["Query Optimization<br/>(Indexes, Partitioning)"]
        O2["Caching Strategy<br/>(LLM responses, searches)"]
        O3["Batch Processing<br/>(Similar files together)"]
    end

    LOAD["Increased Load"] --> Horizontal
    LOAD --> Vertical
    LOAD --> Optimization
```

---

## 9. Cost Optimization Strategy

```mermaid
pie title Monthly API Budget Distribution ($300)
    "LLM Processing (PDFs)" : 150
    "Search Query Parsing" : 50
    "Vision Model (Images)" : 50
    "Buffer/Contingency" : 50
```

| Strategy | Savings |
|----------|---------|
| **Local Embeddings** | 100% vs API embeddings |
| **Text-first PDF extraction** | 60% fewer Vision calls |
| **LLM Response Caching** | ~20% fewer API calls |
| **Batch Similar Files** | ~15% token reduction |
| **Use Gemini Flash vs GPT-4** | ~70% cost reduction |

---

## 10. Folder Structure

```
brokers/
├── 📁 src/
│   ├── 📁 api/                 # FastAPI application
│   │   ├── main.py             # App entry point
│   │   ├── routes/             # API endpoints
│   │   │   ├── search.py
│   │   │   ├── units.py
│   │   │   ├── admin.py
│   │   │   └── webhooks.py
│   │   ├── models/             # Pydantic schemas
│   │   └── middleware/         # Auth, CORS, logging
│   │
│   ├── 📁 processing/          # File processing modules
│   │   ├── router.py           # File type router
│   │   ├── module_a_excel.py
│   │   ├── module_b_pdf.py
│   │   ├── module_c_text.py
│   │   └── module_d_image.py
│   │
│   ├── 📁 core/                # Business logic
│   │   ├── entity_resolution.py
│   │   ├── conflict_detection.py
│   │   ├── search_engine.py
│   │   └── data_lifecycle.py
│   │
│   ├── 📁 db/                  # Database layer
│   │   ├── models.py           # SQLAlchemy models
│   │   ├── migrations/         # Alembic migrations
│   │   └── queries/            # Raw SQL queries
│   │
│   ├── 📁 services/            # External integrations
│   │   ├── evolution_api.py    # WhatsApp integration
│   │   ├── llm_service.py      # Gemini/OpenAI
│   │   └── storage_service.py  # File storage
│   │
│   └── 📁 workers/             # Celery tasks
│       ├── celery_app.py
│       └── tasks.py
│
├── 📁 frontend/                # React/Next.js app
│   ├── 📁 components/
│   ├── 📁 pages/
│   │   ├── search/
│   │   └── admin/
│   └── 📁 styles/
│
├── 📁 config/
│   ├── config.yml              # Application config
│   └── .env.example
│
├── 📁 data/                    # WhatsApp file storage
│   └── WhatsApp/{Group}/{Date}/
│
├── 📁 tests/
│   ├── unit/
│   └── integration/
│
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

> **Document Version**: 1.0  
> **Based on**: SRS v3.1 (Simplified)  
> **Production Readiness**: 9/10 for WhatsApp-only use case
