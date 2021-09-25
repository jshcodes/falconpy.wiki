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

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __body__ | body | _string_ | Query criteria and settings <BR/><BR/> __If you are using the other keywords, the `body` keyword is *NOT REQUIRED* when using the Service Class__ |
| | date_ranges | body | array (_dict_) |  List of dictionaries. |
| | field | body | _string_ |  String. |
| | filter | body | _string_ |  FQL syntax. String. |
| | interval | body | _string_ |  String. |
| | min_doc_count | body | _integer_ |  Minimum number of documents required to match. Integer. |
| | missing | body | _string_ |  String. |
| | name | body | _string_ |  Scan name. String. |
| | q | body | _string_ |  FQL syntax. String. |
| | ranges | body | array (_dict_) |  List of dictionaries. |
| | size | body | _integer_ |  Integer. |
| | sort | body | _string_ |  FQL syntax. String. |
| | sub_aggregates | body | _string_ |  List of strings. |
| | time_zone | body | _string_ |  String. |
| | type | body | _string_ |  String. |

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

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __assigned_to_uuid__ | body | _string_ | A user ID to assign the detection to. |
| | __body__ | body | _string_ | This endpoint modifies attributes (state and assignee) of detections. This endpoint accepts a query formatted as a JSON array of key-value pairs. You can update one or more attributes one or more detections with a single request.<BR><ul><li>**`assigned_to_uuid`**  A user ID, such as `1234567891234567891`</li><li>**`ids`**  One or more detection IDs, which you can find with the `query_detects` method, the Falcon console, or the Streaming API.</li><li>**`show_in_ui`**<ul><li>`true`: This detection is displayed in Falcon</li><li>`false`: This detection is not displayed in Falcon. Most commonly used together with the `status` key's `false_positive` value.</li></ul></li><li>**`status`**  <ul><li>`new`</li><li>`in_progress`</li><li>`true_positive`</li><li>`false_positive`</li><li>`ignored`</li></ul></li><li>**`comment`** Optional comment to add to the detection. Comments are displayed with the detection in Falcon and usually used to provide context or notes for other Falcon users. A detection can have multiple comments over time.</li></ul>__If you are using the other available keyword arguments, the `body` keyword is _NOT REQUIRED_ when using this operation with the service class__ |
| | __comment__ | body | _string_ | Optional comment to add to the detection. Comments are displayed with the detection in Falcon and are usually used to provide context or notes for other Falcon users. A detection can have multiple comments over time. |
| | __ids__ | body | array (_string_) | ID(s) of the detection to update. String or list of strings. |
| | __show_in_ui__ | body | _boolean_ | Boolean determining if this detection is displayed in the Falcon console. |
| | __status__ | body | _string_ | Current status of the detection. <BR/><BR/>Allowed values:<ul><li>ignored</li><li>new</li><li>in_progress</li><li>true_positive</li><li>false_positive |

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

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __body__ | body | _string_ | View key attributes of detections, including the associated host, [disposition](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#patterndispositionvalue), objective/tactic/technique, adversary, and more. Specify one or more detection IDs (max 1000 per request). Find detection IDs with the `query_detects` method, the Falcon console, or the Streaming API. |
| | __ids__ | body | array (_string_) | ID(s) of the detections to retrieve. String or list of strings. |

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

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first detection to return, where `0` is the latest detection. Use with the `limit` parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The maximum number of detections to return in this response (default: 9999; max: 9999). Use with the `offset` parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort detections using these options:<ul><li>`first_behavior`: Timestamp of the first behavior associated with this detection</li><li>`last_behavior`: Timestamp of the last behavior associated with this detection</li><li>`max_severity`: Highest severity of the behaviors associated with this detection</li><li>`max_confidence`: Highest confidence of the behaviors associated with this detection</li><li>`adversary_id`: ID of the adversary associated with this detection, if any</li><li>`devices.hostname`: Hostname of the host where this detection was detected</li></ul>Sort either `asc` (ascending) or `desc` (descending). For example: `last_behavior\|asc` |
| | __filter__ | query | _string_ | Filter detections using a query in Falcon Query Language (FQL) An asterisk wildcard `*` includes all results.<br/><br/><strong>General</strong><table><tr><td>adversary_ids</td><td>max_confidence</td></tr><tr><td>assigned_to_name</td><td>max_severity</td></tr><tr><td>cid</td><td>max_severity_displayname</td></tr><tr><td>date_updated</td><td>seconds_to_triaged</td></tr><tr><td>detection_id</td><td>seconds_to_resolved</td></tr><tr><td>first_behavior</td><td>status</td></tr><tr><td colspan='2'>last_behavior</td></tr></table><strong>Behavioral (*behaviors.filter*)</strong><BR/><em>Ex: behaviors.md5</em><table><tr><td>alleged_filetype</td><td>pattern_disposition</td></tr><tr><td>behavior_id</td><td>scenario</td></tr><tr><td>cmdline</td><td>severity</td></tr><tr><td>confidence</td><td>sha256</td></tr><tr><td>control_graph_id</td><td>tactic</td></tr><tr><td>device_id</td><td>technique</td></tr><tr><td>filename</td><td>timestamp</td></tr><tr><td>ioc_source</td><td>triggering_process_id</td></tr><tr><td>ioc_type</td><td>triggering_process_graph_id</td></tr><tr><td>ioc_value</td><td>user_id</td></tr><tr><td>md5</td><td>user_name</td></tr><tr><td colspan='2'>objective</td></tr><tr><td colspan='2'>parent_details.parent_cmdline</td></tr><tr><td colspan='2'>parent_details.parent_md5</td></tr><tr><td colspan='2'>parent_details.parent_process_id</td></tr><tr><td colspan='2'>parent_details.parent_process_graph_id</td></tr><tr><td colspan='2'>parent_details.parent_sha256</td></tr></table><strong>Devices (*device.filter*)</strong><BR/><em>Ex: device.platform_name</em><BR/><table><tr><td>agent_load_flags</td><td>machine_domain</td></tr><tr><td>agent_local_time</td><td>major_version</td></tr><tr><td>agent_version</td><td>minor_version</td></tr><tr><td>bios_manufacturer</td><td>modified_timestamp</td></tr><tr><td>bios_version</td><td>os_version</td></tr><tr><td>cid</td><td>ou</td></tr><tr><td>config_id_base</td><td>platform_id</td></tr><tr><td>config_id_build</td><td>platform_name</td></tr><tr><td>config_id_platform</td><td>product_type</td></tr><tr><td>cpu_signature</td><td>product_type_desc</td></tr><tr><td>device_id</td><td>release_group</td></tr><tr><td>external_ip</td><td>reduced_functionality_mode</td></tr><tr><td>first_seen</td><td>serial_number</td></tr><tr><td>hostname</td><td>site_name</td></tr><tr><td>last_seen</td><td>status</td></tr><tr><td>local_ip</td><td>system_product_name</td></tr><tr><td>mac_address</td><td>system_manufacturer</td></tr></table><strong>Miscellaneous</strong><table><tr><td colspan='2'>hostinfo.domain</td></tr><tr><td colspan='2'>hostinfo.active_directory_dn_display</td></tr><tr><td>quarantined_files.id</td><td>quarantined_files.sha256</td></tr><tr><td>quarantined_files.paths</td><td>quarantined_files.state</td></tr></table>More details regarding filters can be found in the [documentation inside the Falcon console](https://falcon.crowdstrike.com/support/documentation/2/query-api-reference#detections_fql). |
| | __q__ | query | _string_ | Search all detection metadata for the provided string |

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

