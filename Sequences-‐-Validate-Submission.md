**Validation Submission**
```mermaid
---
title: Validate Submission 
---
sequenceDiagram
    submission_processor->>SubmissionDAO: update validation_json, state=VALIDATION_IN_PROGRESS
    submission_processor->>submission_repo: update_submission(dao)
    submission_processor->>data_validator: validate_phases
    submission_processor->>data_validator: dv.df_to_json(results_df)
    submission_processor->>SubmissionDAO: update validation_json, state=VALIDATION_WITH_ERRORS/WARNINGS/SUCCESSFUL
    submission_processor->>submission_repo: update_submission(dao)
```