![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the IOCs service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) [![Deprecated](https://img.shields.io/badge/-deprecated-red)](ioc)

> This class has been superseded by the new [IOC](IOC) service class.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[DevicesCount](#devicescount)__</td></tr><tr><td>PEP 8</td><td>[devices_count](#devicescount)</td></tr></table> | Number of hosts in your customer account that have observed a given custom IOC |
| <table><tr><td colspan='2'>__[GetIOC](#getioc--)__</td></tr><tr><td>PEP 8</td><td>[get_ioc](#getioc--)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[CreateIOC](#createioc--)__</td></tr><tr><td>PEP 8</td><td>[create_ioc](#createioc--)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[DeleteIOC](#deleteioc--)__</td></tr><tr><td>PEP 8</td><td>[delete_ioc](#deleteioc--)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[UpdateIOC](#updateioc--)__</td></tr><tr><td>PEP 8</td><td>[update_ioc](#updateioc--)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[DevicesRanOn](#devicesranon)__</td></tr><tr><td>PEP 8</td><td>[devices_ran_on](#devicesranon)</td></tr></table> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <table><tr><td colspan='2'>__[QueryIOCs](#queryiocs--)__</td></tr><tr><td>PEP 8</td><td>[query_iocs](#queryiocs--)</td></tr></table>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used. |
| <table><tr><td colspan='2'>__[ProcessesRanOn](#processesranon)__</td></tr><tr><td>PEP 8</td><td>[processes_ran_on](#processesranon)</td></tr></table> | Search for processes associated with a custom IOC |
| <table><tr><td colspan='2'>__[entities_processes](#entities_processes)__</td></tr><tr><td>PEP 8</td><td>[entities_processes](#entities_processes)</td></tr></table> | For the provided ProcessID retrieve the process details |


### DevicesCount
Number of hosts in your customer account that have observed a given custom IOC

#### PEP8 method name
*devices_count*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.devices_count(type="string", value="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.DevicesCount(type="string", value="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string"
}

response = falcon.command("DevicesCount", parameters=PARAMS)
print(response)

```

### GetIOC  ![Deprecated](https://img.shields.io/badge/-deprecated-red)
This method is deprecated.
This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used.

#### PEP8 method name
*get_ioc*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.get_ioc(type="string", value="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.GetIOC(type="string", value="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string"
}

response = falcon.command("GetIOC", parameters=PARAMS)
print(response)

```

### CreateIOC  ![Deprecated](https://img.shields.io/badge/-deprecated-red)
This method is deprecated.
This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used.

#### PEP8 method name
*create_ioc*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Create a new IOC by providing a JSON object that includes these key/value pairs:  **type** (required): The type of the indicator. Valid values:  - sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  - md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  - domain: A domain name. Length - min: 1, max: 200.  - ipv4: An IPv4 address. Must be a valid IP address.  - ipv6: An IPv6 address. Must be a valid IP address.  **value** (required): The string representation of the indicator.  **policy** (required): Action to take when a host observes the custom IOC. Values:  - detect: Enable detections for this custom IOC  - none: Disable detections for this custom IOC  **share_level** (optional): Visibility of this custom IOC. All custom IOCs are visible only within your customer account, so only one value is valid:  - red  **expiration_days** (optional): Number of days this custom IOC is active. Only applies for the types `domain`, `ipv4`, and `ipv6`.  **source** (optional): The source where this indicator originated. This can be used for tracking where this indicator was defined. Limit 200 characters.  **description** (optional): Descriptive label for this custom IOC |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_ioc(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateIOC(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("CreateIOC", body=BODY)
print(response)

```

### DeleteIOC  ![Deprecated](https://img.shields.io/badge/-deprecated-red)
This method is deprecated.
This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used.

#### PEP8 method name
*delete_ioc*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.delete_ioc(type="string", value="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.DeleteIOC(type="string", value="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string"
}

response = falcon.command("DeleteIOC", parameters=PARAMS)
print(response)

```

### UpdateIOC  ![Deprecated](https://img.shields.io/badge/-deprecated-red)
This method is deprecated.
This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used.

#### PEP8 method name
*update_ioc*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_ioc(type="string", value="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateIOC(type="string", value="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("UpdateIOC", parameters=PARAMS, body=BODY)
print(response)

```

### DevicesRanOn
Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1

#### PEP8 method name
*devices_ran_on*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |
| | __limit__ | query | _string_ | The first process to return, where 0 is the latest offset. Use with the offset parameter to manage pagination of results. |
| | __offset__ | query | _string_ | The first process to return, where 0 is the latest offset. Use with the limit parameter to manage pagination of results. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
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
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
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
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string",
    "limit": "string",
    "offset": "string"
}

response = falcon.command("DevicesRanOn", parameters=PARAMS)
print(response)

```

### QueryIOCs  ![Deprecated](https://img.shields.io/badge/-deprecated-red)
This method is deprecated.
This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used.

#### PEP8 method name
*query_iocs*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __types__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| | __values__ | query | _string_ | The string representation of the indicator |
| | __from_expiration_timestamp__ | query | _string_ | Find custom IOCs created after this time (RFC-3339 timestamp) |
| | __to_expiration_timestamp__ | query | _string_ | Find custom IOCs created before this time (RFC-3339 timestamp) |
| | __policies__ | query | _string_ | ndetect: Find custom IOCs that produce notificationsnnnone: Find custom IOCs the particular indicator has been detected on a host. This is equivalent to turning the indicator off.  |
| | __sources__ | query | _string_ | The source where this indicator originated. This can be used for tracking where this indicator was defined. Limit 200 characters. |
| | __share_levels__ | query | _string_ | The level at which the indicator will be shared. Currently only red share level (not shared) is supported, indicating that the IOC isn't shared with other FH customers. |
| | __created_by__ | query | _string_ | created_by |
| | __deleted_by__ | query | _string_ | The user or API client who deleted the custom IOC |
| | __include_deleted__ | query | _string_ |  true: Include deleted IOCs  false: Don't include deleted IOCs (default)  |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.query_iocs(types="string",
                             values="string",
                             from_expiration_timestamp="string",
                             to_expiration_timestamp="string",
                             policies="string",
                             sources="string",
                             share_levels="string",
                             created_by="string",
                             deleted_by="string",
                             include_deleted="string"
                             )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

response = falcon.QueryIOCs(types="string",
                            values="string",
                            from_expiration_timestamp="string",
                            to_expiration_timestamp="string",
                            policies="string",
                            sources="string",
                            share_levels="string",
                            created_by="string",
                            deleted_by="string",
                            include_deleted="string"
                            )
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "types": "string",
    "values": "string",
    "from.expiration_timestamp": "string",
    "to.expiration_timestamp": "string",
    "policies": "string",
    "sources": "string",
    "share_levels": "string",
    "created_by": "string",
    "deleted_by": "string",
    "include_deleted": "string"
}

response = falcon.command("QueryIOCs", parameters=PARAMS)
print(response)

```

### ProcessesRanOn
Search for processes associated with a custom IOC

#### PEP8 method name
*processes_ran_on*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ |  The type of the indicator. Valid types include:  sha256: A hex-encoded sha256 hash string. Length - min: 64, max: 64.  md5: A hex-encoded md5 hash string. Length - min 32, max: 32.  domain: A domain name. Length - min: 1, max: 200.  ipv4: An IPv4 address. Must be a valid IP address.  ipv6: An IPv6 address. Must be a valid IP address.  |
| :white_check_mark: | __value__ | query | _string_ | The string representation of the indicator |
| :white_check_mark: | __device_id__ | query | _string_ | Specify a host's ID to return only processes from that host. Get a host's ID from GET /devices/queries/devices/v1, the Falcon console, or the Streaming API. |
| | __limit__ | query | _string_ | The first process to return, where 0 is the latest offset. Use with the offset parameter to manage pagination of results. |
| | __offset__ | query | _string_ | The first process to return, where 0 is the latest offset. Use with the limit parameter to manage pagination of results. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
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
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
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
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "value": "string",
    "device_id": "string",
    "limit": "string",
    "offset": "string"
}

response = falcon.command("ProcessesRanOn", parameters=PARAMS)
print(response)

```

### entities_processes
For the provided ProcessID retrieve the process details

#### PEP8 method name
*entities_processes*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ProcessID for the running process you want to lookup |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_processes(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.iocs import Iocs

falcon = Iocs(client_id="API_CLIENT_ID_HERE",
              client_secret="API_CLIENT_SECRET_HERE"
              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_processes(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("entities_processes", ids=id_list)
print(response)

```

