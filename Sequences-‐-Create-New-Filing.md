```mermaid
---
title: Create New Filing
---
sequenceDiagram
    alt if 204 on GET /v1/filing/institutions/{lei}/filings/{period_name}
    frontend->>filing_api: POST /v1/filing/institutions/{lei}/filings/{period_name}
    filing_api->>submission_repo: create_new_filing(lei, period)
    filing_api-->>frontend: return FilingDTO
    end
```