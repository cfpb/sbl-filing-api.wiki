* `GET /v1/filing/{lei}/filings/{filing_id}/submissions` - returns all [[Submission JSON]] objects for the passed in filing id
* `GET /v1/filing/{lei}/filings/{filing_id}/submissions/{id}` - return specific [[Submission JSON]] object for passed in submission id
* `POST /v1/filing/{lei}/filings/{filing_id}/submissions` - Uploads a submission file.  This will generate and return a new [[Submission JSON]]
* `POST /v1/filing/{lei}/filings/{filing_id}/submissions/{id}/sign` - 'Signs' the specific Submission based on passed in submission id.  Returns a [[Confirmation JSON]].