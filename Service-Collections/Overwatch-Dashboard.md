![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Overwatch Dashboard service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[AggregatesDetectionsGlobalCounts](#aggregatesdetectionsglobalcounts)__</td></tr><tr><td>PEP 8</td><td>[aggregates_detections_global_counts](#aggregatesdetectionsglobalcounts)</td></tr></table> | Get the total number of detections pushed across all customers |
| <table><tr><td colspan='2'>__[AggregatesEventsCollections](#aggregateseventscollections)__</td></tr><tr><td>PEP 8</td><td>[aggregates_events_collections](#aggregateseventscollections)</td></tr></table> | Get OverWatch detection event collection info by providing an aggregate query |
| <table><tr><td colspan='2'>__[AggregatesEvents](#aggregatesevents)__</td></tr><tr><td>PEP 8</td><td>[aggregates_events](#aggregatesevents)</td></tr></table> | Get aggregate OverWatch detection event info by providing an aggregate query |
| <table><tr><td colspan='2'>__[AggregatesIncidentsGlobalCounts](#aggregatesincidentsglobalcounts)__</td></tr><tr><td>PEP 8</td><td>[aggregates_incidents_global_counts](#aggregatesincidentsglobalcounts)</td></tr></table> | Get the total number of incidents pushed across all customers |
| <table><tr><td colspan='2'>__[AggregatesOWEventsGlobalCounts](#aggregatesoweventsglobalcounts)__</td></tr><tr><td>PEP 8</td><td>[aggregates_events_global_counts](#aggregatesoweventsglobalcounts)</td></tr></table> | Get the total number of OverWatch events across all customers |


### AggregatesDetectionsGlobalCounts
Get the total number of detections pushed across all customers

#### PEP8 method name
*aggregates_detections_global_counts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_detections_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesDetectionsGlobalCounts(filter="string")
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

response = falcon.command("AggregatesDetectionsGlobalCounts", parameters=PARAMS)
print(response)

```

### AggregatesEventsCollections
Get OverWatch detection event collection info by providing an aggregate query

#### PEP8 method name
*aggregates_events_collections*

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
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregates_events_collections(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregatesEventsCollections(body=BODY)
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

response = falcon.command("AggregatesEventsCollections", body=BODY)
print(response)

```

### AggregatesEvents
Get aggregate OverWatch detection event info by providing an aggregate query

#### PEP8 method name
*aggregates_events*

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
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregates_events(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregatesEvents(body=BODY)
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

response = falcon.command("AggregatesEvents", body=BODY)
print(response)

```

### AggregatesIncidentsGlobalCounts
Get the total number of incidents pushed across all customers

#### PEP8 method name
*aggregates_incidents_global_counts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_incidents_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesIncidentsGlobalCounts(filter="string")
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

response = falcon.command("AggregatesIncidentsGlobalCounts", parameters=PARAMS)
print(response)

```

### AggregatesOWEventsGlobalCounts
Get the total number of OverWatch events across all customers

#### PEP8 method name
*aggregates_events_global_counts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_events_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesOWEventsGlobalCounts(filter="string")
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

response = falcon.command("AggregatesOWEventsGlobalCounts", parameters=PARAMS)
print(response)

```

