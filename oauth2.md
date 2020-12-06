# oauth2
## oauth2RevokeToken
Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __token__ | formData | _string_ | The OAuth2 access token you want to revoke.  Include your API client ID and secret in basic auth format (`Authorization: basic <encoded API client ID and secret>`) in your request header. |
## oauth2AccessToken
Generate an OAuth2 access token

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __client_id__ | formData | _string_ | The API client ID to authenticate your API requests. For information on generating API clients, see [API documentation inside Falcon](https://falcon.crowdstrike.com/support/documentation/1/crowdstrike-api-introduction-for-developers). |
| :white_check_mark: | __client_secret__ | formData | _string_ | The API client secret to authenticate your API requests. For information on generating API clients, see [API documentation inside Falcon](https://falcon.crowdstrike.com/support/documentation/1/crowdstrike-api-introduction-for-developers). |
| | __member_cid__ | formData | _string_ | For MSSP Master CIDs, optionally lock the token to act on behalf of this member CID |
