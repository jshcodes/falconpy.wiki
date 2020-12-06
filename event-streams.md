# event-streams
## refreshActiveStreamSession
Refresh an active event stream. Use the URL shown in a GET /sensors/entities/datafeed/v2 response.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __action_name__ | query | _string_ | Action name. Allowed value is refresh_active_stream_session. |
| :white_check_mark: | __appId__ | query | _string_ | Label that identifies your connection. Max: 32 alphanumeric characters (a-z, A-Z, 0-9). |
| :white_check_mark: | __partition__ | path | _integer_ | Partition to request data for. |
## listAvailableStreamsOAuth2
Discover all event streams in your environment

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __appId__ | query | _string_ | Label that identifies your connection. Max: 32 alphanumeric characters (a-z, A-Z, 0-9). |
| | __format__ | query | _string_ | Format for streaming events. Valid values: json, flatjson |
