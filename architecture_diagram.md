# Multi-Agent Citizen Portal - Architecture Diagram

## System Architecture Overview

```mermaid
graph TB
    %% User Interface Layer
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
        API_CLIENT[API Clients]
    end

    %% API Gateway
    subgraph "API Gateway"
        FASTAPI[FastAPI Server]
        AUTH[Authentication]
        RATE_LIMIT[Rate Limiting]
    end

    %% LangGraph Orchestration
    subgraph "LangGraph Orchestration"
        WORKFLOW[Workflow Manager]
        STATE[State Management]
        DECISION[Decision Engine]
    end

    %% Agent Ecosystem
    subgraph "Agent Ecosystem"
        SCHEME_AGENT[Scheme Discovery Agent]
        QUERY_AGENT[Query Processing Agent]
        DATA_AGENT[Data Retrieval Agent]
        FORM_AGENT[Form Filling Agent]
        CACHE_AGENT[Caching Agent]
        NETWORK_AGENT[Network Optimization Agent]
    end

    %% Data Layer
    subgraph "Data Layer"
        NEONDB[(NeonDB)]
        SCHEME_DB[Scheme Database]
        USER_DB[User Profiles]
        CACHE_DB[Cache Storage]
        CONV_DB[Conversation History]
    end

    %% External Services
    subgraph "External Services"
        GOV_SITES[Government Websites]
        FORM_SITES[Form Websites]
        PDF_SERVICES[PDF Services]
    end

    %% Scraping Services
    subgraph "Scraping Services"
        WEB_SCRAPER[Web Scraper]
        PDF_PARSER[PDF Parser]
        FORM_ANALYZER[Form Analyzer]
    end

    %% Connections
    WEB --> FASTAPI
    MOBILE --> FASTAPI
    API_CLIENT --> FASTAPI

    FASTAPI --> AUTH
    FASTAPI --> RATE_LIMIT
    FASTAPI --> WORKFLOW

    WORKFLOW --> STATE
    WORKFLOW --> DECISION
    WORKFLOW --> SCHEME_AGENT
    WORKFLOW --> QUERY_AGENT
    WORKFLOW --> DATA_AGENT
    WORKFLOW --> FORM_AGENT
    WORKFLOW --> CACHE_AGENT
    WORKFLOW --> NETWORK_AGENT

    SCHEME_AGENT --> WEB_SCRAPER
    DATA_AGENT --> WEB_SCRAPER
    FORM_AGENT --> FORM_ANALYZER
    FORM_AGENT --> PDF_PARSER

    WEB_SCRAPER --> GOV_SITES
    FORM_ANALYZER --> FORM_SITES
    PDF_PARSER --> PDF_SERVICES

    SCHEME_AGENT --> SCHEME_DB
    QUERY_AGENT --> SCHEME_DB
    DATA_AGENT --> SCHEME_DB
    CACHE_AGENT --> CACHE_DB
    WORKFLOW --> CONV_DB
    AUTH --> USER_DB

    SCHEME_DB --> NEONDB
    USER_DB --> NEONDB
    CACHE_DB --> NEONDB
    CONV_DB --> NEONDB
```

## Data Flow Architecture

### 1. Scheme Discovery Flow

```mermaid
sequenceDiagram
    participant GS as Government Sites
    participant WS as Web Scraper
    participant SDA as Scheme Discovery Agent
    participant DB as NeonDB

    GS->>WS: Scrape scheme data
    WS->>SDA: Raw scheme information
    SDA->>SDA: Categorize and process
    SDA->>DB: Store structured data
```

### 2. User Query Processing Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as FastAPI
    participant LG as LangGraph
    participant QPA as Query Processing Agent
    participant CA as Caching Agent
    participant DRA as Data Retrieval Agent

    U->>API: Ask question about scheme
    API->>LG: Route to workflow
    LG->>QPA: Process query
    QPA->>CA: Check cache for data
    alt Data available in cache
        CA->>QPA: Return cached data
    else Data not available
        QPA->>DRA: Fetch fresh data
        DRA->>DRA: Scrape relevant site
        DRA->>CA: Update cache
        DRA->>QPA: Return fresh data
    end
    QPA->>API: Generate response
    API->>U: Return answer
```

### 3. Form Filling Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as FastAPI
    participant LG as LangGraph
    participant FFA as Form Filling Agent
    participant FA as Form Analyzer
    participant PDF as PDF Parser

    U->>API: Submit form (PDF/URL)
    API->>LG: Route to form workflow
    LG->>FFA: Process form request
    FFA->>FA: Analyze form structure
    FA->>FFA: Return form fields
    FFA->>PDF: Parse PDF if needed
    PDF->>FFA: Return form data
    FFA->>FFA: Map user data to form
    FFA->>API: Return filled form
    API->>U: Provide completed form
```

## Agent Interaction Matrix

| Agent                          | Primary Function            | Input               | Output                 | Dependencies                        |
| ------------------------------ | --------------------------- | ------------------- | ---------------------- | ----------------------------------- |
| **Scheme Discovery Agent**     | Scrape & categorize schemes | Government websites | Structured scheme data | Web Scraper                         |
| **Query Processing Agent**     | Handle user questions       | User queries        | Intelligent responses  | Caching Agent, Data Retrieval Agent |
| **Data Retrieval Agent**       | Fetch missing data          | User queries        | Fresh scheme data      | Web Scraper                         |
| **Form Filling Agent**         | Automate form completion    | Form files/URLs     | Filled forms           | Form Analyzer, PDF Parser           |
| **Caching Agent**              | Optimize performance        | Data requests       | Cached responses       | NeonDB                              |
| **Network Optimization Agent** | Handle slow connections     | Network conditions  | Optimized content      | Caching Agent                       |

## Key Architectural Patterns

### 1. **Agent-Based Architecture**

- Each agent has a specific responsibility
- Agents communicate through LangGraph orchestration
- Loose coupling between agents
- Easy to add new agents or modify existing ones

### 2. **Event-Driven Processing**

- Asynchronous message handling
- Real-time updates and notifications
- Scalable event processing
- Fault tolerance through retry mechanisms

### 3. **Caching Strategy**

- **L1 Cache**: In-memory (Redis)
- **L2 Cache**: Database cache
- **L3 Cache**: CDN for static content
- **Cache Invalidation**: Time-based and content-based

### 4. **Data Flow Optimization**

- **Progressive Loading**: Load essential content first
- **Compression**: Gzip compression for text content
- **Image Optimization**: WebP format with fallbacks
- **CDN Integration**: Global content delivery

## Performance Considerations

### 1. **Scalability**

- **Horizontal Scaling**: Add more agent instances
- **Load Balancing**: Distribute requests across agents
- **Database Sharding**: Partition data by scheme categories
- **Microservices**: Independent deployment of agents

### 2. **Caching Strategy**

- **Predictive Caching**: Pre-load likely needed data
- **Intelligent Invalidation**: Smart cache refresh
- **Multi-level Caching**: Memory → Redis → Database
- **Cache Warming**: Proactive data loading

### 3. **Network Optimization**

- **Bandwidth Detection**: Automatic quality adjustment
- **Progressive Enhancement**: Basic → Enhanced features
- **Offline Support**: Cached content when offline
- **Compression**: Multiple compression algorithms

## Security Architecture

### 1. **Data Protection**

- **Encryption**: AES-256 for data at rest
- **TLS**: End-to-end encryption in transit
- **Access Control**: Role-based permissions
- **Audit Logging**: Complete activity tracking

### 2. **API Security**

- **Rate Limiting**: Prevent abuse and DoS
- **Authentication**: JWT with refresh tokens
- **Input Validation**: Comprehensive sanitization
- **CORS**: Controlled cross-origin access

### 3. **Scraping Ethics**

- **Respectful Scraping**: Rate limiting and delays
- **Terms Compliance**: Respect website terms
- **Data Attribution**: Proper source acknowledgment
- **Legal Compliance**: Government data usage rights

This architecture provides a robust, scalable, and maintainable platform for your multi-agent citizen portal with intelligent caching, network optimization, and automated form filling capabilities.
