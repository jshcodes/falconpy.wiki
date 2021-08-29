![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Overwatch Dashboard service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [aggregates_detections_global_counts](#aggregatesdetectionsglobalcounts) | [AggregatesDetectionsGlobalCounts](#aggregatesdetectionsglobalcounts) | Get the total number of detections pushed across all customers |
| [aggregates_events_collections](#aggregateseventscollections) | [AggregatesEventsCollections](#aggregateseventscollections) | Get OverWatch detection event collection info by providing an aggregate query |
| [aggregates_events](#aggregatesevents) | [AggregatesEvents](#aggregatesevents) | Get aggregate OverWatch detection event info by providing an aggregate query |
| [aggregates_incidents_global_counts](#aggregatesincidentsglobalcounts) | [AggregatesIncidentsGlobalCounts](#aggregatesincidentsglobalcounts) | Get the total number of incidents pushed across all customers |
| [aggregates_events_global_counts](#aggregatesoweventsglobalcounts) | [AggregatesOWEventsGlobalCounts](#aggregatesoweventsglobalcounts) | Get the total number of OverWatch events across all customers |


### AggregatesDetectionsGlobalCounts
Get the total number of detections pushed across all customers

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_detections_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesDetectionsGlobalCounts(filter="string")
print(response)

```

##### Uber class example

```python3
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

```python3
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

```python3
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

```python3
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

```python3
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

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_incidents_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesIncidentsGlobalCounts(filter="string")
print(response)

```

##### Uber class example

```python3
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

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __filter__ | query | _string_ | An FQL filter string |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.aggregates_events_global_counts(filter="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.overwatch_dashboard import OverwatchDashboard

falcon = OverwatchDashboard(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.AggregatesOWEventsGlobalCounts(filter="string")
print(response)

```

##### Uber class example

```python3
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

