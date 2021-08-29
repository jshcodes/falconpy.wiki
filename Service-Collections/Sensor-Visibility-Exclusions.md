![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Sensor Visibility Exclusions service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_exclusions](#getsensorvisibilityexclusionsv1) | [getSensorVisibilityExclusionsV1](#getsensorvisibilityexclusionsv1) | Get a set of Sensor Visibility Exclusions by specifying their IDs |
| [create_exclusions](#createsvexclusionsv1) | [createSVExclusionsV1](#createsvexclusionsv1) | Create the sensor visibility exclusions |
| [delete_exclusions](#deletesensorvisibilityexclusionsv1) | [deleteSensorVisibilityExclusionsV1](#deletesensorvisibilityexclusionsv1) | Delete the sensor visibility exclusions by id |
| [update_exclusions](#updatesensorvisibilityexclusionsv1) | [updateSensorVisibilityExclusionsV1](#updatesensorvisibilityexclusionsv1) | Update the sensor visibility exclusions |
| [query_exclusions](#querysensorvisibilityexclusionsv1) | [querySensorVisibilityExclusionsV1](#querysensorvisibilityexclusionsv1) | Search for sensor visibility exclusions. |


### getSensorVisibilityExclusionsV1
Get a set of Sensor Visibility Exclusions by specifying their IDs

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of the exclusions to retrieve |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_exclusions(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getSensorVisibilityExclusionsV1(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getSensorVisibilityExclusionsV1", ids=id_list)
print(response)
```

### createSVExclusionsV1
Create the sensor visibility exclusions

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_exclusions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createSVExclusionsV1(body=BODY)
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

response = falcon.command("createSVExclusionsV1", body=BODY)
print(response)
```

### deleteSensorVisibilityExclusionsV1
Delete the sensor visibility exclusions by id

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of the exclusions to delete |
| | __comment__ | query | _string_ | Explains why this exclusions was deleted |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_exclusions(comment="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteSensorVisibilityExclusionsV1(comment="string", ids=id_list)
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

response = falcon.command("deleteSensorVisibilityExclusionsV1", parameters=PARAMS, ids=id_list)
print(response)
```

### updateSensorVisibilityExclusionsV1
Update the sensor visibility exclusions

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_exclusions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateSensorVisibilityExclusionsV1(body=BODY)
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

response = falcon.command("updateSensorVisibilityExclusionsV1", body=BODY)
print(response)
```

### querySensorVisibilityExclusionsV1
Search for sensor visibility exclusions.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The sort expression that should be used to sort the results. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

response = falcon.query_exclusions(filter="string",
                                   offset=integer,
                                   limit=integer,
                                   sort="string"
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

response = falcon.querySensorVisibilityExclusionsV1(filter="string",
                                                    offset=integer,
                                                    limit=integer,
                                                    sort="string"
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
    "filter": "string",
    "offset": integer,
    "limit": integer,
    "sort": "string"
}

response = falcon.command("querySensorVisibilityExclusionsV1", parameters=PARAMS)
print(response)
```

