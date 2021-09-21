![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Response Policies service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[queryCombinedRTResponsePolicyMembers](#querycombinedrtresponsepolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policy_members](#querycombinedrtresponsepolicymembers)</td></tr></table> | Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <table><tr><td colspan='2'>__[queryCombinedRTResponsePolicies](#querycombinedrtresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policies](#querycombinedrtresponsepolicies)</td></tr></table> | Search for Response Policies in your environment by providing an FQL filter and paging details. Returns a set of Response Policies which match the filter criteria |
| <table><tr><td colspan='2'>__[performRTResponsePoliciesAction](#performrtresponsepoliciesaction)__</td></tr><tr><td>PEP 8</td><td>[perform_policies_action](#performrtresponsepoliciesaction)</td></tr></table> | Perform the specified action on the Response Policies specified in the request |
| <table><tr><td colspan='2'>__[setRTResponsePoliciesPrecedence](#setrtresponsepoliciesprecedence)__</td></tr><tr><td>PEP 8</td><td>[set_policies_precedence](#setrtresponsepoliciesprecedence)</td></tr></table> | Sets the precedence of Response Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <table><tr><td colspan='2'>__[getRTResponsePolicies](#getrtresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[get_policies](#getrtresponsepolicies)</td></tr></table> | Retrieve a set of Response Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[createRTResponsePolicies](#creatertresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[create_policies](#creatertresponsepolicies)</td></tr></table> | Create Response Policies by specifying details about the policy to create |
| <table><tr><td colspan='2'>__[deleteRTResponsePolicies](#deletertresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[delete_policies](#deletertresponsepolicies)</td></tr></table> | Delete a set of Response Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[updateRTResponsePolicies](#updatertresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[update_policies](#updatertresponsepolicies)</td></tr></table> | Update Response Policies by specifying the ID of the policy and details to update |
| <table><tr><td colspan='2'>__[queryRTResponsePolicyMembers](#queryrtresponsepolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_policy_members](#queryrtresponsepolicymembers)</td></tr></table> | Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <table><tr><td colspan='2'>__[queryRTResponsePolicies](#queryrtresponsepolicies)__</td></tr><tr><td>PEP 8</td><td>[query_policies](#queryrtresponsepolicies)</td></tr></table> | Search for Response Policies in your environment by providing an FQL filter with sort and/or paging details. This returns a set of Response Policy IDs that match the given criteria. |


### queryCombinedRTResponsePolicyMembers
Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria

#### PEP8 method name
*query_combined_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Response policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryCombinedRTResponsePolicyMembers(id="string",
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

response = falcon.command("queryCombinedRTResponsePolicyMembers", parameters=PARAMS)
print(response)

```

### queryCombinedRTResponsePolicies
Search for Response Policies in your environment by providing an FQL filter and paging details. Returns a set of Response Policies which match the filter criteria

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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryCombinedRTResponsePolicies(filter="string",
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

response = falcon.command("queryCombinedRTResponsePolicies", parameters=PARAMS)
print(response)

```

### performRTResponsePoliciesAction
Perform the specified action on the Response Policies specified in the request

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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.performRTResponsePoliciesAction(action_name="string", body=BODY)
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

response = falcon.command("performRTResponsePoliciesAction", parameters=PARAMS, body=BODY)
print(response)

```

### setRTResponsePoliciesPrecedence
Sets the precedence of Response Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence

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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.setRTResponsePoliciesPrecedence(body=BODY)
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

response = falcon.command("setRTResponsePoliciesPrecedence", body=BODY)
print(response)

```

### getRTResponsePolicies
Retrieve a set of Response Policies by specifying their IDs

#### PEP8 method name
*get_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the RTR Policies to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getRTResponsePolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getRTResponsePolicies", ids=id_list)
print(response)

```

### createRTResponsePolicies
Create Response Policies by specifying details about the policy to create

#### PEP8 method name
*create_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_policies(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createRTResponsePolicies(body=BODY)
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

response = falcon.command("createRTResponsePolicies", body=BODY)
print(response)

```

### deleteRTResponsePolicies
Delete a set of Response Policies by specifying their IDs

#### PEP8 method name
*delete_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Response Policies to delete |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteRTResponsePolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("deleteRTResponsePolicies", ids=id_list)
print(response)

```

### updateRTResponsePolicies
Update Response Policies by specifying the ID of the policy and details to update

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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateRTResponsePolicies(body=BODY)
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

response = falcon.command("updateRTResponsePolicies", body=BODY)
print(response)

```

### queryRTResponsePolicyMembers
Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria

#### PEP8 method name
*query_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Response policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryRTResponsePolicyMembers(id="string",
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

response = falcon.command("queryRTResponsePolicyMembers", parameters=PARAMS)
print(response)

```

### queryRTResponsePolicies
Search for Response Policies in your environment by providing an FQL filter with sort and/or paging details. This returns a set of Response Policy IDs that match the given criteria.

#### PEP8 method name
*query_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to determine the results. |
| | __offset__ | query | _integer_ | The offset of the first record to retrieve from |
| | __limit__ | query | _integer_ | The maximum number of records to return [1-5000] |
| | __sort__ | query | _string_ | The property to sort results by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.response_policies import ResponsePolicies

falcon = ResponsePolicies(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.queryRTResponsePolicies(filter="string",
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

response = falcon.command("queryRTResponsePolicies", parameters=PARAMS)
print(response)

```

