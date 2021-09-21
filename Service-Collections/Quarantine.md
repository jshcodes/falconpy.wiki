![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Quarantine service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[ActionUpdateCount](#actionupdatecount)__</td></tr><tr><td>PEP 8</td><td>[action_update_count](#actionupdatecount)</td></tr></table> | Returns count of potentially affected quarantined files for each action. |
| <table><tr><td colspan='2'>__[GetAggregateFiles](#getaggregatefiles)__</td></tr><tr><td>PEP 8</td><td>[get_aggregate_files](#getaggregatefiles)</td></tr></table> | Get quarantine file aggregates as specified via json in request body. |
| <table><tr><td colspan='2'>__[GetQuarantineFiles](#getquarantinefiles)__</td></tr><tr><td>PEP 8</td><td>[get_quarantine_files](#getquarantinefiles)</td></tr></table> | Get quarantine file metadata for specified ids. |
| <table><tr><td colspan='2'>__[UpdateQuarantinedDetectsByIds](#updatequarantineddetectsbyids)__</td></tr><tr><td>PEP 8</td><td>[update_quarantined_detects_by_id](#updatequarantineddetectsbyids)</td></tr></table> | Apply action by quarantine file ids |
| <table><tr><td colspan='2'>__[QueryQuarantineFiles](#queryquarantinefiles)__</td></tr><tr><td>PEP 8</td><td>[query_quarantine_files](#queryquarantinefiles)</td></tr></table> | Get quarantine file ids that match the provided filter criteria. |
| <table><tr><td colspan='2'>__[UpdateQfByQuery](#updateqfbyquery)__</td></tr><tr><td>PEP 8</td><td>[update_quarantined_detects_by_query](#updateqfbyquery)</td></tr></table> | Apply quarantine file actions by query. |


### ActionUpdateCount
Returns count of potentially affected quarantined files for each action.

#### PEP8 method name
*action_update_count*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | FQL specifying filter parameters. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.action_update_count(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.ActionUpdateCount(filter="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "filter": "string"
}

response = falcon.command("ActionUpdateCount", parameters=PARAMS)
print(response)

```

### GetAggregateFiles
Get quarantine file aggregates as specified via json in request body.

#### PEP8 method name
*get_aggregate_files*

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
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.get_aggregate_files(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.GetAggregateFiles(body=BODY)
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

response = falcon.command("GetAggregateFiles", body=BODY)
print(response)

```

### GetQuarantineFiles
Get quarantine file metadata for specified ids.

#### PEP8 method name
*get_quarantine_files*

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
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.get_quarantine_files(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.GetQuarantineFiles(body=BODY)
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

response = falcon.command("GetQuarantineFiles", body=BODY)
print(response)

```

### UpdateQuarantinedDetectsByIds
Apply action by quarantine file ids

#### PEP8 method name
*update_quarantined_detects_by_id*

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
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_quarantined_detects_by_id(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateQuarantinedDetectsByIds(body=BODY)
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

response = falcon.command("UpdateQuarantinedDetectsByIds", body=BODY)
print(response)

```

### QueryQuarantineFiles
Get quarantine file ids that match the provided filter criteria.

#### PEP8 method name
*query_quarantine_files*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Possible order by fields: hostname, username, date_updated, date_created, paths.path, state, paths.state. Ex: 'date_created|asc'. |
| | __filter__ | query | _string_ | FQL query specifying the filter parameters. Special value '*' means to not filter on anything. Filter term criteria: status, adversary_id, device.device_id, device.country, device.hostname, behaviors.behavior_id, behaviors.ioc_type, behaviors.ioc_value, behaviors.username, behaviors.tree_root_hash. Filter range criteria:, max_severity, max_confidence, first_behavior, last_behavior. |
| | __q__ | query | _string_ | Match phrase_prefix query criteria; included fields: _all (all filter string fields), sha256, state, paths.path, paths.state, hostname, username, date_updated, date_created. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.query_quarantine_files(offset="string",
                                         limit=integer,
                                         sort="string",
                                         filter="string",
                                         q="string"
                                         )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.QueryQuarantineFiles(offset="string",
                                       limit=integer,
                                       sort="string",
                                       filter="string",
                                       q="string"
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
    "offset": "string",
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "q": "string"
}

response = falcon.command("QueryQuarantineFiles", parameters=PARAMS)
print(response)

```

### UpdateQfByQuery
Apply quarantine file actions by query.

#### PEP8 method name
*update_quarantined_detects_by_query*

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
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_quarantined_detects_by_query(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.quarantine import Quarantine

falcon = Quarantine(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateQfByQuery(body=BODY)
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

response = falcon.command("UpdateQfByQuery", body=BODY)
print(response)

```

