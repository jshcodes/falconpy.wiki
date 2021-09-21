![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Firewall Policies service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[queryCombinedFirewallPolicyMembers](#querycombinedfirewallpolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policy_members](#querycombinedfirewallpolicymembers)</td></tr></table> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <table><tr><td colspan='2'>__[queryCombinedFirewallPolicies](#querycombinedfirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policies](#querycombinedfirewallpolicies)</td></tr></table> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policies which match the filter criteria |
| <table><tr><td colspan='2'>__[performFirewallPoliciesAction](#performfirewallpoliciesaction)__</td></tr><tr><td>PEP 8</td><td>[perform_policies_action](#performfirewallpoliciesaction)</td></tr></table> | Perform the specified action on the Firewall Policies specified in the request |
| <table><tr><td colspan='2'>__[setFirewallPoliciesPrecedence](#setfirewallpoliciesprecedence)__</td></tr><tr><td>PEP 8</td><td>[set_policies_precedence](#setfirewallpoliciesprecedence)</td></tr></table> | Sets the precedence of Firewall Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <table><tr><td colspan='2'>__[getFirewallPolicies](#getfirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[get_policies](#getfirewallpolicies)</td></tr></table> | Retrieve a set of Firewall Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[createFirewallPolicies](#createfirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[create_policies](#createfirewallpolicies)</td></tr></table> | Create Firewall Policies by specifying details about the policy to create |
| <table><tr><td colspan='2'>__[deleteFirewallPolicies](#deletefirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[delete_policies](#deletefirewallpolicies)</td></tr></table> | Delete a set of Firewall Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[updateFirewallPolicies](#updatefirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[update_policies](#updatefirewallpolicies)</td></tr></table> | Update Firewall Policies by specifying the ID of the policy and details to update |
| <table><tr><td colspan='2'>__[queryFirewallPolicyMembers](#queryfirewallpolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_policy_members](#queryfirewallpolicymembers)</td></tr></table> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <table><tr><td colspan='2'>__[queryFirewallPolicies](#queryfirewallpolicies)__</td></tr><tr><td>PEP 8</td><td>[query_policies](#queryfirewallpolicies)</td></tr></table> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policy IDs which match the filter criteria |


### queryCombinedFirewallPolicyMembers
Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria

#### PEP8 method name
*query_combined_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Firewall Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.query_combined_policy_members(id="string",
                                                filter="string",
                                                offset=integer,
                                                limit=integer,
                                                sort="string"
                                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryCombinedFirewallPolicyMembers(id="string",
                                                     filter="string",
                                                     offset=integer,
                                                     limit=integer,
                                                     sort="string"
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
    "filter": "string",
    "offset": integer,
    "limit": integer,
    "sort": "string"
}

response = falcon.command("queryCombinedFirewallPolicyMembers", parameters=PARAMS)
print(response)

```

### queryCombinedFirewallPolicies
Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policies which match the filter criteria

#### PEP8 method name
*query_combined_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.query_combined_policies(filter="string",
                                          offset=integer,
                                          limit=integer,
                                          sort="string"
                                          )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryCombinedFirewallPolicies(filter="string",
                                                offset=integer,
                                                limit=integer,
                                                sort="string"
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
    "sort": "string"
}

response = falcon.command("queryCombinedFirewallPolicies", parameters=PARAMS)
print(response)

```

### performFirewallPoliciesAction
Perform the specified action on the Firewall Policies specified in the request

#### PEP8 method name
*perform_policies_action*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __action_name__ | query | _string_ | The action to perform |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.perform_policies_action(action_name="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.performFirewallPoliciesAction(action_name="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "action_name": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("performFirewallPoliciesAction", parameters=PARAMS, body=BODY)
print(response)

```

### setFirewallPoliciesPrecedence
Sets the precedence of Firewall Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence

#### PEP8 method name
*set_policies_precedence*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.set_policies_precedence(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.setFirewallPoliciesPrecedence(body=BODY)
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

response = falcon.command("setFirewallPoliciesPrecedence", body=BODY)
print(response)

```

### getFirewallPolicies
Retrieve a set of Firewall Policies by specifying their IDs

#### PEP8 method name
*get_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Firewall Policies to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getFirewallPolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getFirewallPolicies", ids=id_list)
print(response)

```

### createFirewallPolicies
Create Firewall Policies by specifying details about the policy to create

#### PEP8 method name
*create_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
| | __clone_id__ | query | _string_ | The policy ID to be cloned from |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_policies(clone_id="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createFirewallPolicies(clone_id="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "clone_id": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("createFirewallPolicies", parameters=PARAMS, body=BODY)
print(response)

```

### deleteFirewallPolicies
Delete a set of Firewall Policies by specifying their IDs

#### PEP8 method name
*delete_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Firewall Policies to delete |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteFirewallPolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("deleteFirewallPolicies", ids=id_list)
print(response)

```

### updateFirewallPolicies
Update Firewall Policies by specifying the ID of the policy and details to update

#### PEP8 method name
*update_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_policies(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateFirewallPolicies(body=BODY)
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

response = falcon.command("updateFirewallPolicies", body=BODY)
print(response)

```

### queryFirewallPolicyMembers
Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria

#### PEP8 method name
*query_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Firewall Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.query_policy_members(id="string",
                                       filter="string",
                                       offset=integer,
                                       limit=integer,
                                       sort="string"
                                       )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryFirewallPolicyMembers(id="string",
                                             filter="string",
                                             offset=integer,
                                             limit=integer,
                                             sort="string"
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
    "filter": "string",
    "offset": integer,
    "limit": integer,
    "sort": "string"
}

response = falcon.command("queryFirewallPolicyMembers", parameters=PARAMS)
print(response)

```

### queryFirewallPolicies
Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policy IDs which match the filter criteria

#### PEP8 method name
*query_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.query_policies(filter="string",
                                 offset=integer,
                                 limit=integer,
                                 sort="string"
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.firewall_policies import FirewallPolicies

falcon = FirewallPolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryFirewallPolicies(filter="string",
                                        offset=integer,
                                        limit=integer,
                                        sort="string"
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
    "sort": "string"
}

response = falcon.command("queryFirewallPolicies", parameters=PARAMS)
print(response)

```

