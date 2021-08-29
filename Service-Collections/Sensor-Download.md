![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Sensor Download service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_combined_sensor_installers_by_query](#getcombinedsensorinstallersbyquery) | [GetCombinedSensorInstallersByQuery](#getcombinedsensorinstallersbyquery) | Get sensor installer details by provided query |
| [download_sensor_installer](#downloadsensorinstallerbyid) | [DownloadSensorInstallerById](#downloadsensorinstallerbyid) | Download sensor installer by SHA256 ID |
| [get_sensor_installer_entities](#getsensorinstallersentities) | [GetSensorInstallersEntities](#getsensorinstallersentities) | Get sensor installer details by provided SHA256 IDs |
| [get_sensor_installer_ccid](#getsensorinstallersccidbyquery) | [GetSensorInstallersCCIDByQuery](#getsensorinstallersccidbyquery) | Get CCID to use with sensor installers |
| [get_sensor_installers_by_query](#getsensorinstallersbyquery) | [GetSensorInstallersByQuery](#getsensorinstallersbyquery) | Get sensor installer IDs by provided query |


### GetCombinedSensorInstallersByQuery
Get sensor installer details by provided query

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first item to return, where 0 is the latest item. Use with the limit parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The number of items to return in this response (default: 100, max: 500). Use with the offset parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort items using their properties. Common sort options include:  <ul><li>version|asc</li><li>release_date|desc</li></ul> |
| | __filter__ | query | _string_ | Filter items using a query in Falcon Query Language (FQL). An asterisk wildcard * includes all results.  Common filter options include: <ul><li>platform:"windows"</li><li>version:>"5.2"</li></ul> |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_combined_sensor_installers_by_query(offset=integer,
                                                          limit=integer,
                                                          sort="string",
                                                          filter="string"
                                                          )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetCombinedSensorInstallersByQuery(offset=integer,
                                                     limit=integer,
                                                     sort="string",
                                                     filter="string"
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
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("GetCombinedSensorInstallersByQuery", parameters=PARAMS)
print(response)
```

### DownloadSensorInstallerById
Download sensor installer by SHA256 ID

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | SHA256 of the installer to download |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.download_sensor_installer(id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.DownloadSensorInstallerById(id="string")
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string"
}

response = falcon.command("DownloadSensorInstallerById", parameters=PARAMS)
print(response)
```

### GetSensorInstallersEntities
Get sensor installer details by provided SHA256 IDs

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The IDs of the installers |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_sensor_installer_entities(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSensorInstallersEntities(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetSensorInstallersEntities", ids=id_list)
print(response)
```

### GetSensorInstallersCCIDByQuery
Get CCID to use with sensor installers

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_sensor_installer_ccid()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetSensorInstallersCCIDByQuery()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetSensorInstallersCCIDByQuery")
print(response)
```

### GetSensorInstallersByQuery
Get sensor installer IDs by provided query

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first item to return, where 0 is the latest item. Use with the limit parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The number of items to return in this response (default: 100, max: 500). Use with the offset parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort items using their properties. Common sort options include:  <ul><li>version|asc</li><li>release_date|desc</li></ul> |
| | __filter__ | query | _string_ | Filter items using a query in Falcon Query Language (FQL). An asterisk wildcard * includes all results.  Common filter options include: <ul><li>platform:"windows"</li><li>version:>"5.2"</li></ul> |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_sensor_installers_by_query(offset=integer,
                                                 limit=integer,
                                                 sort="string",
                                                 filter="string"
                                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.sensor_download import SensorDownload

falcon = SensorDownload(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetSensorInstallersByQuery(offset=integer,
                                             limit=integer,
                                             sort="string",
                                             filter="string"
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
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("GetSensorInstallersByQuery", parameters=PARAMS)
print(response)
```

