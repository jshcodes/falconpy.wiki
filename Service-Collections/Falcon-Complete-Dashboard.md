![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Falcon Complete Dashboard service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [aggregate_allow_list](#aggregateallowlist) | [AggregateAllowList](#aggregateallowlist) | Retrieve aggregate allowlist ticket values based on the matched filter |
| [aggregate_block_list](#aggregateblocklist) | [AggregateBlockList](#aggregateblocklist) | Retrieve aggregate blocklist ticket values based on the matched filter |
| [aggregate_detections](#aggregatedetections) | [AggregateDetections](#aggregatedetections) | Retrieve aggregate detection values based on the matched filter |
| [aggregate_device_count_collection](#aggregatedevicecountcollection) | [AggregateDeviceCountCollection](#aggregatedevicecountcollection) | Retrieve aggregate host/devices count based on the matched filter |
| [aggregate_escalations](#aggregateescalations) | [AggregateEscalations](#aggregateescalations) | Retrieve aggregate escalation ticket values based on the matched filter |
| [aggregate_fc_incidents](#aggregatefcincidents) | [AggregateFCIncidents](#aggregatefcincidents) | Retrieve aggregate incident values based on the matched filter |
| [aggregate_remediations](#aggregateremediations) | [AggregateRemediations](#aggregateremediations) | Retrieve aggregate remediation ticket values based on the matched filter |
| [query_allow_list_filter](#queryallowlistfilter) | [QueryAllowListFilter](#queryallowlistfilter) | Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled |
| [query_block_list_filter](#queryblocklistfilter) | [QueryBlockListFilter](#queryblocklistfilter) | Retrieve block listtickets that match the provided filter criteria with scrolling enabled |
| [query_detection_ids_by_filter](#querydetectionidsbyfilter) | [QueryDetectionIdsByFilter](#querydetectionidsbyfilter) | Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled |
| [get_device_count_collection_queries_by_filter](#getdevicecountcollectionqueriesbyfilter) | [GetDeviceCountCollectionQueriesByFilter](#getdevicecountcollectionqueriesbyfilter) | Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled |
| [query_escalations_filter](#queryescalationsfilter) | [QueryEscalationsFilter](#queryescalationsfilter) | Retrieve escalation tickets that match the provided filter criteria with scrolling enabled |
| [query_incident_ids_by_filter](#queryincidentidsbyfilter) | [QueryIncidentIdsByFilter](#queryincidentidsbyfilter) | Retrieve incidents that match the provided filter criteria with scrolling enabled |
| [query_remediations_filter](#queryremediationsfilter) | [QueryRemediationsFilter](#queryremediationsfilter) | Retrieve remediation tickets that match the provided filter criteria with scrolling enabled |


### AggregateAllowList
Retrieve aggregate allowlist ticket values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_allow_list(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateAllowList(body=BODY)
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

response = falcon.command("AggregateAllowList", body=BODY)
print(response)
```

### AggregateBlockList
Retrieve aggregate blocklist ticket values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_block_list(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateBlockList(body=BODY)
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

response = falcon.command("AggregateBlockList", body=BODY)
print(response)
```

### AggregateDetections
Retrieve aggregate detection values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_detections(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateDetections(body=BODY)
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

response = falcon.command("AggregateDetections", body=BODY)
print(response)
```

### AggregateDeviceCountCollection
Retrieve aggregate host/devices count based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_device_count_collection(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateDeviceCountCollection(body=BODY)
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

response = falcon.command("AggregateDeviceCountCollection", body=BODY)
print(response)
```

### AggregateEscalations
Retrieve aggregate escalation ticket values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_escalations(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateEscalations(body=BODY)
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

response = falcon.command("AggregateEscalations", body=BODY)
print(response)
```

### AggregateFCIncidents
Retrieve aggregate incident values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_fc_incidents(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateFCIncidents(body=BODY)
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

response = falcon.command("AggregateFCIncidents", body=BODY)
print(response)
```

### AggregateRemediations
Retrieve aggregate remediation ticket values based on the matched filter

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_remediations(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateRemediations(body=BODY)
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

response = falcon.command("AggregateRemediations", body=BODY)
print(response)
```

### QueryAllowListFilter
Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_allow_list_filter(limit=integer,
                                          sort="string",
                                          filter="string",
                                          offset="string"
                                          )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryAllowListFilter(limit=integer,
                                       sort="string",
                                       filter="string",
                                       offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryAllowListFilter", parameters=PARAMS)
print(response)
```

### QueryBlockListFilter
Retrieve block listtickets that match the provided filter criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_block_list_filter(limit=integer,
                                          sort="string",
                                          filter="string",
                                          offset="string"
                                          )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryBlockListFilter(limit=integer,
                                       sort="string",
                                       filter="string",
                                       offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryBlockListFilter", parameters=PARAMS)
print(response)
```

### QueryDetectionIdsByFilter
Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_detection_ids_by_filter(limit=integer,
                                                sort="string",
                                                filter="string",
                                                offset="string"
                                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryDetectionIdsByFilter(limit=integer,
                                            sort="string",
                                            filter="string",
                                            offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryDetectionIdsByFilter", parameters=PARAMS)
print(response)
```

### GetDeviceCountCollectionQueriesByFilter
Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.get_device_count_collection_queries_by_filter(limit=integer,
                                                                sort="string",
                                                                filter="string",
                                                                offset="string"
                                                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.GetDeviceCountCollectionQueriesByFilter(limit=integer,
                                                          sort="string",
                                                          filter="string",
                                                          offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("GetDeviceCountCollectionQueriesByFilter", parameters=PARAMS)
print(response)
```

### QueryEscalationsFilter
Retrieve escalation tickets that match the provided filter criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_escalations_filter(limit=integer,
                                           sort="string",
                                           filter="string",
                                           offset="string"
                                           )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryEscalationsFilter(limit=integer,
                                         sort="string",
                                         filter="string",
                                         offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryEscalationsFilter", parameters=PARAMS)
print(response)
```

### QueryIncidentIdsByFilter
Retrieve incidents that match the provided filter criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_incident_ids_by_filter(limit=integer,
                                               sort="string",
                                               filter="string",
                                               offset="string"
                                               )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryIncidentIdsByFilter(limit=integer,
                                           sort="string",
                                           filter="string",
                                           offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryIncidentIdsByFilter", parameters=PARAMS)
print(response)
```

### QueryRemediationsFilter
Retrieve remediation tickets that match the provided filter criteria with scrolling enabled

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |
| | __sort__ | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either "asc" or "desc". |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.query_remediations_filter(limit=integer,
                                            sort="string",
                                            filter="string",
                                            offset="string"
                                            )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falcon_complete_dashboard import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

response = falcon.QueryRemediationsFilter(limit=integer,
                                          sort="string",
                                          filter="string",
                                          offset="string"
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
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "offset": "string"
}

response = falcon.command("QueryRemediationsFilter", parameters=PARAMS)
print(response)
```

