* `GET /v1/filing/institutions/{lei}/filings/{period_name}/contact-info` - Returns a [[Contact Info JSON]] for the passed in LEI and period code.  This can also be obtained from [[Sequences ‐ Get Filing]] since it will be part of the Filing object.

* `PUT /v1/filing/institutions/{lei}/filings/{period_name}/contact-info` - Takes in a new [[Contact Info JSON]] and returns the stored object.