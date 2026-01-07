# NEXUS CDM - Data Platform

**Neural EXpert Unified System for Clinical Data Management**

Clinical data ingestion, schema extraction, and transformation pipeline.

## Overview

This application handles the data layer for clinical trial management:

- **Data Ingestion** - Load Excel files from multiple clinical systems
- **Schema Extraction** - Automatic column detection and typing
- **Data Harmonization** - Standardize across EDC, Lab, SAE, Coding sources
- **Unified View** - Cross-study data exploration

## Platform Architecture

```mermaid
flowchart TB
    subgraph Sources[Data Sources]
        EDC[EDC System]
        LAB[Lab System]
        SAE[Safety Database]
        COD[Coding System]
        OPS[Operations]
    end

    subgraph Ingestion[Ingestion Layer]
        I1[File Scanner]
        I2[Schema Extractor]
        I3[Data Loader]
    end

    subgraph Transform[Transformation]
        T1[Harmonization]
        T2[Validation]
        T3[Enrichment]
    end

    subgraph Storage[Unified Storage]
        DB[(Clinical Data Lake)]
    end

    EDC --> I1
    LAB --> I1
    SAE --> I1
    COD --> I1
    OPS --> I1

    I1 --> I2
    I2 --> I3
    I3 --> T1
    T1 --> T2
    T2 --> T3
    T3 --> DB

    style DB fill:#dcdcaa,color:#000
```

## Data Flow

```mermaid
sequenceDiagram
    participant Source as Data Source
    participant Scanner as File Scanner
    participant Schema as Schema Extractor
    participant Loader as Data Loader
    participant Store as Data Lake

    Source->>Scanner: Excel files
    Scanner->>Scanner: Detect file type
    Scanner->>Schema: Extract columns
    Schema->>Schema: Infer data types
    Schema->>Loader: Load with schema
    Loader->>Loader: Validate records
    Loader->>Store: Store unified data
    Store-->>Source: Ready for analytics
```

## Supported Data Sources

| Source | File Pattern | Description |
|--------|--------------|-------------|
| EDC | EDC files | Electronic Data Capture |
| Lab | Lab files | Laboratory results |
| SAE | SAE files | Serious Adverse Events |
| Coding | Coding files | Medical coding MedDRA and WHODrug |
| Query | Query files | Data queries |
| SDV | SDV files | Source Document Verification |
| Protocol | PD files | Protocol Deviations |
| Operations | Ops files | Operational metrics |

## Data Statistics

```mermaid
pie title Data Distribution by Source
    "EDC" : 35
    "Lab" : 25
    "SAE" : 15
    "Queries" : 12
    "Operations" : 8
    "Other" : 5
```

## Key Metrics

- **Studies**: 7 clinical trials
- **Patients**: 1,457 enrolled
- **Sites**: 409 active
- **Processing**: Less than 2s load time

## Setup

### Prerequisites
- Python 3.9+

### Local Installation

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

### Streamlit Cloud

1. Fork this repository
2. Connect to Streamlit Cloud
3. Add secret in app settings:
   ```toml
   OPENAI_API_KEY = "your-api-key"
   ```

## Project Structure

```
data-platform/
├── streamlit_app.py    # Main Streamlit application
├── config.py           # File patterns and study config
├── requirements.txt    # Python dependencies
├── agents/             # Agent package
│   └── tools/         # Data loading tools
└── data/              # Clinical trial datasets
    ├── Study_001/
    ├── Study_002/
    └── ...
```

## Related Apps

- [Agent Architecture](https://github.com/akash-mondal/agent-architecture) - Multi-agent AI system
- [Analytics Engine](https://github.com/akash-mondal/analytics-engine) - DQI/KRI calculations

---

*Built for NEST 2.0 Hackathon | Problem Statement 1*
