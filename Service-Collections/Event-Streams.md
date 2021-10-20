![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Event Streams service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[refreshActiveStreamSession](#refreshactivestreamsession)__</td></tr><tr><td>PEP 8</td><td>[refresh_active_stream](#refreshactivestreamsession)</td></tr></table> | Refresh an active event stream. Use the URL shown in a GET /sensors/entities/datafeed/v2 response. |
| <table><tr><td colspan='2'>__[listAvailableStreamsOAuth2](#listavailablestreamsoauth2)__</td></tr><tr><td>PEP 8</td><td>[list_available_streams](#listavailablestreamsoauth2)</td></tr></table> | Discover all event streams in your environment |


### refreshActiveStreamSession
Refresh an active event stream. Use the URL shown in a [listAvailableStreamsOAuth2](#listavailablestreamsoauth2) response.

#### PEP8 method name
*refresh_active_stream*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Datatype | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __action_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The name of the action to perform. The only allowed value is `refresh_active_stream_session`. Defaults to this value if not present. |
| __appId__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Label that identifies your connection.<BR/><BR/>Max: 32 alphanumeric characters (a-z, A-Z, 0-9). |
| __partition__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="150"> | path | _integer_ | Partition to request data for. If you are using the Service Class, this will default to `0` when not specified. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import EventStreams

falcon = EventStreams(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

PARTITION = 0   #Refresh the partition we are working with

response = falcon.refresh_active_stream(action_name="string",
                                        appId="string",
                                        partition=PARTITION
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import EventStreams

falcon = EventStreams(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

PARTITION = 0   #Refresh the partition we are working with

response = falcon.refreshActiveStreamSession(action_name="string",
                                             appId="string",
                                             partition=PARTITION
                                             )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {              # You can also pass action_name here
    "appId": "string"   # instead of using the keyword argument
}

PARTITION = 0   #Refresh the partition we are working with

response = falcon.command("refreshActiveStreamSession",
                          parameters=PARAMS,
                          partition=PARTITION,
                          action_name="string"
                          )
print(response)

```

### listAvailableStreamsOAuth2
Discover all event streams in your environment

#### PEP8 method name
*list_available_streams*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Datatype | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __appId__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Label that identifies your connection.<BR/><BR/>Max: 32 alphanumeric characters (a-z, A-Z, 0-9). |
| __format__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Format for streaming events.<BR/><BR/>Valid values: `json`, `flatjson` |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="85"> | query | _string_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import EventStreams

falcon = EventStreams(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

response = falcon.list_available_streams(appId="string", format="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import EventStreams

falcon = EventStreams(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

response = falcon.listAvailableStreamsOAuth2(appId="string", format="string")
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "appId": "string",
    "format": "string"
}

response = falcon.command("listAvailableStreamsOAuth2", parameters=PARAMS)
print(response)

```

