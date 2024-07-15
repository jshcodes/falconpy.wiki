![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Container Alerts service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.4.2-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[ReadContainerAlertsCountBySeverity](#readcontaineralertscountbyseverity)__</td></tr><tr><td>PEP8</td><td>[read_counts_by_severity](#readcontaineralertscountbyseverity)</td></tr></table> | Get Container Alert counts by severity. |
| <table><tr><td colspan='2'>__[ReadContainerAlertsCount](#readcontaineralertscount)__</td></tr><tr><td>PEP8</td><td>[read_counts](#readcontaineralertscount)</td></tr></table> | Search Container Alerts by the provided search criteria. |
| <table><tr><td colspan='2'>__[SearchAndReadContainerAlerts](#searchandreadcontaineralerts)__</td></tr><tr><td>PEP8</td><td>[search_and_read](#searchandreadcontaineralerts)</td></tr></table> | Search Container Alerts by the provided search criteria. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.

### ReadContainerAlertsCountBySeverity
Get Container Alert counts by severity.

#### PEP8 method name
*read_counts_by_severity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-security/aggregates/container-alerts/count-by-severity/v1`|

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Search Container Alerts using a query in Falcon Query Language (FQL). Supported filters:  `cid`, `container_id`, `last_seen` |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.read_counts_by_severity(filter="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.ReadContainerAlertsCountBySeverity(filter="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("ReadContainerAlertsCountBySeverity", parameters=PARAMS)

print(response)
```

### ReadContainerAlertsCount
Search Container Alerts by the provided search criteria

#### PEP8 method name
*read_counts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-security/aggregates/container-alerts/count/v1`|

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Search Container Alerts using a query in Falcon Query Language (FQL). Supported filters:  cid,last_seen |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.read_counts(filter="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.ReadContainerAlertsCount(filter="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("ReadContainerAlertsCount", parameters=PARAMS)

print(response)
```

### SearchAndReadContainerAlerts
Search Container Alerts by the provided search criteria

#### PEP8 method name
*search_and_read*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-security/combined/container-alerts/v1`|

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Search Container Alerts using a query in Falcon Query Language (FQL). Supported filters:  cid,container_id,last_seen,name,severity |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The upper-bound on the number of records to retrieve. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The offset from where to begin. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The fields to sort the records on. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.search_and_read(filter="string",
                                  limit=integer,
                                  offset=integer,
                                  sort="string"
                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerAlerts

# Do not hardcode API credentials!
falcon = ContainerAlerts(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.SearchAndReadContainerAlerts(filter="string",
                                               limit=integer,
                                               offset=integer,
                                               sort="string"
                                               )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("SearchAndReadContainerAlerts",
                          filter="string",
                          limit=integer,
                          offset=integer,
                          sort="string"
                          )
print(response)
```

