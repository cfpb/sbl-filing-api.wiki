* `GET /v1/filing/institutions/{lei}/filings/{period_name}` - Returns all [[Filing JSON]] for a period, based on the LEIs in the user access token
    * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901120061
    * If no filing started, return a `204` code and no body.
* `POST /v1/filing/institutions/{lei}/filings/{period_name}` - Returns all [[Filing JSON]] for a period, based on the LEIs in the user access token
* `POST /v1/filing/institutions/{lei}/filings/{period_name}/sign` - 'Signs' the Filing based on passed in filing id.  Returns a [[Filing JSON]] with confirmation ID and updated task states.
* * See sequence https://github.com/cfpb/sbl-filing-api/issues/34#issuecomment-1901167955