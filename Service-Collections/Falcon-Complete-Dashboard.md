![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Falcon Complete Dashboard service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.8.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[AggregateAllowList](#aggregateallowlist)__</td></tr><tr><td>PEP 8</td><td>[aggregate_allow_list](#aggregateallowlist)</td></tr></table> | Retrieve aggregate allowlist ticket values based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateBlockList](#aggregateblocklist)__</td></tr><tr><td>PEP 8</td><td>[aggregate_block_list](#aggregateblocklist)</td></tr></table> | Retrieve aggregate blocklist ticket values based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateDetections](#aggregatedetections)__</td></tr><tr><td>PEP 8</td><td>[aggregate_detections](#aggregatedetections)</td></tr></table> | Retrieve aggregate detection values based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateDeviceCountCollection](#aggregatedevicecountcollection)__</td></tr><tr><td>PEP 8</td><td>[aggregate_device_count_collection](#aggregatedevicecountcollection)</td></tr></table> | Retrieve aggregate host/devices count based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateEscalations](#aggregateescalations)__</td></tr><tr><td>PEP 8</td><td>[aggregate_escalations](#aggregateescalations)</td></tr></table> | Retrieve aggregate escalation ticket values based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateFCIncidents](#aggregatefcincidents)__</td></tr><tr><td>PEP 8</td><td>[aggregate_fc_incidents](#aggregatefcincidents)</td></tr></table> | Retrieve aggregate incident values based on the matched filter |
| <table><tr><td colspan='2'>__[AggregateRemediations](#aggregateremediations)__</td></tr><tr><td>PEP 8</td><td>[aggregate_remediations](#aggregateremediations)</td></tr></table> | Retrieve aggregate remediation ticket values based on the matched filter |
| <table><tr><td colspan='2'>__[QueryAllowListFilter](#queryallowlistfilter)__</td></tr><tr><td>PEP 8</td><td>[query_allow_list_filter](#queryallowlistfilter)</td></tr></table> | Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[QueryBlockListFilter](#queryblocklistfilter)__</td></tr><tr><td>PEP 8</td><td>[query_block_list_filter](#queryblocklistfilter)</td></tr></table> | Retrieve block listtickets that match the provided filter criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[QueryDetectionIdsByFilter](#querydetectionidsbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_detection_ids_by_filter](#querydetectionidsbyfilter)</td></tr></table> | Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[GetDeviceCountCollectionQueriesByFilter](#getdevicecountcollectionqueriesbyfilter)__</td></tr><tr><td>PEP 8</td><td>[get_device_count_collection_queries_by_filter](#getdevicecountcollectionqueriesbyfilter)</td></tr></table> | Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[QueryEscalationsFilter](#queryescalationsfilter)__</td></tr><tr><td>PEP 8</td><td>[query_escalations_filter](#queryescalationsfilter)</td></tr></table> | Retrieve escalation tickets that match the provided filter criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[QueryIncidentIdsByFilter](#queryincidentidsbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_incident_ids_by_filter](#queryincidentidsbyfilter)</td></tr></table> | Retrieve incidents that match the provided filter criteria with scrolling enabled |
| <table><tr><td colspan='2'>__[QueryRemediationsFilter](#queryremediationsfilter)__</td></tr><tr><td>PEP 8</td><td>[query_remediations_filter](#queryremediationsfilter)</td></tr></table> | Retrieve remediation tickets that match the provided filter criteria with scrolling enabled |


### AggregateAllowList
Retrieve aggregate allowlist ticket values based on the matched filter

#### PEP8 method name
*aggregate_allow_list*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_allow_list(date_ranges=date_ranges,
                                       field="string",
                                       filter="string",
                                       interval="string",
                                       min_doc_count=integer,
                                       missing="string",
                                       name="string",
                                       q="string",
                                       ranges=ranges,
                                       size=integer,
                                       sort="string",
                                       time_zone="string",
                                       type="string"
                                       )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateAllowList(date_ranges=date_ranges,
                                     field="string",
                                     filter="string",
                                     interval="string",
                                     min_doc_count=integer,
                                     missing="string",
                                     name="string",
                                     q="string",
                                     ranges=ranges,
                                     size=integer,
                                     sort="string",
                                     time_zone="string",
                                     type="string"
                                     )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateAllowList", body=BODY)
print(response)

```

### AggregateBlockList
Retrieve aggregate blocklist ticket values based on the matched filter

#### PEP8 method name
*aggregate_block_list*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_block_list(date_ranges=date_ranges,
                                       field="string",
                                       filter="string",
                                       interval="string",
                                       min_doc_count=integer,
                                       missing="string",
                                       name="string",
                                       q="string",
                                       ranges=ranges,
                                       size=integer,
                                       sort="string",
                                       time_zone="string",
                                       type="string"
                                       )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateBlockList(date_ranges=date_ranges,
                                     field="string",
                                     filter="string",
                                     interval="string",
                                     min_doc_count=integer,
                                     missing="string",
                                     name="string",
                                     q="string",
                                     ranges=ranges,
                                     size=integer,
                                     sort="string",
                                     time_zone="string",
                                     type="string"
                                     )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateBlockList", body=BODY)
print(response)

```

### AggregateDetections
Retrieve aggregate detection values based on the matched filter

#### PEP8 method name
*aggregate_detections*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_detections(date_ranges=date_ranges,
                                       field="string",
                                       filter="string",
                                       interval="string",
                                       min_doc_count=integer,
                                       missing="string",
                                       name="string",
                                       q="string",
                                       ranges=ranges,
                                       size=integer,
                                       sort="string",
                                       time_zone="string",
                                       type="string"
                                       )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateDetections(date_ranges=date_ranges,
                                      field="string",
                                      filter="string",
                                      interval="string",
                                      min_doc_count=integer,
                                      missing="string",
                                      name="string",
                                      q="string",
                                      ranges=ranges,
                                      size=integer,
                                      sort="string",
                                      time_zone="string",
                                      type="string"
                                      )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateDetections", body=BODY)
print(response)

```

### AggregateDeviceCountCollection
Retrieve aggregate host/devices count based on the matched filter

#### PEP8 method name
*aggregate_device_count_collection*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_device_count_collection(date_ranges=date_ranges,
                                                    field="string",
                                                    filter="string",
                                                    interval="string",
                                                    min_doc_count=integer,
                                                    missing="string",
                                                    name="string",
                                                    q="string",
                                                    ranges=ranges,
                                                    size=integer,
                                                    sort="string",
                                                    time_zone="string",
                                                    type="string"
                                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateDeviceCountCollection(date_ranges=date_ranges,
                                                 field="string",
                                                 filter="string",
                                                 interval="string",
                                                 min_doc_count=integer,
                                                 missing="string",
                                                 name="string",
                                                 q="string",
                                                 ranges=ranges,
                                                 size=integer,
                                                 sort="string",
                                                 time_zone="string",
                                                 type="string"
                                                 )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateDeviceCountCollection", body=BODY)
print(response)

```

### AggregateEscalations
Retrieve aggregate escalation ticket values based on the matched filter

#### PEP8 method name
*aggregate_escalations*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_escalations(date_ranges=date_ranges,
                                        field="string",
                                        filter="string",
                                        interval="string",
                                        min_doc_count=integer,
                                        missing="string",
                                        name="string",
                                        q="string",
                                        ranges=ranges,
                                        size=integer,
                                        sort="string",
                                        time_zone="string",
                                        type="string"
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateEscalations(date_ranges=date_ranges,
                                       field="string",
                                       filter="string",
                                       interval="string",
                                       min_doc_count=integer,
                                       missing="string",
                                       name="string",
                                       q="string",
                                       ranges=ranges,
                                       size=integer,
                                       sort="string",
                                       time_zone="string",
                                       type="string"
                                       )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateEscalations", body=BODY)
print(response)

```

### AggregateFCIncidents
Retrieve aggregate incident values based on the matched filter

#### PEP8 method name
*aggregate_fc_incidents*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_fc_incidents(date_ranges=date_ranges,
                                         field="string",
                                         filter="string",
                                         interval="string",
                                         min_doc_count=integer,
                                         missing="string",
                                         name="string",
                                         q="string",
                                         ranges=ranges,
                                         size=integer,
                                         sort="string",
                                         time_zone="string",
                                         type="string"
                                         )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateFCIncidents(date_ranges=date_ranges,
                                       field="string",
                                       filter="string",
                                       interval="string",
                                       min_doc_count=integer,
                                       missing="string",
                                       name="string",
                                       q="string",
                                       ranges=ranges,
                                       size=integer,
                                       sort="string",
                                       time_zone="string",
                                       type="string"
                                       )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateFCIncidents", body=BODY)
print(response)

```

### AggregateRemediations
Retrieve aggregate remediation ticket values based on the matched filter

#### PEP8 method name
*aggregate_remediations*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _string_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Minimum number of documents required to match. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_remediations(date_ranges=date_ranges,
                                         field="string",
                                         filter="string",
                                         interval="string",
                                         min_doc_count=integer,
                                         missing="string",
                                         name="string",
                                         q="string",
                                         ranges=ranges,
                                         size=integer,
                                         sort="string",
                                         time_zone="string",
                                         type="string"
                                         )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import CompleteDashboard

falcon = CompleteDashboard(client_id="API_CLIENT_ID_HERE",
                           client_secret="API_CLIENT_SECRET_HERE"
                           )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateRemediations(date_ranges=date_ranges,
                                        field="string",
                                        filter="string",
                                        interval="string",
                                        min_doc_count=integer,
                                        missing="string",
                                        name="string",
                                        q="string",
                                        ranges=ranges,
                                        size=integer,
                                        sort="string",
                                        time_zone="string",
                                        type="string"
                                        )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateRemediations", body=BODY)
print(response)

```

### QueryAllowListFilter
Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled

#### PEP8 method name
*query_allow_list_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryAllowListFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### QueryBlockListFilter
Retrieve block listtickets that match the provided filter criteria with scrolling enabled

#### PEP8 method name
*query_block_list_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryBlockListFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### QueryDetectionIdsByFilter
Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled

#### PEP8 method name
*query_detection_ids_by_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryDetectionIdsByFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### GetDeviceCountCollectionQueriesByFilter
Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled

#### PEP8 method name
*get_device_count_collection_queries_by_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetDeviceCountCollectionQueriesByFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### QueryEscalationsFilter
Retrieve escalation tickets that match the provided filter criteria with scrolling enabled

#### PEP8 method name
*query_escalations_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryEscalationsFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### QueryIncidentIdsByFilter
Retrieve incidents that match the provided filter criteria with scrolling enabled

#### PEP8 method name
*query_incident_ids_by_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryIncidentIdsByFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

### QueryRemediationsFilter
Retrieve remediation tickets that match the provided filter criteria with scrolling enabled

#### PEP8 method name
*query_remediations_filter*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __500__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import CompleteDashboard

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

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("QueryRemediationsFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)

```

