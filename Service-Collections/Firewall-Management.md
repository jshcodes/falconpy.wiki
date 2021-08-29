![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Firewall Management service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [aggregate_events](#aggregate_events) | [aggregate_events](#aggregate_events) | Aggregate events for customer |
| [aggregate_policy_rules](#aggregate_policy_rules) | [aggregate_policy_rules](#aggregate_policy_rules) | Aggregate rules within a policy for customer |
| [aggregate_rule_groups](#aggregate_rule_groups) | [aggregate_rule_groups](#aggregate_rule_groups) | Aggregate rule groups for customer |
| [aggregate_rules](#aggregate_rules) | [aggregate_rules](#aggregate_rules) | Aggregate rules for customer |
| [get_events](#get_events) | [get_events](#get_events) | Get events entities by ID and optionally version |
| [get_firewall_fields](#get_firewall_fields) | [get_firewall_fields](#get_firewall_fields) | Get the firewall field specifications by ID |
| [get_platforms](#get_platforms) | [get_platforms](#get_platforms) | Get platforms by ID, e.g., windows or mac or droid |
| [get_policy_containers](#get_policy_containers) | [get_policy_containers](#get_policy_containers) | Get policy container entities by policy ID |
| [update_policy_container](#update_policy_container) | [update_policy_container](#update_policy_container) | Update an identified policy container |
| [get_rule_groups](#get_rule_groups) | [get_rule_groups](#get_rule_groups) | Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order. |
| [create_rule_group](#create_rule_group) | [create_rule_group](#create_rule_group) | Create new rule group on a platform for a customer with a name and description, and return the ID |
| [delete_rule_groups](#delete_rule_groups) | [delete_rule_groups](#delete_rule_groups) | Delete rule group entities by ID |
| [update_rule_group](#update_rule_group) | [update_rule_group](#update_rule_group) | Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| [get_rules](#get_rules) | [get_rules](#get_rules) | Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string) |
| [query_events](#query_events) | [query_events](#query_events) | Find all event IDs matching the query with filter |
| [query_firewall_fields](#query_firewall_fields) | [query_firewall_fields](#query_firewall_fields) | Get the firewall field specification IDs for the provided platform |
| [query_platforms](#query_platforms) | [query_platforms](#query_platforms) | Get the list of platform names |
| [query_policy_rules](#query_policy_rules) | [query_policy_rules](#query_policy_rules) | Find all firewall rule IDs matching the query with filter, and return them in precedence order |
| [query_rule_groups](#query_rule_groups) | [query_rule_groups](#query_rule_groups) | Find all rule group IDs matching the query with filter |
| [query_rules](#query_rules) | [query_rules](#query_rules) | Find all rule IDs matching the query with filter |


### aggregate_events
Aggregate events for customer

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("aggregate-events", body=BODY)
print(response)
```

### aggregate_policy_rules
Aggregate rules within a policy for customer

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("aggregate-policy-rules", body=BODY)
print(response)
```

### aggregate_rule_groups
Aggregate rule groups for customer

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("aggregate-rule-groups", body=BODY)
print(response)
```

### aggregate_rules
Aggregate rules for customer

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Query criteria and settings |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("aggregate-rules", body=BODY)
print(response)
```

### get_events
Get events entities by ID and optionally version

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The events to retrieve, identified by ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_events(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-events", ids=id_list)
print(response)
```

### get_firewall_fields
Get the firewall field specifications by ID

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule types to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_firewall_fields(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-firewall-fields", ids=id_list)
print(response)
```

### get_platforms
Get platforms by ID, e.g., windows or mac or droid

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the platforms to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_platforms(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-platforms", ids=id_list)
print(response)
```

### get_policy_containers
Get policy container entities by policy ID

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The policy container(s) to retrieve, identified by policy ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policy_containers(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-policy-containers", ids=id_list)
print(response)
```

### update_policy_container
Update an identified policy container

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("update-policy-container", body=BODY)
print(response)
```

### get_rule_groups
Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule groups to retrieve |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_groups(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-rule-groups", ids=id_list)
print(response)
```

### create_rule_group
Create new rule group on a platform for a customer with a name and description, and return the ID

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

```python3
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

```python3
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

response = falcon.command("create-rule-group", parameters=PARAMS, body=BODY)
print(response)
```

### delete_rule_groups
Delete rule group entities by ID

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the rule groups to be deleted |
| | __comment__ | query | _string_ | Audit log comment for this action |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rule_groups(comment="string", ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "comment": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("delete-rule-groups", parameters=PARAMS, ids=id_list)
print(response)
```

### update_rule_group
Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules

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

```python3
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

```python3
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

response = falcon.command("update-rule-group", parameters=PARAMS, body=BODY)
print(response)
```

### get_rules
Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string)

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The rules to retrieve, identified by ID |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rules(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get-rules", ids=id_list)
print(response)
```

### query_events
Find all event IDs matching the query with filter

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

```python3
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

```python3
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

response = falcon.command("query-events", parameters=PARAMS)
print(response)
```

### query_firewall_fields
Get the firewall field specification IDs for the provided platform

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

```python3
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

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "platform_id": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query-firewall-fields", parameters=PARAMS)
print(response)
```

### query_platforms
Get the list of platform names

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python3
from falconpy.firewall_management import FirewallManagement

falcon = FirewallManagement(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_platforms(offset="string", limit=integer)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "offset": "string",
    "limit": integer
}

response = falcon.command("query-platforms", parameters=PARAMS)
print(response)
```

### query_policy_rules
Find all firewall rule IDs matching the query with filter, and return them in precedence order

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

```python3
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

```python3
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

response = falcon.command("query-policy-rules", parameters=PARAMS)
print(response)
```

### query_rule_groups
Find all rule group IDs matching the query with filter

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

```python3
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

```python3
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

response = falcon.command("query-rule-groups", parameters=PARAMS)
print(response)
```

### query_rules
Find all rule IDs matching the query with filter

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

```python3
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

```python3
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

response = falcon.command("query-rules", parameters=PARAMS)
print(response)
```

