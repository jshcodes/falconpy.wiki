![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the IOCs service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.3.2-19F?logo=gitbook&logoColor=white) [![Deprecated](https://img.shields.io/badge/-deprecated-red)](ioc) 

> This class has been superseded by the new [IOC](IOC) service class.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[DevicesCount](#devicescount)__</td></tr><tr><td>PEP 8</td><td>[devices_count](#devicescount)</td></tr></table> | Number of hosts in your customer account that have observed a given custom IOC |
| <table><tr><td colspan='2'>__[GetIOC](#getioc)__</td></tr><tr><td>PEP 8</td><td>[get_ioc](#getioc)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[CreateIOC](#createioc)__</td></tr><tr><td>PEP 8</td><td>[create_ioc](#createioc)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[DeleteIOC](#deleteioc)__</td></tr><tr><td>PEP 8</td><td>[delete_ioc](#deleteioc)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[UpdateIOC](#updateioc)__</td></tr><tr><td>PEP 8</td><td>[update_ioc](#updateioc)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[DevicesRanOn](#devicesranon)__</td></tr><tr><td>PEP 8</td><td>[devices_ran_on](#devicesranon)</td></tr></table> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <table><tr><td colspan='2'>__[QueryIOCs](#queryiocs)__</td></tr><tr><td>PEP 8</td><td>[query_iocs](#queryiocs)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[ProcessesRanOn](#processesranon)__</td></tr><tr><td>PEP 8</td><td>[processes_ran_on](#processesranon)</td></tr></table> | Search for processes associated with a custom IOC |
| <table><tr><td colspan='2'>__[entities_processes](#entities_processes)__</td></tr><tr><td>PEP 8</td><td>[entities_processes](#entities_processes)</td></tr></table> | For the provided ProcessID retrieve the process details |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### DevicesCount
Number of hosts in your customer account that have observed a given custom IOC

#### PEP8 method name
*devices_count*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/indicators/aggregates/devices-count/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The type of the indicator.<BR/><BR/>Valid types include:<ul><li>`sha256`: A hex-encoded sha256 hash string.<BR/>Length - min: 64, max: 64.</li><li>`md5`: A hex-encoded md5 hash string.<BR/>Length - min 32, max: 32.</li><li>`domain`: A domain name.<BR/>Length - min: 1, max: 200.</li><li>`ipv4`: An IPv4 address.<BR/>Must be a valid IP address.</li><li>`ipv6`: An IPv6 address.<BR/>Must be a valid IP address.</li></ul> |
| __value__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The string representation of the indicator. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.devices_count(type="string", value="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.DevicesCount(type="string", value="string")
print(response)

```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("DevicesCount", type="string", value="string")
print(response)

```

### GetIOC
![Deprecated](https://img.shields.io/badge/-deprecated-red)

This method is deprecated.

This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used.

#### PEP8 method name
*get_ioc*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/indicators/entities/iocs/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
Keywords and arguments are ignored in deprecated methods.

#### Usage
This method and the corresponding endpoint are deprecated.

### CreateIOC
![Deprecated](https://img.shields.io/badge/-deprecated-red)

This method is deprecated.

This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used.

#### PEP8 method name
*create_ioc*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/indicators/entities/iocs/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
Keywords and arguments are ignored in deprecated methods.

#### Usage
This method and the corresponding endpoint are deprecated.

### DeleteIOC
![Deprecated](https://img.shields.io/badge/-deprecated-red)

This method is deprecated.

This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used.

#### PEP8 method name
*delete_ioc*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/indicators/entities/iocs/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
Keywords and arguments are ignored in deprecated methods.

#### Usage
This method and the corresponding endpoint are deprecated.

### UpdateIOC
![Deprecated](https://img.shields.io/badge/-deprecated-red)

This method is deprecated.

This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used.

#### PEP8 method name
*update_ioc*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/indicators/entities/iocs/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
Keywords and arguments are ignored in deprecated methods.

#### Usage
This method and the corresponding endpoint are deprecated.

### DevicesRanOn
Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1

#### PEP8 method name
*devices_ran_on*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/indicators/queries/devices/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The type of the indicator.<BR/><BR/>Valid types include:<ul><li>`sha256`: A hex-encoded sha256 hash string.<BR/>Length - min: 64, max: 64.</li><li>`md5`: A hex-encoded md5 hash string.<BR/>Length - min 32, max: 32.</li><li>`domain`: A domain name.<BR/>Length - min: 1, max: 200.</li><li>`ipv4`: An IPv4 address.<BR/>Must be a valid IP address.</li><li>`ipv6`: An IPv6 address.<BR/>Must be a valid IP address.</li></ul> |
| __value__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The string representation of the indicator. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of results to return. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting offset to begin returning results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.devices_ran_on(type="string",
                                 value="string",
                                 limit="string",
                                 offset="string"
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.DevicesRanOn(type="string",
                               value="string",
                               limit="string",
                               offset="string"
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

response = falcon.command("DevicesRanOn",
                          type="string",
                          value="string",
                          limit="string",
                          offset="string"
                          )
print(response)

```

### QueryIOCs
![Deprecated](https://img.shields.io/badge/-deprecated-red)

This method is deprecated.

This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used.

#### PEP8 method name
*query_iocs*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/indicators/queries/iocs/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
Keywords and arguments are ignored in deprecated methods.

#### Usage
This method and the corresponding endpoint are deprecated.

### ProcessesRanOn
Search for processes associated with a custom IOC

#### PEP8 method name
*processes_ran_on*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/indicators/queries/processes/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The type of the indicator.<BR/><BR/>Valid types include:<ul><li>`sha256`: A hex-encoded sha256 hash string.<BR/>Length - min: 64, max: 64.</li><li>`md5`: A hex-encoded md5 hash string.<BR/>Length - min 32, max: 32.</li><li>`domain`: A domain name.<BR/>Length - min: 1, max: 200.</li><li>`ipv4`: An IPv4 address.<BR/>Must be a valid IP address.</li><li>`ipv6`: An IPv6 address.<BR/>Must be a valid IP address.</li></ul> |
| __value__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The string representation of the indicator. |
| __device_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Specify a Host AID to return only processes from that host. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of results to return. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting offset to begin returning results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.processes_ran_on(type="string",
                                   value="string",
                                   device_id="string",
                                   limit="string",
                                   offset="string"
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

response = falcon.ProcessesRanOn(type="string",
                                 value="string",
                                 device_id="string",
                                 limit="string",
                                 offset="string"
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

response = falcon.command("ProcessesRanOn",
                          type="string",
                          value="string",
                          device_id="string",
                          limit="string",
                          offset="string"
                          )
print(response)

```

### entities_processes
For the provided ProcessID retrieve the process details

#### PEP8 method name
*entities_processes*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/processes/entities/processes/v1` |

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ProcessID for the running process you want to lookup. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_processes(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Iocs

# Do not hardcode API credentials!
falcon = Iocs(client_id=CLIENT_ID,
              client_secret=CLIENT_SECRET
              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_processes(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("entities_processes", ids=id_list)
print(response)

```

