* `GET /v1/filing/institutions/{lei}/filings/{period_name}` - Returns [[Filing JSON]] for the passed in LEI and period code.
    * See sequence [[Sequences ‐ Get Filing]]
    * If no filing started, returns a `204 NO_CONTENT`
* `POST /v1/filing/institutions/{lei}/filings/{period_name}` - Returns newly created [[Filing JSON]] for the passed in LEI and period code.
  * No body is expected here.  The new filing object is constructed from the lei and period in the path.
  * 409 CONFLICT code is returned if a POST is made for an existing Filing
* `POST /v1/filing/institutions/{lei}/filings/{period_name}/sign` - 'Signs' the Filing based on passed in filing id.  Returns a [[Filing JSON]] with confirmation ID.
  * See sequence [[Sequences ‐ Sign Filing]]
* `PUT /v1/filing/institutions/{lei}/filings/{period_name}/institution-snapshot-id` - Updates the institution_snapshot_id in the Filing object.  Expects a [[SnapshotUpdate JSON]] and returns the updated [[Filing JSON]]