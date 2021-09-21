![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Custom IOA service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[get_patterns](#get_patterns)__</td></tr><tr><td>PEP 8</td><td>[get_patterns](#get_patterns)</td></tr></table> | Get pattern severities by ID. |
| <table><tr><td colspan='2'>__[get_platformsMixin0](#get_platformsmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_platforms](#get_platformsmixin0)</td></tr></table> | Get platforms by ID. |
| <table><tr><td colspan='2'>__[get_rule_groupsMixin0](#get_rule_groupsmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_rule_groups](#get_rule_groupsmixin0)</td></tr></table> | Get rule groups by ID. |
| <table><tr><td colspan='2'>__[create_rule_groupMixin0](#create_rule_groupmixin0)__</td></tr><tr><td>PEP 8</td><td>[create_rule_group](#create_rule_groupmixin0)</td></tr></table> | Create a rule group for a platform with a name and an optional description. Returns the rule group. |
| <table><tr><td colspan='2'>__[delete_rule_groupsMixin0](#delete_rule_groupsmixin0)__</td></tr><tr><td>PEP 8</td><td>[delete_rule_groups](#delete_rule_groupsmixin0)</td></tr></table> | Delete rule groups by ID. |
| <table><tr><td colspan='2'>__[update_rule_groupMixin0](#update_rule_groupmixin0)__</td></tr><tr><td>PEP 8</td><td>[update_rule_group](#update_rule_groupmixin0)</td></tr></table> | Update a rule group. The following properties can be modified: name, description, enabled. |
| <table><tr><td colspan='2'>__[get_rule_types](#get_rule_types)__</td></tr><tr><td>PEP 8</td><td>[get_rule_types](#get_rule_types)</td></tr></table> | Get rule types by ID. |
| <table><tr><td colspan='2'>__[get_rules_get](#get_rules_get)__</td></tr><tr><td>PEP 8</td><td>[get_rules_get](#get_rules_get)</td></tr></table> | Get rules by ID and optionally version in the following format: `ID[:version]`. |
| <table><tr><td colspan='2'>__[get_rulesMixin0](#get_rulesmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_rules](#get_rulesmixin0)</td></tr></table> | Get rules by ID and optionally version in the following format: `ID[:version]`. The max number of IDs is constrained by URL size. |
| <table><tr><td colspan='2'>__[create_rule](#create_rule)__</td></tr><tr><td>PEP 8</td><td>[create_rule](#create_rule)</td></tr></table> | Create a rule within a rule group. Returns the rule. |
| <table><tr><td colspan='2'>__[delete_rules](#delete_rules)__</td></tr><tr><td>PEP 8</td><td>[delete_rules](#delete_rules)</td></tr></table> | Delete rules from a rule group by ID. |
| <table><tr><td colspan='2'>__[update_rules](#update_rules)__</td></tr><tr><td>PEP 8</td><td>[update_rules](#update_rules)</td></tr></table> | Update rules within a rule group. Return the updated rules. |
| <table><tr><td colspan='2'>__[validate](#validate)__</td></tr><tr><td>PEP 8</td><td>[validate](#validate)</td></tr></table> | Validates field values and checks for matches if a test string is provided. |
| <table><tr><td colspan='2'>__[query_patterns](#query_patterns)__</td></tr><tr><td>PEP 8</td><td>[query_patterns](#query_patterns)</td></tr></table> | Get all pattern severity IDs. |
| <table><tr><td colspan='2'>__[query_platformsMixin0](#query_platformsmixin0)__</td></tr><tr><td>PEP 8</td><td>[query_platforms](#query_platformsmixin0)</td></tr></table> | Get all platform IDs. |
| <table><tr><td colspan='2'>__[query_rule_groups_full](#query_rule_groups_full)__</td></tr><tr><td>PEP 8</td><td>[query_rule_groups_full](#query_rule_groups_full)</td></tr></table> | Find all rule groups matching the query with optional filter. |
| <table><tr><td colspan='2'>__[query_rule_groupsMixin0](#query_rule_groupsmixin0)__</td></tr><tr><td>PEP 8</td><td>[query_rule_groups](#query_rule_groupsmixin0)</td></tr></table> | Finds all rule group IDs matching the query with optional filter. |
| <table><tr><td colspan='2'>__[query_rule_types](#query_rule_types)__</td></tr><tr><td>PEP 8</td><td>[query_rule_types](#query_rule_types)</td></tr></table> | Get all rule type IDs. |
| <table><tr><td colspan='2'>__[query_rulesMixin0](#query_rulesmixin0)__</td></tr><tr><td>PEP 8</td><td>[query_rules](#query_rulesmixin0)</td></tr></table> | Finds all rule IDs matching the query with optional filter. |


### get_patterns
Get pattern severities by ID.

#### PEP8 method name
*get_patterns*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_patterns(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_patterns(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_patterns", ids=id_list)
print(response)

```

### get_platformsMixin0
Get platforms by ID.

#### PEP8 method name
*get_platforms*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_platforms(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_platformsMixin0(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_platformsMixin0", ids=id_list)
print(response)

```

### get_rule_groupsMixin0
Get rule groups by ID.

#### PEP8 method name
*get_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_groups(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_groupsMixin0(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_rule_groupsMixin0", ids=id_list)
print(response)

```

### create_rule_groupMixin0
Create a rule group for a platform with a name and an optional description. Returns the rule group.

#### PEP8 method name
*create_rule_group*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_rule_group(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_rule_groupMixin0(body=BODY)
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

response = falcon.command("create_rule_groupMixin0", body=BODY)
print(response)

```

### delete_rule_groupsMixin0
Delete rule groups by ID.

#### PEP8 method name
*delete_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __comment__ | query | _string_ | Explains why the entity is being deleted |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rule_groups(comment="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rule_groupsMixin0(comment="string", ids=id_list)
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

response = falcon.command("delete_rule_groupsMixin0", parameters=PARAMS, ids=id_list)
print(response)

```

### update_rule_groupMixin0
Update a rule group. The following properties can be modified: name, description, enabled.

#### PEP8 method name
*update_rule_group*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_rule_group(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_rule_groupMixin0(body=BODY)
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

response = falcon.command("update_rule_groupMixin0", body=BODY)
print(response)

```

### get_rule_types
Get rule types by ID.

#### PEP8 method name
*get_rule_types*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_types(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_types(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_rule_types", ids=id_list)
print(response)

```

### get_rules_get
Get rules by ID and optionally version in the following format: `ID[:version]`.

#### PEP8 method name
*get_rules_get*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | The "ids" field contains a list of the rules to retrieve. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.get_rules_get(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.get_rules_get(body=BODY)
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

response = falcon.command("get_rules_get", body=BODY)
print(response)

```

### get_rulesMixin0
Get rules by ID and optionally version in the following format: `ID[:version]`. The max number of IDs is constrained by URL size.

#### PEP8 method name
*get_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rules(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rulesMixin0(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("get_rulesMixin0", ids=id_list)
print(response)

```

### create_rule
Create a rule within a rule group. Returns the rule.

#### PEP8 method name
*create_rule*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_rule(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_rule(body=BODY)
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

response = falcon.command("create_rule", body=BODY)
print(response)

```

### delete_rules
Delete rules from a rule group by ID.

#### PEP8 method name
*delete_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __rule_group_id__ | query | _string_ | The parent rule group |
| | __comment__ | query | _string_ | Explains why the entity is being deleted |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the entities |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rules(rule_group_id="string", comment="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rules(rule_group_id="string", comment="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "rule_group_id": "string",
    "comment": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("delete_rules", parameters=PARAMS, ids=id_list)
print(response)

```

### update_rules
Update rules within a rule group. Return the updated rules.

#### PEP8 method name
*update_rules*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_rules(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_rules(body=BODY)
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

response = falcon.command("update_rules", body=BODY)
print(response)

```

### validate
Validates field values and checks for matches if a test string is provided.

#### PEP8 method name
*validate*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.validate(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.validate(body=BODY)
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

response = falcon.command("validate", body=BODY)
print(response)

```

### query_patterns
Get all pattern severity IDs.

#### PEP8 method name
*query_patterns*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_patterns(offset="string", limit=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_patterns(offset="string", limit=integer)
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

response = falcon.command("query_patterns", parameters=PARAMS)
print(response)

```

### query_platformsMixin0
Get all platform IDs.

#### PEP8 method name
*query_platforms*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_platforms(offset="string", limit=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_platformsMixin0(offset="string", limit=integer)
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

response = falcon.command("query_platformsMixin0", parameters=PARAMS)
print(response)

```

### query_rule_groups_full
Find all rule groups matching the query with optional filter.

#### PEP8 method name
*query_rule_groups_full*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields: {created_by, created_on, modified_by, modified_on, enabled, name, description} |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: [enabled platform name description rules.action_label rules.name rules.description rules.pattern_severity rules.ruletype_name rules.enabled]. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_groups_full(sort="string",
                                         filter="string",
                                         q="string",
                                         offset="string",
                                         limit=integer
                                         )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_groups_full(sort="string",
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_rule_groups_full", parameters=PARAMS)
print(response)

```

### query_rule_groupsMixin0
Finds all rule group IDs matching the query with optional filter.

#### PEP8 method name
*query_rule_groups*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields: {created_by, created_on, modified_by, modified_on, enabled, name, description} |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: [enabled platform name description rules.action_label rules.name rules.description rules.pattern_severity rules.ruletype_name rules.enabled]. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_groups(sort="string",
                                    filter="string",
                                    q="string",
                                    offset="string",
                                    limit=integer
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_groupsMixin0(sort="string",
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_rule_groupsMixin0", parameters=PARAMS)
print(response)

```

### query_rule_types
Get all rule type IDs.

#### PEP8 method name
*query_rule_types*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_types(offset="string", limit=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rule_types(offset="string", limit=integer)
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

response = falcon.command("query_rule_types", parameters=PARAMS)
print(response)

```

### query_rulesMixin0
Finds all rule IDs matching the query with optional filter.

#### PEP8 method name
*query_rules*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | Possible order by fields: {rules.ruletype_name, rules.enabled, rules.created_by, rules.current_version.name, rules.current_version.modified_by, rules.created_on, rules.current_version.description, rules.current_version.pattern_severity, rules.current_version.action_label, rules.current_version.modified_on} |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Filter term criteria: [enabled platform name description rules.action_label rules.name rules.description rules.pattern_severity rules.ruletype_name rules.enabled]. Filter range criteria: created_on, modified_on; use any common date format, such as '2010-05-15T14:55:21.892315096Z'. |
| | __q__ | query | _string_ | Match query criteria, which includes all the filter string fields |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs |
| | __limit__ | query | _integer_ | Number of IDs to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rules(sort="string",
                              filter="string",
                              q="string",
                              offset="string",
                              limit=integer
                              )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.custom_ioa import CustomIOA

falcon = CustomIOA(client_id="API_CLIENT_ID_HERE",
                   client_secret="API_CLIENT_SECRET_HERE"
                   )

response = falcon.query_rulesMixin0(sort="string",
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
    "sort": "string",
    "filter": "string",
    "q": "string",
    "offset": "string",
    "limit": integer
}

response = falcon.command("query_rulesMixin0", parameters=PARAMS)
print(response)

```

