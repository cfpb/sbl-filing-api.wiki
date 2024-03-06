**Sign Filing**
```mermaid
---
title: Sign Submission
---
sequenceDiagram
    actor Authenticated User
    alt all Filing.tasks == COMPLETED
    Authenticated User->>frontend: Sign/Accept Filing
    frontend->>filing_api: POST /v1/filing/institutions/{lei}/filings/{period_name}/sign
    filing_api->>submission_repo: get_filing(id)
    submission_repo-->>filing_api: return FilingDAO
    filing_api->>user-fi-api: See "Verify Active LEI"
    alt verify FilingDAO.tasks state and active LEI
        filing_api->>filing_api: generate confirmation id
        filing_api->>submission_repo: get_filing(filing_id)
        submission_repo-->>filing_api: return FilingDAO
        filing_api->>FilingDAO: set filing sign task = COMPLETED, user=request.user
        filing_api->>FilingDAO: state=FILING_COMPLETE, confirmation_id=confirmation_id
        filing_api->>submission_repo: upsert_filing(dao)
        filing_api-->>frontend: return FilingDAO (with new confirmation_id)
      end
    end
```