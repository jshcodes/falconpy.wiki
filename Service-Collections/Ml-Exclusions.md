![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the ML Exclusions service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[getMLExclusionsV1](#getmlexclusionsv1)__</td></tr><tr><td>PEP 8</td><td>[get_exclusions](#getmlexclusionsv1)</td></tr></table> | Get a set of ML Exclusions by specifying their IDs |
| <table><tr><td colspan='2'>__[createMLExclusionsV1](#createmlexclusionsv1)__</td></tr><tr><td>PEP 8</td><td>[create_exclusions](#createmlexclusionsv1)</td></tr></table> | Create the ML exclusions |
| <table><tr><td colspan='2'>__[deleteMLExclusionsV1](#deletemlexclusionsv1)__</td></tr><tr><td>PEP 8</td><td>[delete_exclusions](#deletemlexclusionsv1)</td></tr></table> | Delete the ML exclusions by id |
| <table><tr><td colspan='2'>__[updateMLExclusionsV1](#updatemlexclusionsv1)__</td></tr><tr><td>PEP 8</td><td>[update_exclusions](#updatemlexclusionsv1)</td></tr></table> | Update the ML exclusions |
| <table><tr><td colspan='2'>__[queryMLExclusionsV1](#querymlexclusionsv1)__</td></tr><tr><td>PEP 8</td><td>[query_exclusions](#querymlexclusionsv1)</td></tr></table> | Search for ML exclusions. |


### getMLExclusionsV1
Get a set of ML Exclusions by specifying their IDs

#### PEP8 method name
*get_exclusions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of the exclusions to retrieve |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_exclusions(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getMLExclusionsV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getMLExclusionsV1", ids=id_list)
print(response)

```

### createMLExclusionsV1
Create the ML exclusions

#### PEP8 method name
*create_exclusions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_exclusions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createMLExclusionsV1(body=BODY)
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

response = falcon.command("createMLExclusionsV1", body=BODY)
print(response)

```

### deleteMLExclusionsV1
Delete the ML exclusions by id

#### PEP8 method name
*delete_exclusions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of the exclusions to delete |
| | __comment__ | query | _string_ | Explains why this exclusions was deleted |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_exclusions(comment="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.deleteMLExclusionsV1(comment="string", ids=id_list)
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

response = falcon.command("deleteMLExclusionsV1", parameters=PARAMS, ids=id_list)
print(response)

```

### updateMLExclusionsV1
Update the ML exclusions

#### PEP8 method name
*update_exclusions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_exclusions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateMLExclusionsV1(body=BODY)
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

response = falcon.command("updateMLExclusionsV1", body=BODY)
print(response)

```

### queryMLExclusionsV1
Search for ML exclusions.

#### PEP8 method name
*query_exclusions*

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

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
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

```python
from falconpy.ml_exclusions import MLExclusions

falcon = MLExclusions(client_id="API_CLIENT_ID_HERE",
                      client_secret="API_CLIENT_SECRET_HERE"
                      )

response = falcon.queryMLExclusionsV1(filter="string",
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

response = falcon.command("queryMLExclusionsV1", parameters=PARAMS)
print(response)

```

