![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Detects service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetAggregateDetects](#getaggregatedetects)__</td></tr><tr><td>PEP 8</td><td>[get_aggregate_detects](#getaggregatedetects)</td></tr></table> | Get detect aggregates as specified via json in request body. |
| <table><tr><td colspan='2'>__[UpdateDetectsByIdsV2](#updatedetectsbyidsv2)__</td></tr><tr><td>PEP 8</td><td>[update_detects_by_ids](#updatedetectsbyidsv2)</td></tr></table> | Modify the state, assignee, and visibility of detections |
| <table><tr><td colspan='2'>__[GetDetectSummaries](#getdetectsummaries)__</td></tr><tr><td>PEP 8</td><td>[get_detect_summaries](#getdetectsummaries)</td></tr></table> | View information about detections |
| <table><tr><td colspan='2'>__[QueryDetects](#querydetects)__</td></tr><tr><td>PEP 8</td><td>[query_detects](#querydetects)</td></tr></table> | Search for detection IDs that match a given query |


### GetAggregateDetects
Get detect aggregates as specified via json in request body.

#### PEP8 method name
*get_aggregate_detects*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Datatype | Description |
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
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

date_range = {
    "from": "string",
    "to": "string"
}
search_range = {
    "From": integer,
    "To": integer
}

response = falcon.get_aggregate_detects(date_ranges=[date_range],
                                        field="string",
                                        filter="string",
                                        interval="string",
                                        min_doc_count=integer,
                                        missing="string",
                                        name="string",
                                        q="string",
                                        ranges=[search_range],
                                        size=integer,
                                        sort="string",
                                        time_zone="string",
                                        type="string"
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

date_range = {
    "from": "string",
    "to": "string"
}
search_range = {
    "From": integer,
    "To": integer
}

response = falcon.GetAggregateDetects(date_ranges=[date_range],
                                        field="string",
                                        filter="string",
                                        interval="string",
                                        min_doc_count=integer,
                                        missing="string",
                                        name="string",
                                        q="string",
                                        ranges=[search_range],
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

BODY = [
    {
        "date_ranges": [
        {
            "from": "string",
            "to": "string"
        }
        ],
        "field": "string",
        "filter": "string",
        "interval": "string",
        "min_doc_count": integer,
        "missing": "string",
        "name": "string",
        "q": "string",
        "ranges": [
        {
            "From": integer,
            "To": integer
        }
        ],
        "size": integer,
        "sort": "string",
        "time_zone": "string",
        "type": "string"
    }
]

response = falcon.command("GetAggregateDetects", body=BODY)
print(response)

```

### UpdateDetectsByIdsV2
Modify the state, assignee, and visibility of detections

#### PEP8 method name
*update_detects_by_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Datatype | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __assigned_to_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | A user ID to assign the detection to. |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="260"> | body | _string_ | This endpoint modifies attributes (state and assignee) of detections. This endpoint accepts a query formatted as a JSON array of key-value pairs. You can update one or more attributes one or more detections with a single request.<BR><ul><li>**`assigned_to_uuid`**  A user ID, such as `1234567891234567891`</li><li>**`ids`**  One or more detection IDs, which you can find with the `query_detects` method, the Falcon console, or the Streaming API.</li><li>**`show_in_ui`**<ul><li>`true`: This detection is displayed in Falcon</li><li>`false`: This detection is not displayed in Falcon. Most commonly used together with the `status` key's `false_positive` value.</li></ul></li><li>**`status`**  <ul><li>`new`</li><li>`in_progress`</li><li>`true_positive`</li><li>`false_positive`</li><li>`ignored`</li></ul></li><li>**`comment`** Optional comment to add to the detection. Comments are displayed with the detection in Falcon and usually used to provide context or notes for other Falcon users. A detection can have multiple comments over time.</li></ul>__If you are using the other available keyword arguments, the `body` keyword is _NOT REQUIRED_ when using this operation.__ |
| __comment__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Optional comment to add to the detection. Comments are displayed with the detection in Falcon and are usually used to provide context or notes for other Falcon users. A detection can have multiple comments over time. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | ID(s) of the detection to update. String or list of strings. |
| __show_in_ui__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _boolean_ | Boolean determining if this detection is displayed in the Falcon console. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Current status of the detection. <BR/><BR/>Allowed values:<ul><li>ignored</li><li>new</li><li>in_progress</li><li>true_positive</li><li>false_positive |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.update_detects_by_ids(assigned_to_uuid="string",
                                        comment="string",
                                        ids=id_list,
                                        show_in_ui=boolean,
                                        status="string"
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.UpdateDetectsByIdsV2(assigned_to_uuid="string",
                                       comment="string",
                                       ids=id_list,
                                       show_in_ui=boolean,
                                       status="string"
                                       )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = ['ID1', 'ID2', 'ID3']

BODY = {
    "assigned_to_uuid": "string",
    "comment": "string",
    "ids": id_list,
    "show_in_ui": boolean,
    "status": "string"
}
response = falcon.command("UpdateDetectsByIdsV2", body=BODY)
print(response)

```

### GetDetectSummaries
View information about detections

#### PEP8 method name
*get_detect_summaries*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Datatype | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="150"> | body | _string_ | Full body payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | ID(s) of the detections to retrieve. View key attributes of detections, including the associated host, [disposition](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#patterndispositionvalue), objective/tactic/technique, adversary, and more.<BR/><BR/>Specify one or more detection IDs (max 1000 per request). Find detection IDs with the [`QueryDetects`](#querydetects) operation, the Falcon console, or the Streaming API. |

#### Usage
In order to use this method, either a `body` keyword or the `ids` keyword must be provided.

##### Service class example (PEP8 syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_detect_summaries(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetDetectSummaries(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = ['ID1', 'ID2', 'ID3']

BODY = {
    "ids": id_list
}

response = falcon.command("GetDetectSummaries", body=BODY)
print(response)

```

### QueryDetects
Search for detection IDs that match a given query

#### PEP8 method name
*query_detects*

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Datatype | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Filter detections using a query in [Falcon Query Language](Falcon-Query-Language) (FQL) An asterisk wildcard `*` includes all results.<BR/><BR/>[Complete list of available FQL filters](#available-fql-filters).<br/><br/>More details regarding filters can be found in the [documentation inside the Falcon console](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#detections_fql). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _integer_ | The maximum number of detections to return in this response (default: 9999; max: 9999). Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _integer_ | The first detection to return, where `0` is the latest detection. Use with the `limit` parameter to manage pagination of results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="150"> | query | _string_ | Full query string parameters payload in JSON format. |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Search all detection metadata for the provided string |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | query | _string_ | Sort detections using these options:<ul><li>`first_behavior`: Timestamp of the first behavior associated with this detection</li><li>`last_behavior`: Timestamp of the last behavior associated with this detection</li><li>`max_severity`: Highest severity of the behaviors associated with this detection</li><li>`max_confidence`: Highest confidence of the behaviors associated with this detection</li><li>`adversary_id`: ID of the adversary associated with this detection, if any</li><li>`devices.hostname`: Hostname of the host where this detection was detected</li></ul>Sort either `asc` (ascending) or `desc` (descending).<BR/><BR/>For example: `last_behavior\|asc` |

##### Available FQL Filters
The following tables detail acceptable values for the `filter` keyword described above.
Filter options are broken out into four categories:
+ General
+ Behavioral
+ Devices
+ Miscellaneous

###### General

| | | | | |
| :---- | :---- | :---- | :---- | :---- |
| adversary_ids | date_updated | last_behavior | max_severity_displayname | status | 
| assigned_to_name | detection_id | max_confidence | seconds_to_resolved | |
| cid | first_behavior | max_severity | seconds_to_triaged |  |

###### Behavioral - behaviors.filter

_Example: behaviors.ioc_type_

| | |  |
| :---- | :---- | :---- |
| alleged_filetype | md5 | sha256 |
| behavior_id | objective | tactic |
| cmdline | parent_details.parent_cmdline | technique |
| confidence | parent_details.parent_md5 | timestamp |
| contral_graph_id | parent_details.parent_process_id | triggering_process_id |
| device_id | parent_details.parent_process_graph_id | triggering_process_graph_id |
| filename | parent_details.parent_sha256 | user_id |
| ioc_source | pattern_disposition | user_name |
| ioc_type | scenario |  |
| ioc_value | severity | |

###### Devices - device.filter

_Example: device.platform_name_

| | | |
| :---- | :---- | :---- |
| agent_load_flags | first_seen | platform_name |
| agent_local_time | hostname | product_type |
| agent_version | last_seen | product_type_desc |
| bios_manufacturer | local_ip | release_group |
| bios_version | mac_address | reduced_functionality_mode |
| cid | machine_domain | serial_number |
| config_id_base | major_version | site_name |
| config_id_build | minor_version | status |
| config_id_platform | modified_timestamp | system_product_name |
| cpu_signature | os_version | system_manufacturer |
| device_id | ou |  |
| external_ip | platform_id |  |

###### Miscellaneous

| | | |
| :---- | :---- | :---- |
| hostinfo.domain | quarantined_files.id | 	quarantined_files.sha256 |
| hostinfo.active_directory_dn_display | quarantined_files.paths | quarantined_files.state |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

response = falcon.query_detects(offset=integer,
                                limit=integer,
                                sort="string",
                                filter="string",
                                q="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Detects

falcon = Detects(client_id="API_CLIENT_ID_HERE",
                 client_secret="API_CLIENT_SECRET_HERE"
                 )

response = falcon.QueryDetects(offset=integer,
                               limit=integer,
                               sort="string",
                               filter="string",
                               q="string"
                               )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "q": "string"
}

response = falcon.command("QueryDetects", parameters=PARAMS)
print(response)

```

