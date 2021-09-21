![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the OAuth2 service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[oauth2RevokeToken](#oauth2revoketoken)__</td></tr><tr><td>PEP 8</td><td>[revoke](#oauth2revoketoken)</td></tr></table> | Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan. |
| <table><tr><td colspan='2'>__[oauth2AccessToken](#oauth2accesstoken)__</td></tr><tr><td>PEP 8</td><td>[token](#oauth2accesstoken)</td></tr></table> | Generate an OAuth2 access token |


### oauth2RevokeToken
Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan.

#### PEP8 method name
*revoke*

#### Content-Type
- Consumes: _application/x-www-form-urlencoded_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __token__ | formData | _string_ | The OAuth2 access token you want to revoke.  Include your API client ID and secret in basic auth format (`Authorization: basic <encoded API client ID and secret>`) in your request header. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.oauth2 import OAuth2

falcon = OAuth2(client_id="API_CLIENT_ID_HERE",
                client_secret="API_CLIENT_SECRET_HERE"
                )

PAYLOAD = {
    "token": "string"
}

response = falcon.revoke(data=PAYLOAD)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.oauth2 import OAuth2

falcon = OAuth2(client_id="API_CLIENT_ID_HERE",
                client_secret="API_CLIENT_SECRET_HERE"
                )

PAYLOAD = {
    "token": "string"
}

response = falcon.oauth2RevokeToken(data=PAYLOAD)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "token": "string"
}

response = falcon.command("oauth2RevokeToken", data=PAYLOAD)
print(response)

```

### oauth2AccessToken
Generate an OAuth2 access token

#### PEP8 method name
*token*

#### Content-Type
- Consumes: _application/x-www-form-urlencoded_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __client_id__ | formData | _string_ | The API client ID to authenticate your API requests. For information on generating API clients, see [API documentation inside Falcon](https://falcon.crowdstrike.com/support/documentation/1/crowdstrike-api-introduction-for-developers). |
| :white_check_mark: | __client_secret__ | formData | _string_ | The API client secret to authenticate your API requests. For information on generating API clients, see [API documentation inside Falcon](https://falcon.crowdstrike.com/support/documentation/1/crowdstrike-api-introduction-for-developers). |
| | __member_cid__ | formData | _string_ | For MSSP Master CIDs, optionally lock the token to act on behalf of this member CID |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.oauth2 import OAuth2

falcon = OAuth2(client_id="API_CLIENT_ID_HERE",
                client_secret="API_CLIENT_SECRET_HERE"
                )

PAYLOAD = {
    "client_id": "string",
    "client_secret": "string",
    "member_cid": "string"
}

response = falcon.token(data=PAYLOAD)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.oauth2 import OAuth2

falcon = OAuth2(client_id="API_CLIENT_ID_HERE",
                client_secret="API_CLIENT_SECRET_HERE"
                )

PAYLOAD = {
    "client_id": "string",
    "client_secret": "string",
    "member_cid": "string"
}

response = falcon.oauth2AccessToken(data=PAYLOAD)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "client_id": "string",
    "client_secret": "string",
    "member_cid": "string"
}

response = falcon.command("oauth2AccessToken", data=PAYLOAD)
print(response)

```

