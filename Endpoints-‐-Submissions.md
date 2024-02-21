* `GET /v1/filing/institutions/{lei}/filings/{period_name}/submissions` - returns all [[Submission JSON]] objects for the passed in filing id
* `GET /v1/filing/institutions/{lei}/filings/{period_name}/submissions/latest` - returns the most current [[Submission JSON]] object for the passed in filing id
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901141972
* `GET /v1/filing/institutions/{lei}/filings/{period_name}/submissions/{id}` - return specific [[Submission JSON]] object for passed in submission id
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901163301
* `POST /v1/filing/institutions/{lei}/filings/{period_name}/submissions` - Uploads a submission file.  This will generate and return a new [[Submission JSON]]
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901153313
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901156603