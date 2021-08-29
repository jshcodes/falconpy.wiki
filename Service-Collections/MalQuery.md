![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Malquery service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_quotas](#getmalqueryquotasv1) | [GetMalQueryQuotasV1](#getmalqueryquotasv1) | Get information about search and download quotas in your environment |
| [fuzzy_search](#postmalqueryfuzzysearchv1) | [PostMalQueryFuzzySearchV1](#postmalqueryfuzzysearchv1) | Search Falcon MalQuery quickly, but with more potential for false positives. Search for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. |
| [get_download](#getmalquerydownloadv1) | [GetMalQueryDownloadV1](#getmalquerydownloadv1) | Download a file indexed by MalQuery. Specify the file using its SHA256. Only one file is supported at this time |
| [get_metadata](#getmalquerymetadatav1) | [GetMalQueryMetadataV1](#getmalquerymetadatav1) | Retrieve indexed files metadata by their hash |
| [get_request](#getmalqueryrequestv1) | [GetMalQueryRequestV1](#getmalqueryrequestv1) | Check the status and results of an asynchronous request, such as hunt or exact-search. Supports a single request id at this time. |
| [get_samples](#getmalqueryentitiessamplesfetchv1) | [GetMalQueryEntitiesSamplesFetchV1](#getmalqueryentitiessamplesfetchv1) | Fetch a zip archive with password 'infected' containing the samples. Call this once the /entities/samples-multidownload request has finished processing |
| [samples_multidownload](#postmalqueryentitiessamplesmultidownloadv1) | [PostMalQueryEntitiesSamplesMultidownloadV1](#postmalqueryentitiessamplesmultidownloadv1) | Schedule samples for download. Use the result id with the /request endpoint to check if the download is ready after which you can call the /entities/samples-fetch to get the zip |
| [exact_search](#postmalqueryexactsearchv1) | [PostMalQueryExactSearchV1](#postmalqueryexactsearchv1) | Search Falcon MalQuery for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. You can filter results on criteria such as file type, file size and first seen date. Returns a request id which can be used with the /request endpoint |
| [hunt](#postmalqueryhuntv1) | [PostMalQueryHuntV1](#postmalqueryhuntv1) | Schedule a YARA-based search for execution. Returns a request id which can be used with the /request endpoint |


### GetMalQueryQuotasV1
Get information about search and download quotas in your environment

#### Content-Type
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

response = falcon.get_quotas()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

response = falcon.GetMalQueryQuotasV1()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetMalQueryQuotasV1")
print(response)
```

### PostMalQueryFuzzySearchV1
Search Falcon MalQuery quickly, but with more potential for false positives. Search for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Fuzzy search parameters. See model for more details. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.fuzzy_search(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.PostMalQueryFuzzySearchV1(body=BODY)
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

response = falcon.command("PostMalQueryFuzzySearchV1", body=BODY)
print(response)
```

### GetMalQueryDownloadV1
Download a file indexed by MalQuery. Specify the file using its SHA256. Only one file is supported at this time

#### Content-Type
- Produces: _application/octet-stream_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The file SHA256. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_download(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetMalQueryDownloadV1(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetMalQueryDownloadV1", ids=id_list)
print(response)
```

### GetMalQueryMetadataV1
Retrieve indexed files metadata by their hash

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The file SHA256. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_metadata(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetMalQueryMetadataV1(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetMalQueryMetadataV1", ids=id_list)
print(response)
```

### GetMalQueryRequestV1
Check the status and results of an asynchronous request, such as hunt or exact-search. Supports a single request id at this time.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Identifier of a MalQuery request |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_request(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetMalQueryRequestV1(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetMalQueryRequestV1", ids=id_list)
print(response)
```

### GetMalQueryEntitiesSamplesFetchV1
Fetch a zip archive with password 'infected' containing the samples. Call this once the /entities/samples-multidownload request has finished processing

#### Content-Type
- Produces: _application/zip_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | Multidownload job id |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_samples(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetMalQueryEntitiesSamplesFetchV1(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetMalQueryEntitiesSamplesFetchV1", ids=id_list)
print(response)
```

### PostMalQueryEntitiesSamplesMultidownloadV1
Schedule samples for download. Use the result id with the /request endpoint to check if the download is ready after which you can call the /entities/samples-fetch to get the zip

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Download request. See model for more details. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.samples_multidownload(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.PostMalQueryEntitiesSamplesMultidownloadV1(body=BODY)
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

response = falcon.command("PostMalQueryEntitiesSamplesMultidownloadV1", body=BODY)
print(response)
```

### PostMalQueryExactSearchV1
Search Falcon MalQuery for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. You can filter results on criteria such as file type, file size and first seen date. Returns a request id which can be used with the /request endpoint

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Exact search parameters. See model for more details. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.exact_search(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.PostMalQueryExactSearchV1(body=BODY)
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

response = falcon.command("PostMalQueryExactSearchV1", body=BODY)
print(response)
```

### PostMalQueryHuntV1
Schedule a YARA-based search for execution. Returns a request id which can be used with the /request endpoint

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Hunt parameters. See model for more details. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.hunt(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.malquery import MalQuery

falcon = MalQuery(client_id="API_CLIENT_ID_HERE",
                  client_secret="API_CLIENT_SECRET_HERE"
                  )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.PostMalQueryHuntV1(body=BODY)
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

response = falcon.command("PostMalQueryHuntV1", body=BODY)
print(response)
```

