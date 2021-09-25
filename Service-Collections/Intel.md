![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Intel service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[QueryIntelActorEntities](#queryintelactorentities)__</td></tr><tr><td>PEP 8</td><td>[query_actor_entities](#queryintelactorentities)</td></tr></table> | Get info about actors that match provided FQL filters. |
| <table><tr><td colspan='2'>__[QueryIntelIndicatorEntities](#queryintelindicatorentities)__</td></tr><tr><td>PEP 8</td><td>[query_indicator_entities](#queryintelindicatorentities)</td></tr></table> | Get info about indicators that match provided FQL filters. |
| <table><tr><td colspan='2'>__[QueryIntelReportEntities](#queryintelreportentities)__</td></tr><tr><td>PEP 8</td><td>[query_report_entities](#queryintelreportentities)</td></tr></table> | Get info about reports that match provided FQL filters. |
| <table><tr><td colspan='2'>__[GetIntelActorEntities](#getintelactorentities)__</td></tr><tr><td>PEP 8</td><td>[get_actor_entities](#getintelactorentities)</td></tr></table> | Retrieve specific actors using their actor IDs. |
| <table><tr><td colspan='2'>__[GetIntelIndicatorEntities](#getintelindicatorentities)__</td></tr><tr><td>PEP 8</td><td>[get_indicator_entities](#getintelindicatorentities)</td></tr></table> | Retrieve specific indicators using their indicator IDs. |
| <table><tr><td colspan='2'>__[GetIntelReportPDF](#getintelreportpdf)__</td></tr><tr><td>PEP 8</td><td>[get_report_pdf](#getintelreportpdf)</td></tr></table> | Return a Report PDF attachment |
| <table><tr><td colspan='2'>__[GetIntelReportEntities](#getintelreportentities)__</td></tr><tr><td>PEP 8</td><td>[get_report_entities](#getintelreportentities)</td></tr></table> | Retrieve specific reports using their report IDs. |
| <table><tr><td colspan='2'>__[GetIntelRuleFile](#getintelrulefile)__</td></tr><tr><td>PEP 8</td><td>[get_rule_file](#getintelrulefile)</td></tr></table> | Download earlier rule sets. |
| <table><tr><td colspan='2'>__[GetLatestIntelRuleFile](#getlatestintelrulefile)__</td></tr><tr><td>PEP 8</td><td>[get_latest_rule_file](#getlatestintelrulefile)</td></tr></table> | Download the latest rule set. |
| <table><tr><td colspan='2'>__[GetIntelRuleEntities](#getintelruleentities)__</td></tr><tr><td>PEP 8</td><td>[get_rule_entities](#getintelruleentities)</td></tr></table> | Retrieve details for rule sets for the specified ids. |
| <table><tr><td colspan='2'>__[QueryIntelActorIds](#queryintelactorids)__</td></tr><tr><td>PEP 8</td><td>[query_actor_ids](#queryintelactorids)</td></tr></table> | Get actor IDs that match provided FQL filters. |
| <table><tr><td colspan='2'>__[QueryIntelIndicatorIds](#queryintelindicatorids)__</td></tr><tr><td>PEP 8</td><td>[query_indicator_ids](#queryintelindicatorids)</td></tr></table> | Get indicators IDs that match provided FQL filters. |
| <table><tr><td colspan='2'>__[QueryIntelReportIds](#queryintelreportids)__</td></tr><tr><td>PEP 8</td><td>[query_report_ids](#queryintelreportids)</td></tr></table> | Get report IDs that match provided FQL filters. |
| <table><tr><td colspan='2'>__[QueryIntelRuleIds](#queryintelruleids)__</td></tr><tr><td>PEP 8</td><td>[query_rule_ids](#queryintelruleids)</td></tr></table> | Search for rule IDs that match provided filter criteria. |


### QueryIntelActorEntities
Get info about actors that match provided FQL filters.

#### PEP8 method name
*query_actor_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return actors from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of actors to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters.<BR/><BR/>Filter parameters include: <table><tr><td>actors</td><td>sub_type.name</td></tr><tr><td>actors.id</td><td>sub_type.slug</td></tr><tr><td>actors.name</td><td>tags</td></tr><tr><td>actors.slug</td><td>tags.id</td></tr><tr><td>actors.url</td><td>tags.slug</td></tr><tr><td>created_date</td><td>tags.value</td></tr><tr><td>description</td><td>target_countries</td></tr><tr><td>id</td><td>target_countries.id</td></tr><tr><td>last_modified_date</td><td>target_countries.slug</td></tr><tr><td>motivations</td><td>target_countries.value</td></tr><tr><td>motivations.id</td><td>target_industries</td></tr><tr><td>motivations.slug</td><td>target_industries.id</td></tr><tr><td>motivations.value</td><td>target_industries.slug</td></tr><tr><td>name</td><td>target_industries.value</td></tr><tr><td>name.raw</td><td>type</td></tr><tr><td>short_description</td><td>type.id</td></tr><tr><td>slug</td><td>type.name</td></tr><tr><td>sub_type</td><td>type.slug</td></tr><tr><td>sub_type.id</td><td>url</td></tr></table> |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__. <BR/><BR/> Ex: slug \_\_full__. <BR/><BR/>  Defaults to \_\_basic__. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_actor_entities(offset=integer,
                                       limit=integer,
                                       sort="string",
                                       filter="string",
                                       q="string",
                                       fields=["string", "string"]
                                       )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelActorEntities(offset=integer,
                                          limit=integer,
                                          sort="string",
                                          filter="string",
                                          q="string",
                                          fields=["string", "string"]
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
    "q": "string",
    "fields": [
       "string",
       "string"
    ]
}

response = falcon.command("QueryIntelActorEntities", parameters=PARAMS)
print(response)

```

### QueryIntelIndicatorEntities
Get info about indicators that match provided FQL filters.

#### PEP8 method name
*query_indicator_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return indicators from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of indicators to return. The number must be between 1 and 50000 |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: published_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters.<BR/><BR/>Filter parameters include:<BR/><table><tr><td>_marker</td><td>labels.name</td></tr><tr><td>actors</td><td>last_updated</td></tr><tr><td>deleted</td><td>malicious_confidence</td></tr><tr><td>domain_types</td><td>malware_families</td></tr><tr><td>id</td><td>published_date</td></tr><tr><td>indicator</td><td>reports</td></tr><tr><td>ip_address_types</td><td>targets</td></tr><tr><td>kill_chains</td><td>threat_types</td></tr><tr><td>labels</td><td>type</td></tr><tr><td>labels.created_on</td><td>vulnerabilities</td></tr><tr><td>labels.last_valid_on</td><td>&nbsp;</td></tr></table> |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __include_deleted__ | query | _boolean_ | If true, include both published and deleted indicators in the response. Defaults to false. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_indicator_entities(offset=integer,
                                           limit=integer,
                                           sort="string",
                                           filter="string",
                                           q="string",
                                           include_deleted=boolean
                                           )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelIndicatorEntities(offset=integer,
                                              limit=integer,
                                              sort="string",
                                              filter="string",
                                              q="string",
                                              include_deleted=boolean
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
    "q": "string",
    "include_deleted": boolean
}

response = falcon.command("QueryIntelIndicatorEntities", parameters=PARAMS)
print(response)

```

### QueryIntelReportEntities
Get info about reports that match provided FQL filters.

#### PEP8 method name
*query_report_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return reports from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of reports to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order. Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters.<BR/><BR/>Filter parameters include: <table><tr><td>actors</td><td>sub_type.name</td></tr><tr><td>actors.id</td><td>sub_type.slug</td></tr><tr><td>actors.name</td><td>tags</td></tr><tr><td>actors.slug</td><td>tags.id</td></tr><tr><td>actors.url</td><td>tags.slug</td></tr><tr><td>created_date</td><td>tags.value</td></tr><tr><td>description</td><td>target_countries</td></tr><tr><td>id</td><td>target_countries.id</td></tr><tr><td>last_modified_date</td><td>target_countries.slug</td></tr><tr><td>motivations</td><td>target_countries.value</td></tr><tr><td>motivations.id</td><td>target_industries</td></tr><tr><td>motivations.slug</td><td>target_industries.id</td></tr><tr><td>motivations.value</td><td>target_industries.slug</td></tr><tr><td>name</td><td>target_industries.value</td></tr><tr><td>name.raw</td><td>type</td></tr><tr><td>short_description</td><td>type.id</td></tr><tr><td>slug</td><td>type.name</td></tr><tr><td>sub_type</td><td>type.slug</td></tr><tr><td>sub_type.id</td><td>url</td></tr></table> |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__.<BR/><BR/>Ex: slug \_\_full__. <BR/><BR/> Defaults to \_\_basic__. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_report_entities(offset=integer,
                                        limit=integer,
                                        sort="string",
                                        filter="string",
                                        q="string",
                                        fields=["string", "string"]
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelReportEntities(offset=integer,
                                           limit=integer,
                                           sort="string",
                                           filter="string",
                                           q="string",
                                           fields=["string", "string"]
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
    "q": "string",
    "fields": [
       "string",
       "string"
    ]
}

response = falcon.command("QueryIntelReportEntities", parameters=PARAMS)
print(response)

```

### GetIntelActorEntities
Retrieve specific actors using their actor IDs.

#### PEP8 method name
*get_actor_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the actors you want to retrieve. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__. <BR/><BR/> Ex: slug \_\_full__. <BR/><BR/> Defaults to \_\_basic__. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_actor_entities(fields=["string", "string"], ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetIntelActorEntities(fields=["string", "string"], ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "fields": [
       "string",
       "string"
    ]
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetIntelActorEntities", parameters=PARAMS, ids=id_list)
print(response)

```

### GetIntelIndicatorEntities
Retrieve specific indicators using their indicator IDs.

#### PEP8 method name
*get_indicator_entities*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
|  | __body__ | body | _string_ | Full JSON payload passing the `ids` parameter as a list. |
|  | __ids__ | query | array (_string_) | The IDs of the indicators you want to retrieve. |

#### Usage
You must use either the `body` or the `ids` keywords in order to use this method.

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_indicator_entities(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetIntelIndicatorEntities(ids=id_list)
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

response = falcon.command("GetIntelIndicatorEntities", body=BODY)
print(response)

```

### GetIntelReportPDF
Return a Report PDF attachment

#### PEP8 method name
*get_report_pdf*

#### Content-Type
- Produces: _application/octet-stream_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __body__ | body | _string_ | Full JSON payload passing the `id` parameter as a list. |
| | __id__ | body | _string_ | The ID of the report you want to download as a PDF. <BR/> __Service Class usage only__ |


#### Usage
The `id` parameter must be passed to the Uber class as part of the parameters dictionary.

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.ext"

response = falcon.get_report_pdf(id="string")
open(save_file, 'wb').write(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.ext"

response = falcon.GetIntelReportPDF(id="string")
open(save_file, 'wb').write(response)
```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string"
}

save_file = "some_file.ext"

response = falcon.command("GetIntelReportPDF", parameters=PARAMS)
open(save_file, 'wb').write(response)
```

### GetIntelReportEntities
Retrieve specific reports using their report IDs.

#### PEP8 method name
*get_report_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the reports you want to retrieve. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__. <BR/><BR/> Ex: slug \_\_full__. <BR/><BR/> Defaults to \_\_basic__. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_report_entities(fields=["string", "string"], ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetIntelReportEntities(fields=["string", "string"], ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "fields": [
       "string",
       "string"
    ]
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetIntelReportEntities", parameters=PARAMS, ids=id_list)
print(response)

```

### GetIntelRuleFile
Download earlier rule sets.

#### PEP8 method name
*get_rule_file*

#### Content-Type
- Produces: _application/zip_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _integer_ | The ID of the rule set. |
| | __format__ | query | _string_ | Choose the format you want the rule set in. Valid formats are `zip` and `gzip`. Defaults to _zip_. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.zip"

response = falcon.get_rule_file(id=integer, format="string")
open(save_file, 'wb').write(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.zip"

response = falcon.GetIntelRuleFile(id=integer, format="string")
open(save_file, 'wb').write(response)
```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": integer,
    "format": "string"
}

save_file = "some_file.zip"

response = falcon.command("GetIntelRuleFile", parameters=PARAMS)
open(save_file, 'wb').write(response)
```

### GetLatestIntelRuleFile
Download the latest rule set.

#### PEP8 method name
*get_latest_rule_file*

#### Content-Type
- Produces: _application/zip_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __type__ | query | _string_ | The rule news report type.<BR/><BR/>Accepted values:<ul><li>snort-suricata-master</li><li>snort-suricata-update</li><li>snort-suricata-changelog</li><li>yara-master</li><li>yara-update</li><li>yara-changelog</li><li>common-event-format</li><li>netwitness</li></ul> |
| | __format__ | query | _string_ | Choose the format you want the rule set in. Valid formats are `zip` and `gzip`. Defaults to _zip_. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.zip"

response = falcon.get_latest_rule_file(type="string", format="string")
open(save_file, 'wb').write(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

save_file = "some_file.zip"

response = falcon.GetLatestIntelRuleFile(type="string", format="string")
open(save_file, 'wb').write(response)
```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "type": "string",
    "format": "string"
}

save_file = "some_file.zip"

response = falcon.command("GetLatestIntelRuleFile", parameters=PARAMS)
open(save_file, 'wb').write(response)
```

### GetIntelRuleEntities
Retrieve details for rule sets for the specified ids.

#### PEP8 method name
*get_rule_entities*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The ids of rules to return. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rule_entities(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetIntelRuleEntities(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetIntelRuleEntities", ids=id_list)
print(response)

```

### QueryIntelActorIds
Get actor IDs that match provided FQL filters.

#### PEP8 method name
*query_actor_ids*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return actors IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of actor IDs to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_actor_ids(offset=integer,
                                  limit=integer,
                                  sort="string",
                                  filter="string",
                                  q="string"
                                  )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelActorIds(offset=integer,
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

response = falcon.command("QueryIntelActorIds", parameters=PARAMS)
print(response)

```

### QueryIntelIndicatorIds
Get indicators IDs that match provided FQL filters.

#### PEP8 method name
*query_indicator_ids*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return indicator IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of indicator IDs to return. The number must be between 1 and 50000 |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: published_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  _marker, actors, deleted, domain_types, id, indicator, ip_address_types, kill_chains, labels, labels.created_on, labels.last_valid_on, labels.name, last_updated, malicious_confidence, malware_families, published_date, reports, targets, threat_types, type, vulnerabilities. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __include_deleted__ | query | _boolean_ | If true, include both published and deleted indicators in the response. Defaults to false. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_indicator_ids(offset=integer,
                                      limit=integer,
                                      sort="string",
                                      filter="string",
                                      q="string",
                                      include_deleted=boolean
                                      )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelIndicatorIds(offset=integer,
                                         limit=integer,
                                         sort="string",
                                         filter="string",
                                         q="string",
                                         include_deleted=boolean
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
    "q": "string",
    "include_deleted": boolean
}

response = falcon.command("QueryIntelIndicatorIds", parameters=PARAMS)
print(response)

```

### QueryIntelReportIds
Get report IDs that match provided FQL filters.

#### PEP8 method name
*query_report_ids*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return report IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of report IDs to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_report_ids(offset=integer,
                                   limit=integer,
                                   sort="string",
                                   filter="string",
                                   q="string"
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelReportIds(offset=integer,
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

response = falcon.command("QueryIntelReportIds", parameters=PARAMS)
print(response)

```

### QueryIntelRuleIds
Search for rule IDs that match provided filter criteria.

#### PEP8 method name
*query_rule_ids*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return reports from. Defaults to 0. |
| | __limit__ | query | _integer_ | The number of rule IDs to return. Defaults to 10. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __name__ | query | array (_string_) | Search by rule title. |
| :white_check_mark: | __type__ | query | _string_ | The rule news report type. Accepted values:  snort-suricata-master  snort-suricata-update  snort-suricata-changelog  yara-master  yara-update  yara-changelog  common-event-format  netwitness |
| | __description__ | query | array (_string_) | Substring match on description field. |
| | __tags__ | query | array (_string_) | Search for rule tags. |
| | __min_created_date__ | query | _integer_ | Filter results to those created on or after a certain date. |
| | __max_created_date__ | query | _string_ | Filter results to those created on or before a certain date. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_rule_ids(offset=integer,
                                 limit=integer,
                                 sort="string",
                                 name=["string", "string"],
                                 type="string",
                                 description=["string", "string"],
                                 tags=["string", "string"],
                                 min_created_date=integer,
                                 max_created_date="string",
                                 q="string"
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import Intel

falcon = Intel(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryIntelRuleIds(offset=integer,
                                    limit=integer,
                                    sort="string",
                                    name=["string", "string"],
                                    type="string",
                                    description=["string", "string"],
                                    tags=["string", "string"],
                                    min_created_date=integer,
                                    max_created_date="string",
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
    "name": [
       "string",
       "string"
    ],
    "type": "string",
    "description": [
       "string",
       "string"
    ],
    "tags": [
       "string",
       "string"
    ],
    "min_created_date": integer,
    "max_created_date": "string",
    "q": "string"
}

response = falcon.command("QueryIntelRuleIds", parameters=PARAMS)
print(response)

```

