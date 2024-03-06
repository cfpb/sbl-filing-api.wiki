```mermaid
---
title: Submission Status 
---
sequenceDiagram
      frontend->>filing_api: GET /v1/filing/institutions{lei}/filings/{period_name}/contact_info
      filing_api->>submission_repo: get_contact_info(lei, period)
      filing_api-->>frontend: return ContactInfoDTO
```