![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Discover service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.8.1-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[get_hosts](#get_hosts)__</td></tr><tr><td>PEP8</td><td>[get_hosts](#get_hosts)</td></tr></table> | Get details on assets by providing one or more IDs. |
| <table><tr><td colspan='2'>__[query_hosts](#query_hosts)__</td></tr><tr><td>PEP8</td><td>[query_hosts](#query_hosts)</td></tr></table> | Search for assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |


### get_hosts
Get details on assets by providing one or more IDs.

#### PEP8 method name
*get_hosts*

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more asset IDs. (Max: __100__)<BR/><BR/>Find asset IDs with [`query_hosts`](#query_hosts). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Discover

falcon = Discover(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_hosts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Discover

falcon = Discover(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_hosts(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_hosts", ids=id_list)
print(response)

```

### query_hosts
Search for assets in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*limit--ThenumberofassetIDstoreturninthisresponse.*

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter assets using a [FQL query](Falcon-Query-Language). <BR/><BR/><table><tr><td>agent_version</td><td>kernel_version</td></tr><tr><td>aid</td><td>last_discoverer_aid</td></tr><tr><td>bios_manufacturer</td><td>last_seen_timestamp</td></tr><tr><td>bios_version</td><td>local_ips_count</td></tr><tr><td>cid</td><td>machine_domain</td></tr><tr><td>city</td><td>network_interfaces</td></tr><tr><td>confidence</td><td>network_interfaces.interface_alias</td></tr><tr><td>country</td><td>network_interfaces.interface_description</td></tr><tr><td>current_local_ip</td><td>network_interfaces.local_ip</td></tr><tr><td>discoverer_aids</td><td>network_interfaces.mac_address</td></tr><tr><td>discoverer_count</td><td>network_interfaces.network_prefix</td></tr><tr><td>discoverer_platform_names</td><td>os_version</td></tr><tr><td>discoverer_product_type_descs</td><td>ou</td></tr><tr><td>discoverer_tags</td><td>platform_name</td></tr><tr><td>entity_type</td><td>product_type</td></tr><tr><td>external_ip</td><td>product_type_desc</td></tr><tr><td>first_discoverer_aid</td><td>site_name</td></tr><tr><td>first_discoverer_ip</td><td>system_manufacturer</td></tr><tr><td>first_seen_timestamp</td><td>system_product_name</td></tr><tr><td>groups</td><td>system_serial_number</td></tr><tr><td>hostname</td><td>tags</td></tr><tr><td>id</td><td>&nbsp;</td></tr></table> |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of asset IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort assets by their properties. A single sort field is allowed. Common sort options include:  <ul><li>hostname\|asc</li><li>product_type_desc\|desc</li></ul> |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Discover

falcon = Discover(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

response = falcon.limit__ThenumberofassetIDstoreturninthisresponse_(offset=integer,
                                                                    limit=integer,
                                                                    sort="string",
                                                                    filter="string"
                                                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Discover

falcon = Discover(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

response = falcon.query_hosts(offset=integer,
                              limit=integer,
                              sort="string",
                              filter="string"
                              )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("query_hosts",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)

```

