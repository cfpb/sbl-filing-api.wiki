* `GET /v1/filing/{period_name}` - Returns all [[Filing JSON]] for a period, based on the LEIs in the user access token
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901120061
* `POST /v1/filing/{lei}/filings/{id}` - Post updates to filing object, expected body contains [[Filing JSON]] object.  Updates may be Filing Task state change, or Filing contact information.
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1932515231
* `POST /v1/filing/{lei}/filings/{filing_id}/sign` - 'Signs' the Filing based on passed in filing id.  Returns a [[Filing JSON]] with confirmation ID and updated task states.
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901167955