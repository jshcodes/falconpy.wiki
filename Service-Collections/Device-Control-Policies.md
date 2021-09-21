![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Device Control Policies service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[queryCombinedDeviceControlPolicyMembers](#querycombineddevicecontrolpolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policy_members](#querycombineddevicecontrolpolicymembers)</td></tr></table> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <table><tr><td colspan='2'>__[queryCombinedDeviceControlPolicies](#querycombineddevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policies](#querycombineddevicecontrolpolicies)</td></tr></table> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policies which match the filter criteria |
| <table><tr><td colspan='2'>__[performDeviceControlPoliciesAction](#performdevicecontrolpoliciesaction)__</td></tr><tr><td>PEP 8</td><td>[perform_action](#performdevicecontrolpoliciesaction)</td></tr></table> | Perform the specified action on the Device Control Policies specified in the request |
| <table><tr><td colspan='2'>__[setDeviceControlPoliciesPrecedence](#setdevicecontrolpoliciesprecedence)__</td></tr><tr><td>PEP 8</td><td>[set_precedence](#setdevicecontrolpoliciesprecedence)</td></tr></table> | Sets the precedence of Device Control Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <table><tr><td colspan='2'>__[getDeviceControlPolicies](#getdevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[get_policies](#getdevicecontrolpolicies)</td></tr></table> | Retrieve a set of Device Control Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[createDeviceControlPolicies](#createdevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[create_policies](#createdevicecontrolpolicies)</td></tr></table> | Create Device Control Policies by specifying details about the policy to create |
| <table><tr><td colspan='2'>__[deleteDeviceControlPolicies](#deletedevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[delete_policies](#deletedevicecontrolpolicies)</td></tr></table> | Delete a set of Device Control Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[updateDeviceControlPolicies](#updatedevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[update_policies](#updatedevicecontrolpolicies)</td></tr></table> | Update Device Control Policies by specifying the ID of the policy and details to update |
| <table><tr><td colspan='2'>__[queryDeviceControlPolicyMembers](#querydevicecontrolpolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_policy_members](#querydevicecontrolpolicymembers)</td></tr></table> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <table><tr><td colspan='2'>__[queryDeviceControlPolicies](#querydevicecontrolpolicies)__</td></tr><tr><td>PEP 8</td><td>[query_policies](#querydevicecontrolpolicies)</td></tr></table> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policy IDs which match the filter criteria |


### queryCombinedDeviceControlPolicyMembers
Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria

#### PEP8 method name
*query_combined_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Device Control Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.queryCombinedDeviceControlPolicyMembers(id="string",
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

response = falcon.command("queryCombinedDeviceControlPolicyMembers", parameters=PARAMS)
print(response)

```

### queryCombinedDeviceControlPolicies
Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policies which match the filter criteria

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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.queryCombinedDeviceControlPolicies(filter="string",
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

response = falcon.command("queryCombinedDeviceControlPolicies", parameters=PARAMS)
print(response)

```

### performDeviceControlPoliciesAction
Perform the specified action on the Device Control Policies specified in the request

#### PEP8 method name
*perform_action*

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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.perform_action(action_name="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.performDeviceControlPoliciesAction(action_name="string", body=BODY)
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

response = falcon.command("performDeviceControlPoliciesAction", parameters=PARAMS, body=BODY)
print(response)

```

### setDeviceControlPoliciesPrecedence
Sets the precedence of Device Control Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence

#### PEP8 method name
*set_precedence*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.set_precedence(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.setDeviceControlPoliciesPrecedence(body=BODY)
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

response = falcon.command("setDeviceControlPoliciesPrecedence", body=BODY)
print(response)

```

### getDeviceControlPolicies
Retrieve a set of Device Control Policies by specifying their IDs

#### PEP8 method name
*get_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Device Control Policies to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getDeviceControlPolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getDeviceControlPolicies", ids=id_list)
print(response)

```

### createDeviceControlPolicies
Create Device Control Policies by specifying details about the policy to create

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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createDeviceControlPolicies(body=BODY)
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

response = falcon.command("createDeviceControlPolicies", body=BODY)
print(response)

```

### deleteDeviceControlPolicies
Delete a set of Device Control Policies by specifying their IDs

#### PEP8 method name
*delete_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Device Control Policies to delete |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteDeviceControlPolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("deleteDeviceControlPolicies", ids=id_list)
print(response)

```

### updateDeviceControlPolicies
Update Device Control Policies by specifying the ID of the policy and details to update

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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateDeviceControlPolicies(body=BODY)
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

response = falcon.command("updateDeviceControlPolicies", body=BODY)
print(response)

```

### queryDeviceControlPolicyMembers
Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria

#### PEP8 method name
*query_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Device Control Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.queryDeviceControlPolicyMembers(id="string",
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

response = falcon.command("queryDeviceControlPolicyMembers", parameters=PARAMS)
print(response)

```

### queryDeviceControlPolicies
Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policy IDs which match the filter criteria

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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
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
from falconpy.device_control_policies import DeviceControlPolicies

falcon = DeviceControlPolicies(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.queryDeviceControlPolicies(filter="string",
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

response = falcon.command("queryDeviceControlPolicies", parameters=PARAMS)
print(response)

```

