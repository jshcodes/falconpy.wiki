![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Firewall Management service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[aggregate_events](#aggregate_events)__</td></tr><tr><td>PEP 8</td><td>[aggregate_events](#aggregate_events)</td></tr></table> | Aggregate events for customer |
| <table><tr><td colspan='2'>__[aggregate_policy_rules](#aggregate_policy_rules)__</td></tr><tr><td>PEP 8</td><td>[aggregate_policy_rules](#aggregate_policy_rules)</td></tr></table> | Aggregate rules within a policy for customer |
| <table><tr><td colspan='2'>__[aggregate_rule_groups](#aggregate_rule_groups)__</td></tr><tr><td>PEP 8</td><td>[aggregate_rule_groups](#aggregate_rule_groups)</td></tr></table> | Aggregate rule groups for customer |
| <table><tr><td colspan='2'>__[aggregate_rules](#aggregate_rules)__</td></tr><tr><td>PEP 8</td><td>[aggregate_rules](#aggregate_rules)</td></tr></table> | Aggregate rules for customer |
| <table><tr><td colspan='2'>__[get_events](#get_events)__</td></tr><tr><td>PEP 8</td><td>[get_events](#get_events)</td></tr></table> | Get events entities by ID and optionally version |
| <table><tr><td colspan='2'>__[get_firewall_fields](#get_firewall_fields)__</td></tr><tr><td>PEP 8</td><td>[get_firewall_fields](#get_firewall_fields)</td></tr></table> | Get the firewall field specifications by ID |
| <table><tr><td colspan='2'>__[get_platforms](#get_platforms)__</td></tr><tr><td>PEP 8</td><td>[get_platforms](#get_platforms)</td></tr></table> | Get platforms by ID, e.g., windows or mac or droid |
| <table><tr><td colspan='2'>__[get_policy_containers](#get_policy_containers)__</td></tr><tr><td>PEP 8</td><td>[get_policy_containers](#get_policy_containers)</td></tr></table> | Get policy container entities by policy ID |
| <table><tr><td colspan='2'>__[update_policy_container](#update_policy_container)__</td></tr><tr><td>PEP 8</td><td>[update_policy_container](#update_policy_container)</td></tr></table> | Update an identified policy container |
| <table><tr><td colspan='2'>__[get_rule_groups](#get_rule_groups)__</td></tr><tr><td>PEP 8</td><td>[get_rule_groups](#get_rule_groups)</td></tr></table> | Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order. |
| <table><tr><td colspan='2'>__[create_rule_group](#create_rule_group)__</td></tr><tr><td>PEP 8</td><td>[create_rule_group](#create_rule_group)</td></tr></table> | Create new rule group on a platform for a customer with a name and description, and return the ID |
| <table><tr><td colspan='2'>__[delete_rule_groups](#delete_rule_groups)__</td></tr><tr><td>PEP 8</td><td>[delete_rule_groups](#delete_rule_groups)</td></tr></table> | Delete rule group entities by ID |
| <table><tr><td colspan='2'>__[update_rule_group](#update_rule_group)__</td></tr><tr><td>PEP 8</td><td>[update_rule_group](#update_rule_group)</td></tr></table> | Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| <table><tr><td colspan='2'>__[get_rules](#get_rules)__</td></tr><tr><td>PEP 8</td><td>[get_rules](#get_rules)</td></tr></table> | Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string) |
| <table><tr><td colspan='2'>__[query_events](#query_events)__</td></tr><tr><td>PEP 8</td><td>[query_events](#query_events)</td></tr></table> | Find all event IDs matching the query with filter |
| <table><tr><td colspan='2'>__[query_firewall_fields](#query_firewall_fields)__</td></tr><tr><td>PEP 8</td><td>[query_firewall_fields](#query_firewall_fields)</td></tr></table> | Get the firewall field specification IDs for the provided platform |
| <table><tr><td colspan='2'>__[query_platforms](#query_platforms)__</td></tr><tr><td>PEP 8</td><td>[query_platforms](#query_platforms)</td></tr></table> | Get the list of platform names |
| <table><tr><td colspan='2'>__[query_policy_rules](#query_policy_rules)__</td></tr><tr><td>PEP 8</td><td>[query_policy_rules](#query_policy_rules)</td></tr></table> | Find all firewall rule IDs matching the query with filter, and return them in precedence order |
| <table><tr><td colspan='2'>__[query_rule_groups](#query_rule_groups)__</td></tr><tr><td>PEP 8</td><td>[query_rule_groups](#query_rule_groups)</td></tr></table> | Find all rule group IDs matching the query with filter |
| <table><tr><td colspan='2'>__[query_rules](#query_rules)__</td></tr><tr><td>PEP 8</td><td>[query_rules](#query_rules)</td></tr></table> | Find all rule IDs matching the query with filter |


### aggregate_events
Aggregate events for customer

#### PEP8 method name
*aggregate_events*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_events(body=BODY)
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

response = falcon.command("aggregate_events", body=BODY)
print(response)

```

### aggregate_policy_rules
Aggregate rules within a policy for customer

#### PEP8 method name
*aggregate_policy_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_policy_rules(body=BODY)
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

response = falcon.command("aggregate_policy_rules", body=BODY)
print(response)

```

### aggregate_rule_groups
Aggregate rule groups for customer

#### PEP8 method name
*aggregate_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_rule_groups(body=BODY)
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

response = falcon.command("aggregate_rule_groups", body=BODY)
print(response)

```

### aggregate_rules
Aggregate rules for customer

#### PEP8 method name
*aggregate_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_rules(body=BODY)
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

response = falcon.command("aggregate_rules", body=BODY)
print(response)

```

### get_events
Get events entities by ID and optionally version

#### PEP8 method name
*get_events*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The events to retrieve, identified by ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_events(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_events", ids=id_list)
print(response)

```

### get_firewall_fields
Get the firewall field specifications by ID

#### PEP8 method name
*get_firewall_fields*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule types to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_firewall_fields(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_firewall_fields", ids=id_list)
print(response)

```

### get_platforms
Get platforms by ID, e.g., windows or mac or droid

#### PEP8 method name
*get_platforms*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the platforms to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_platforms(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_platforms", ids=id_list)
print(response)

```

### get_policy_containers
Get policy container entities by policy ID

#### PEP8 method name
*get_policy_containers*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The policy container(s) to retrieve, identified by policy ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policy_containers(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_policy_containers", ids=id_list)
print(response)

```

### update_policy_container
Update an identified policy container

#### PEP8 method name
*update_policy_container*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_policy_container(body=BODY)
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

response = falcon.command("update_policy_container", body=BODY)
print(response)

```

### get_rule_groups
Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order.

#### PEP8 method name
*get_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule groups to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_groups(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_rule_groups", ids=id_list)
print(response)

```

### create_rule_group
Create new rule group on a platform for a customer with a name and description, and return the ID

#### PEP8 method name
*create_rule_group*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __clone_id__ | query | _string_ | A rule group ID from which to copy rules. If this is provided then the 'rules' property of the body is ignored. |
| | __library__ | query | _string_ | If this flag is set to true then the rules will be cloned from the clone_id from the CrowdStrike Firewal Rule Groups Library. |
| | __comment__ | query | _string_ | Audit log comment for this action |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_rule_group(clone_id="string",
                                    library="string",
                                    comment="string"
                                    , body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "clone_id": "string",
    "library": "string",
    "comment": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("create_rule_group", parameters=PARAMS, body=BODY)
print(response)

```

### delete_rule_groups
Delete rule group entities by ID

#### PEP8 method name
*delete_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule groups to be deleted |
| | __comment__ | query | _string_ | Audit log comment for this action |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rule_groups(comment="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "comment": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("delete_rule_groups", parameters=PARAMS, ids=id_list)
print(response)

```

### update_rule_group
Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules

#### PEP8 method name
*update_rule_group*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __comment__ | query | _string_ | Audit log comment for this action |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_rule_group(comment="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "comment": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("update_rule_group", parameters=PARAMS, body=BODY)
print(response)

```

### get_rules
Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string)

#### PEP8 method name
*get_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The rules to retrieve, identified by ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rules(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_rules", ids=id_list)
print(response)

```

### query_events
Find all event IDs matching the query with filter

#### PEP8 method name
*query_events*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields:  |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: enabled, platform, name, description, etc TODO. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields, plus TODO |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_events(sort="string",
                               filter="string",
                               q="string",
                               offset="string",
                               after="string",
                               limit=integer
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "after": "string",
    "limit": integer
}

response = falcon.command("query_events", parameters=PARAMS)
print(response)

```

### query_firewall_fields
Get the firewall field specification IDs for the provided platform

#### PEP8 method name
*query_firewall_fields*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __platform_id__ | query | _string_ | Get fields configuration for this platform |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_firewall_fields(platform_id="string",
                                        offset="string",
                                        limit=integer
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
    "platform_id": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_firewall_fields", parameters=PARAMS)
print(response)

```

### query_platforms
Get the list of platform names

#### PEP8 method name
*query_platforms*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_platforms(offset="string", limit=integer)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_platforms", parameters=PARAMS)
print(response)

```

### query_policy_rules
Find all firewall rule IDs matching the query with filter, and return them in precedence order

#### PEP8 method name
*query_policy_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the policy container within which to query |
| | __sort__ | query | _string_ | Possible order by fields:  |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: enabled, platform, name, description, etc TODO. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields, plus TODO |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_policy_rules(id="string",
                                     sort="string",
                                     filter="string",
                                     q="string",
                                     offset="string",
                                     limit=integer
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
    "id": "string",
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_policy_rules", parameters=PARAMS)
print(response)

```

### query_rule_groups
Find all rule group IDs matching the query with filter

#### PEP8 method name
*query_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields:  |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: enabled, platform, name, description, etc TODO. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields, plus TODO |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_rule_groups(sort="string",
                                    filter="string",
                                    q="string",
                                    offset="string",
                                    after="string",
                                    limit=integer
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "after": "string",
    "limit": integer
}

response = falcon.command("query_rule_groups", parameters=PARAMS)
print(response)

```

### query_rules
Find all rule IDs matching the query with filter

#### PEP8 method name
*query_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields:  |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: enabled, platform, name, description, etc TODO. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields, plus TODO |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_rules(sort="string",
                              filter="string",
                              q="string",
                              offset="string",
                              after="string",
                              limit=integer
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "after": "string",
    "limit": integer
}

response = falcon.command("query_rules", parameters=PARAMS)
print(response)

```

