**Get Latest Submission**
```mermaid
---
title: Get Latest Submission
---
sequenceDiagram
        frontend->>filing_api: GET /v1/filing/institutions/{lei}/filings/{period_name}/submissions/latest
        filing_api->>submission_repo: get_latest_submission(lei, filing_period)
        filing_api-->>frontend: return SubmissionDTO
```

**Get Submission**
```mermaid
---
title: Submission Status 
---
sequenceDiagram
      frontend->>filing_api: GET /v1/filing/institutions/{lei}/filings/{period_name}/submissions/{id}
      filing_api->>submission_repo: get_submission(id)
      filing_api-->>frontend: return SubmissionDTO
```

Since MVP is always showing the latest submission, either endpoint can be polled to return the status of the current Submission.