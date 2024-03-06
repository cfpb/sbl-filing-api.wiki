* `GET /v1/filing/institutions/{lei}/filings/{period_name}` - Returns [[Filing JSON]] for the passed in LEI and period code.
    * See sequence [[Sequences ‐ Get Filing]]
    * If no filing started, returns a `204 NO_CONTENT`
* `POST /v1/filing/institutions/{lei}/filings/{period_name}` - Returns newly created [[Filing JSON]] for the passed in LEI and period code.
  * No body is expected here, however the code currently supports receiving a FilingDTO so if the frontend wants to send a JSON object with lei, filing_period and potentially institution_snapshot_id, this could be done to start the Filing.
* `POST /v1/filing/institutions/{lei}/filings/{period_name}/sign` - 'Signs' the Filing based on passed in filing id.  Returns a [[Filing JSON]] with confirmation ID.
  * See sequence [[Sequences ‐ Sign Filing]]