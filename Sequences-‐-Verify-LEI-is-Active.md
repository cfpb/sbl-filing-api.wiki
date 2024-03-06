**Verify LEI is Active**
```mermaid
---
title: Verify Active LEI 
---
sequenceDiagram
      filing_api->>user-fi-api: GET /v1/institutions/{lei}
      user-fi-api-->>filing_api: FinancialInstitutionWithRelationsDto
      filing_api->>FinancialInstitutionWithRelationsDto: get is_active
```