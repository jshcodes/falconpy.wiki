![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the IOC service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[indicator_combined_v1](#indicator_combined_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_combined](#indicator_combined_v1)</td></tr></table> | Get Combined for Indicators. |
| <table><tr><td colspan='2'>__[indicator_get_v1](#indicator_get_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_get](#indicator_get_v1)</td></tr></table> | Get Indicators by ids. |
| <table><tr><td colspan='2'>__[indicator_create_v1](#indicator_create_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_create](#indicator_create_v1)</td></tr></table> | Create Indicators. |
| <table><tr><td colspan='2'>__[indicator_delete_v1](#indicator_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_delete](#indicator_delete_v1)</td></tr></table> | Delete Indicators by ids. |
| <table><tr><td colspan='2'>__[indicator_update_v1](#indicator_update_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_update](#indicator_update_v1)</td></tr></table> | Update Indicators. |
| <table><tr><td colspan='2'>__[indicator_search_v1](#indicator_search_v1)__</td></tr><tr><td>PEP 8</td><td>[indicator_search](#indicator_search_v1)</td></tr></table> | Search for Indicators. |
| <table><tr><td colspan='2'>__[DevicesCount](#devicescount)__</td></tr><tr><td>PEP 8</td><td>[devices_count](#devicescount)</td></tr></table> | Number of hosts in your customer account that have observed a given custom IOC |
| <table><tr><td colspan='2'>__[DevicesRanOn](#devicesranon)__</td></tr><tr><td>PEP 8</td><td>[devices_ran_on](#devicesranon)</td></tr></table> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <table><tr><td colspan='2'>__[ProcessesRanOn](#processesranon)__</td></tr><tr><td>PEP 8</td><td>[processes_ran_on](#processesranon)</td></tr></table> | Search for processes associated with a custom IOC |
| <table><tr><td colspan='2'>__[entities_processes](#entities_processes)__</td></tr><tr><td>PEP 8</td><td>[entities_processes](#entities_processes)</td></tr></table> | For the provided ProcessID retrieve the process details |


### indicator_combined_v1
Get Combined for Indicators.

#### PEP8 method name
*indicator_combined*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. Offset and After params are mutually exclusive. If none provided then scrolling will be used by default. To access more than 10k iocs, use the 'after' parameter instead of 'offset'. |
| | __limit__ | query | _integer_ | The maximum records to return. |
| | __sort__ | query | _string_ | The sort expression that should be used to sort the results. |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an 'after' token. On subsequent requests, provide the 'after' token from the previous response to continue from that place in the results. To access more than 10k indicators, use the 'after' parameter instead of 'offset'. |
| | __from_parent__ | query | _boolean_ | The filter for returning either only indicators for the request customer or its MSSP parents |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

response = falcon.indicator_combined(filter="string",
                                     offset=integer,
                                     limit=integer,
                                     sort="string",
                                     after="string",
                                     from_parent=boolean
                                     )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

response = falcon.indicator_combined_v1(filter="string",
                                        offset=integer,
                                        limit=integer,
                                        sort="string",
                                        after="string",
                                        from_parent=boolean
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
    "filter": "string",
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "after": "string",
    "from_parent": boolean
}

response = falcon.command("indicator_combined_v1", parameters=PARAMS)
print(response)

```

### indicator_get_v1
Get Indicators by ids.

#### PEP8 method name
*indicator_get*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of the Indicators to retrieve |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.indicator_get(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.indicator_get_v1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("indicator_get_v1", ids=id_list)
print(response)

```

### indicator_create_v1
Create Indicators.

#### PEP8 method name
*indicator_create*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __retrodetects__ | query | _bool_ | Whether to submit to retrodetects |
| | __ignore_warnings__ | query | _bool_ | Set to true to ignore warnings and add all IOCs |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.indicator_create(retrodetects="string", ignore_warnings="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.indicator_create_v1(retrodetects="string", ignore_warnings="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "retrodetects": ,
    "ignore_warnings": 
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("indicator_create_v1", parameters=PARAMS, body=BODY)
print(response)

```

### indicator_delete_v1
Delete Indicators by ids.

#### PEP8 method name
*indicator_delete*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The FQL expression to delete Indicators in bulk. If both 'filter' and 'ids' are provided, then filter takes precedence and ignores ids. |
| | __ids__ | query | array (_string_) | The ids of the Indicators to delete. If both 'filter' and 'ids' are provided, then filter takes precedence and ignores ids |
| | __comment__ | query | _string_ | The comment why these indicators were deleted |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.indicator_delete(filter="string", comment="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.indicator_delete_v1(filter="string", comment="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "filter": "string",
    "comment": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("indicator_delete_v1", parameters=PARAMS, ids=id_list)
print(response)

```

### indicator_update_v1
Update Indicators.

#### PEP8 method name
*indicator_update*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __retrodetects__ | query | _bool_ | Whether to submit to retrodetects |
| | __ignore_warnings__ | query | _bool_ | Set to true to ignore warnings and add all IOCs |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.indicator_update(retrodetects="string", ignore_warnings="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.indicator_update_v1(retrodetects="string", ignore_warnings="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "retrodetects": ,
    "ignore_warnings": 
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("indicator_update_v1", parameters=PARAMS, body=BODY)
print(response)

```

### indicator_search_v1
Search for Indicators.

#### PEP8 method name
*indicator_search*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. Offset and After params are mutually exclusive. If none provided then scrolling will be used by default. To access more than 10k iocs, use the 'after' parameter instead of 'offset'. |
| | __limit__ | query | _integer_ | The maximum records to return. |
| | __sort__ | query | _string_ | The sort expression that should be used to sort the results. |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an 'after' token. On subsequent requests, provide the 'after' token from the previous response to continue from that place in the results. To access more than 10k indicators, use the 'after' parameter instead of 'offset'. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

response = falcon.indicator_search(filter="string",
                                   offset=integer,
                                   limit=integer,
                                   sort="string",
                                   after="string"
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

response = falcon.indicator_search_v1(filter="string",
                                      offset=integer,
                                      limit=integer,
                                      sort="string",
                                      after="string"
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
    "filter": "string",
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "after": "string"
}

response = falcon.command("indicator_search_v1", parameters=PARAMS)
print(response)

```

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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

response = falcon.devices_count(type="string", value="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
             client_secret="API_CLIENT_SECRET_HERE"
             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_processes(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ioc import IOC

falcon = IOC(client_id="API_CLIENT_ID_HERE",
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
