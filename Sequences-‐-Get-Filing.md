```mermaid
---
title: Get Filing
---
sequenceDiagram
    loop for each lei from GET ME
    frontend->>filing_api: GET /v1/filing/institutions/{lei}/filings/{period_name}
    filing_api->>submission_repo: get_filing(lei, period)
    filing_api-->>frontend: return FilingDTO
    end
```