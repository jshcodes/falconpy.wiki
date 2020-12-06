# detects
## GetAggregateDetects
Get detect aggregates as specified via json in request body.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ | Query criteria and settings |
## UpdateDetectsByIdsV2
Modify the state, assignee, and visibility of detections

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ | This endpoint modifies attributes (state and assignee) of detections.   This endpoint accepts a query formatted as a JSON array of key-value pairs. You can update one or more attributes one or more detections with a single request.  **`assigned_to_uuid` values**  A user ID, such as `1234567891234567891`  **`ids` values**  One or more detection IDs, which you can find with the `/detects/queries/detects/v1` endpoint, the Falcon console, or the Streaming API.  **`show_in_ui` values**  - `true`: This detection is displayed in Falcon - `false`: This detection is not displayed in Falcon. Most commonly used together with the `status` key's `false_positive` value.  **`status` values**  - `new` - `in_progress` - `true_positive` - `false_positive` - `ignored`  **`comment` values** Optional comment to add to the detection. Comments are displayed with the detection in Falcon and usually used to provide context or notes for other Falcon users. A detection can have multiple comments over time. |
## GetDetectSummaries
View information about detections

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ | View key attributes of detections, including the associated host, [disposition](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#patterndispositionvalue), objective/tactic/technique, adversary, and more. Specify one or more detection IDs (max 1000 per request). Find detection IDs with the `/detects/queries/detects/v1` endpoint, the Falcon console, or the Streaming API. |
## QueryDetects
Search for detection IDs that match a given query

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first detection to return, where `0` is the latest detection. Use with the `limit` parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The maximum number of detections to return in this response (default: 9999; max: 9999). Use with the `offset` parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort detections using these options:  - `first_behavior`: Timestamp of the first behavior associated with this detection - `last_behavior`: Timestamp of the last behavior associated with this detection - `max_severity`: Highest severity of the behaviors associated with this detection - `max_confidence`: Highest confidence of the behaviors associated with this detection - `adversary_id`: ID of the adversary associated with this detection, if any - `devices.hostname`: Hostname of the host where this detection was detected  Sort either `asc` (ascending) or `desc` (descending). For example: `last_behavior|asc` |
| | __filter__ | query | _string_ | Filter detections using a query in Falcon Query Language (FQL) An asterisk wildcard `*` includes all results.   Common filter options include:  - `status` - `device.device_id` - `max_severity`  The full list of valid filter options is extensive. Review it in our [documentation inside the Falcon console](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#detections_fql). |
| | __q__ | query | _string_ | Search all detection metadata for the provided string |
