* `GET /v1/filing/institutions/{lei}/filings/{period_name}` - Returns [[Filing JSON]] for the passed in LEI and period code.
    * See sequence [[Sequence - Get Filing]]
    * If no filing started, returns a `204 NO_CONTENT` code.
* `POST /v1/filing/institutions/{lei}/filings/{period_name}` - Returns newly created [[Filing JSON]] for the passed in LEI and period code.
* `POST /v1/filing/institutions/{lei}/filings/{period_name}/sign` - 'Signs' the Filing based on passed in filing id.  Returns a [[Filing JSON]] with confirmation ID.
  * See sequence [[Sequence - Sign Filing]]