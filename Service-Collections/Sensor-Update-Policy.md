![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Sensor Update Policy service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[revealUninstallToken](#revealuninstalltoken)__</td></tr><tr><td>PEP 8</td><td>[reveal_uninstall_token](#revealuninstalltoken)</td></tr></table> | Reveals an uninstall token for a specific device. To retrieve the bulk maintenance token pass the value 'MAINTENANCE' as the value for 'device_id' |
| <table><tr><td colspan='2'>__[queryCombinedSensorUpdateBuilds](#querycombinedsensorupdatebuilds)__</td></tr><tr><td>PEP 8</td><td>[query_combined_builds](#querycombinedsensorupdatebuilds)</td></tr></table> | Retrieve available builds for use with Sensor Update Policies |
| <table><tr><td colspan='2'>__[queryCombinedSensorUpdatePolicyMembers](#querycombinedsensorupdatepolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policy_members](#querycombinedsensorupdatepolicymembers)</td></tr></table> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <table><tr><td colspan='2'>__[queryCombinedSensorUpdatePolicies](#querycombinedsensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policies](#querycombinedsensorupdatepolicies)</td></tr></table> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <table><tr><td colspan='2'>__[queryCombinedSensorUpdatePoliciesV2](#querycombinedsensorupdatepoliciesv2)__</td></tr><tr><td>PEP 8</td><td>[query_combined_policies_v2](#querycombinedsensorupdatepoliciesv2)</td></tr></table> | Search for Sensor Update Policies with additional support for uninstall protection in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <table><tr><td colspan='2'>__[performSensorUpdatePoliciesAction](#performsensorupdatepoliciesaction)__</td></tr><tr><td>PEP 8</td><td>[perform_policies_action](#performsensorupdatepoliciesaction)</td></tr></table> | Perform the specified action on the Sensor Update Policies specified in the request |
| <table><tr><td colspan='2'>__[setSensorUpdatePoliciesPrecedence](#setsensorupdatepoliciesprecedence)__</td></tr><tr><td>PEP 8</td><td>[set_policies_precedence](#setsensorupdatepoliciesprecedence)</td></tr></table> | Sets the precedence of Sensor Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <table><tr><td colspan='2'>__[getSensorUpdatePolicies](#getsensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[get_policies](#getsensorupdatepolicies)</td></tr></table> | Retrieve a set of Sensor Update Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[createSensorUpdatePolicies](#createsensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[create_policies](#createsensorupdatepolicies)</td></tr></table> | Create Sensor Update Policies by specifying details about the policy to create |
| <table><tr><td colspan='2'>__[deleteSensorUpdatePolicies](#deletesensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[delete_policies](#deletesensorupdatepolicies)</td></tr></table> | Delete a set of Sensor Update Policies by specifying their IDs |
| <table><tr><td colspan='2'>__[updateSensorUpdatePolicies](#updatesensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[update_policies](#updatesensorupdatepolicies)</td></tr></table> | Update Sensor Update Policies by specifying the ID of the policy and details to update |
| <table><tr><td colspan='2'>__[getSensorUpdatePoliciesV2](#getsensorupdatepoliciesv2)__</td></tr><tr><td>PEP 8</td><td>[get_policies_v2](#getsensorupdatepoliciesv2)</td></tr></table> | Retrieve a set of Sensor Update Policies with additional support for uninstall protection by specifying their IDs |
| <table><tr><td colspan='2'>__[createSensorUpdatePoliciesV2](#createsensorupdatepoliciesv2)__</td></tr><tr><td>PEP 8</td><td>[create_policies_v2](#createsensorupdatepoliciesv2)</td></tr></table> | Create Sensor Update Policies by specifying details about the policy to create with additional support for uninstall protection |
| <table><tr><td colspan='2'>__[updateSensorUpdatePoliciesV2](#updatesensorupdatepoliciesv2)__</td></tr><tr><td>PEP 8</td><td>[update_policies_v2](#updatesensorupdatepoliciesv2)</td></tr></table> | Update Sensor Update Policies by specifying the ID of the policy and details to update with additional support for uninstall protection |
| <table><tr><td colspan='2'>__[querySensorUpdatePolicyMembers](#querysensorupdatepolicymembers)__</td></tr><tr><td>PEP 8</td><td>[query_policy_members](#querysensorupdatepolicymembers)</td></tr></table> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <table><tr><td colspan='2'>__[querySensorUpdatePolicies](#querysensorupdatepolicies)__</td></tr><tr><td>PEP 8</td><td>[query_policies](#querysensorupdatepolicies)</td></tr></table> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policy IDs which match the filter criteria |


### revealUninstallToken
Reveals an uninstall token for a specific device. To retrieve the bulk maintenance token pass the value 'MAINTENANCE' as the value for 'device_id'

#### PEP8 method name
*reveal_uninstall_token*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.reveal_uninstall_token(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.revealUninstallToken(body=BODY)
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

response = falcon.command("revealUninstallToken", body=BODY)
print(response)

```

### queryCombinedSensorUpdateBuilds
Retrieve available builds for use with Sensor Update Policies

#### PEP8 method name
*query_combined_builds*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __platform__ | query | _string_ | The platform to return builds for |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_combined_builds(platform="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.queryCombinedSensorUpdateBuilds(platform="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "platform": "string"
}

response = falcon.command("queryCombinedSensorUpdateBuilds", parameters=PARAMS)
print(response)

```

### queryCombinedSensorUpdatePolicyMembers
Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria

#### PEP8 method name
*query_combined_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Sensor Update Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.queryCombinedSensorUpdatePolicyMembers(id="string",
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

response = falcon.command("queryCombinedSensorUpdatePolicyMembers", parameters=PARAMS)
print(response)

```

### queryCombinedSensorUpdatePolicies
Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.queryCombinedSensorUpdatePolicies(filter="string",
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

response = falcon.command("queryCombinedSensorUpdatePolicies", parameters=PARAMS)
print(response)

```

### queryCombinedSensorUpdatePoliciesV2
Search for Sensor Update Policies with additional support for uninstall protection in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria

#### PEP8 method name
*query_combined_policies_v2*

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.query_combined_policies_v2(filter="string",
                                             offset=integer,
                                             limit=integer,
                                             sort="string"
                                             )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.queryCombinedSensorUpdatePoliciesV2(filter="string",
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

response = falcon.command("queryCombinedSensorUpdatePoliciesV2", parameters=PARAMS)
print(response)

```

### performSensorUpdatePoliciesAction
Perform the specified action on the Sensor Update Policies specified in the request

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.performSensorUpdatePoliciesAction(action_name="string", body=BODY)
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

response = falcon.command("performSensorUpdatePoliciesAction", parameters=PARAMS, body=BODY)
print(response)

```

### setSensorUpdatePoliciesPrecedence
Sets the precedence of Sensor Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.setSensorUpdatePoliciesPrecedence(body=BODY)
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

response = falcon.command("setSensorUpdatePoliciesPrecedence", body=BODY)
print(response)

```

### getSensorUpdatePolicies
Retrieve a set of Sensor Update Policies by specifying their IDs

#### PEP8 method name
*get_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Sensor Update Policies to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getSensorUpdatePolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getSensorUpdatePolicies", ids=id_list)
print(response)

```

### createSensorUpdatePolicies
Create Sensor Update Policies by specifying details about the policy to create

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createSensorUpdatePolicies(body=BODY)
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

response = falcon.command("createSensorUpdatePolicies", body=BODY)
print(response)

```

### deleteSensorUpdatePolicies
Delete a set of Sensor Update Policies by specifying their IDs

#### PEP8 method name
*delete_policies*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Sensor Update Policies to delete |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_policies(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteSensorUpdatePolicies(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("deleteSensorUpdatePolicies", ids=id_list)
print(response)

```

### updateSensorUpdatePolicies
Update Sensor Update Policies by specifying the ID of the policy and details to update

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateSensorUpdatePolicies(body=BODY)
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

response = falcon.command("updateSensorUpdatePolicies", body=BODY)
print(response)

```

### getSensorUpdatePoliciesV2
Retrieve a set of Sensor Update Policies with additional support for uninstall protection by specifying their IDs

#### PEP8 method name
*get_policies_v2*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the Sensor Update Policies to return |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policies_v2(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getSensorUpdatePoliciesV2(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getSensorUpdatePoliciesV2", ids=id_list)
print(response)

```

### createSensorUpdatePoliciesV2
Create Sensor Update Policies by specifying details about the policy to create with additional support for uninstall protection

#### PEP8 method name
*create_policies_v2*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_policies_v2(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createSensorUpdatePoliciesV2(body=BODY)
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

response = falcon.command("createSensorUpdatePoliciesV2", body=BODY)
print(response)

```

### updateSensorUpdatePoliciesV2
Update Sensor Update Policies by specifying the ID of the policy and details to update with additional support for uninstall protection

#### PEP8 method name
*update_policies_v2*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_policies_v2(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateSensorUpdatePoliciesV2(body=BODY)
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

response = falcon.command("updateSensorUpdatePoliciesV2", body=BODY)
print(response)

```

### querySensorUpdatePolicyMembers
Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria

#### PEP8 method name
*query_policy_members*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __id__ | query | _string_ | The ID of the Sensor Update Policy to search for members of |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-5000] |
| | __sort__ | query | _string_ | The property to sort by |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.querySensorUpdatePolicyMembers(id="string",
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

response = falcon.command("querySensorUpdatePolicyMembers", parameters=PARAMS)
print(response)

```

### querySensorUpdatePolicies
Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policy IDs which match the filter criteria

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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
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
from falconpy.sensor_update_policy import SensorUpdatePolicy

falcon = SensorUpdatePolicy(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.querySensorUpdatePolicies(filter="string",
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

response = falcon.command("querySensorUpdatePolicies", parameters=PARAMS)
print(response)

```

