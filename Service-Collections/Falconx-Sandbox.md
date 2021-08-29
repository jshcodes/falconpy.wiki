![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Falconx Sandbox service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_artifacts](#getartifacts) | [GetArtifacts](#getartifacts) | Download IOC packs, PCAP files, and other analysis artifacts. |
| [get_summary_reports](#getsummaryreports) | [GetSummaryReports](#getsummaryreports) | Get a short summary version of a sandbox report. |
| [get_reports](#getreports) | [GetReports](#getreports) | Get a full sandbox report. |
| [delete_report](#deletereport) | [DeleteReport](#deletereport) | Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint. |
| [get_submissions](#getsubmissions) | [GetSubmissions](#getsubmissions) | Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| [submit](#submit) | [Submit](#submit) | Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| [query_reports](#queryreports) | [QueryReports](#queryreports) | Find sandbox reports by providing an FQL filter and paging details. Returns a set of report IDs that match your criteria. |
| [query_submissions](#querysubmissions) | [QuerySubmissions](#querysubmissions) | Find submission IDs for uploaded files by providing an FQL filter and paging details. Returns a set of submission IDs that match your criteria. |
| [get_sample](#getsamplev2) | [GetSampleV2](#getsamplev2) | Retrieves the file associated with the given ID (SHA256) |
| [upload_sample](#uploadsamplev2) | [UploadSampleV2](#uploadsamplev2) | Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file. |
| [delete_sample](#deletesamplev2) | [DeleteSampleV2](#deletesamplev2) | Removes a sample, including file, meta and submissions from the collection |
| [query_sample](#querysamplev1) | [QuerySampleV1](#querysamplev1) | Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200 |


### GetArtifacts
Download IOC packs, PCAP files, and other analysis artifacts.

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | ID of an artifact, such as an IOC pack, PCAP file, or actor image. Find an artifact ID in a report or summary. |
| | __name__ | query | _string_ | The name given to your downloaded file. |
| | __Accept_Encoding__ | header | _string_ | Format used to compress your downloaded file. Currently, you must provide the value `gzip`, the only valid format. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

HEADERS = {
    "Accept-Encoding": "string"
}

response = falcon.get_artifacts(id="string", name="string", headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

HEADERS = {
    "Accept-Encoding": "string"
}

response = falcon.GetArtifacts(id="string", name="string", headers=HEADERS)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string",
    "name": "string"
}

HEADERS = {
    "Accept-Encoding": "string"
}

response = falcon.command("GetArtifacts", parameters=PARAMS, headers=HEADERS)
print(response)
```

### GetSummaryReports
Get a short summary version of a sandbox report.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ID of a summary. Find a summary ID from the response when submitting a malware sample or search with `/falconx/queries/reports/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_summary_reports(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSummaryReports(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetSummaryReports", ids=id_list)
print(response)
```

### GetReports
Get a full sandbox report.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ID of a report. Find a report ID from the response when submitting a malware sample or search with `/falconx/queries/reports/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_reports(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetReports(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetReports", ids=id_list)
print(response)
```

### DeleteReport
Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | ID of a report. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_report(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteReport(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteReport", ids=id_list)
print(response)
```

### GetSubmissions
Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ID of a submitted malware sample. Find a submission ID from the response when submitting a malware sample or search with `/falconx/queries/submissions/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_submissions(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSubmissions(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetSubmissions", ids=id_list)
print(response)
```

### Submit
Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Submit either a URL or a sample SHA256 for sandbox analysis. The sample file must have been previously uploaded through `/samples/entities/samples/v2`. You must specify a JSON object that includes the `falconx.SubmissionParametersV1` key/value pairs shown below.  **`environment_id`**: Specifies the sandbox environment used for analysis. Values:  - `300`: Linux Ubuntu 16.04, 64-bit - `200`: Android (static analysis) - `160`: Windows 10, 64-bit - `110`: Windows 7, 64-bit - `100`: Windows 7, 32-bit  **`sha256`** ID of the sample, which is a SHA256 hash value. Find a sample ID from the response when uploading a malware sample or search with `/falconx/queries/submissions/v1`.The `url` parameter must be unset if `sha256` is used.  **`url`** A web page or file URL. It can be HTTP(S) or FTP. The `sha256` parameter must be unset if `url` is used.  **`action_script`** (optional): Runtime script for sandbox analysis. Values:  - `default` - `default_maxantievasion` - `default_randomfiles` - `default_randomtheme` - `default_openie`  **`command_line`** (optional): Command line script passed to the submitted file at runtime. Max length: 2048 characters  **`document_password`** (optional): Auto-filled for Adobe or Office files that prompt for a password. Max length: 32 characters  **`enable_tor`** (optional): If `true`, sandbox analysis routes network traffic via TOR. Default: `false`.  **`submit_name`** (optional): Name of the malware sample that's used for file type detection and analysis  **`system_date`** (optional): Set a custom date in the format `yyyy-MM-dd` for the sandbox environment  **`system_time`** (optional): Set a custom time in the format `HH:mm` for the sandbox environment. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.submit(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.Submit(body=BODY)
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

response = falcon.command("Submit", body=BODY)
print(response)
```

### QueryReports
Find sandbox reports by providing an FQL filter and paging details. Returns a set of report IDs that match your criteria.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | The offset to start retrieving reports from. |
| | __limit__ | query | _integer_ | Maximum number of report IDs to return. Max: 5000. |
| | __sort__ | query | _string_ | Sort order: `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.query_reports(filter="string",
                                offset="string",
                                limit=integer,
                                sort="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.QueryReports(filter="string",
                               offset="string",
                               limit=integer,
                               sort="string"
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
    "filter": "string",
    "offset": "string",
    "limit": integer,
    "sort": "string"
}

response = falcon.command("QueryReports", parameters=PARAMS)
print(response)
```

### QuerySubmissions
Find submission IDs for uploaded files by providing an FQL filter and paging details. Returns a set of submission IDs that match your criteria.

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | The offset to start retrieving submissions from. |
| | __limit__ | query | _integer_ | Maximum number of submission IDs to return. Max: 5000. |
| | __sort__ | query | _string_ | Sort order: `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.query_submissions(filter="string",
                                    offset="string",
                                    limit=integer,
                                    sort="string"
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.QuerySubmissions(filter="string",
                                   offset="string",
                                   limit=integer,
                                   sort="string"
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
    "filter": "string",
    "offset": "string",
    "limit": integer,
    "sort": "string"
}

response = falcon.command("QuerySubmissions", parameters=PARAMS)
print(response)
```

### GetSampleV2
Retrieves the file associated with the given ID (SHA256)

#### Content-Type
- Produces: _application/octet-stream_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | The file SHA256. |
| | __password_protected__ | query | _boolean_ | Flag whether the sample should be zipped and password protected with pass='infected' |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_sample(password_protected=boolean, ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSampleV2(password_protected=boolean, ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "password_protected": boolean
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetSampleV2", parameters=PARAMS, ids=id_list)
print(response)
```

### UploadSampleV2
Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file.

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __sample__ | formData | _file_ | Content of the uploaded sample in binary format. For example, use `--data-binary @$FILE_PATH` when using cURL. Max file size: 256 MB.  Accepted file formats:  - Portable executables: `.exe`, `.scr`, `.pif`, `.dll`, `.com`, `.cpl`, etc. - Office documents: `.doc`, `.docx`, `.ppt`, `.pps`, `.pptx`, `.ppsx`, `.xls`, `.xlsx`, `.rtf`, `.pub` - PDF - APK - Executable JAR - Windows script component: `.sct` - Windows shortcut: `.lnk` - Windows help: `.chm` - HTML application: `.hta` - Windows script file: `.wsf` - Javascript: `.js` - Visual Basic: `.vbs`,  `.vbe` - Shockwave Flash: `.swf` - Perl: `.pl` - Powershell: `.ps1`, `.psd1`, `.psm1` - Scalable vector graphics: `.svg` - Python: `.py` - Linux ELF executables - Email files: MIME RFC 822 `.eml`, Outlook `.msg`. |
| :white_check_mark: | __file_name__ | formData | _string_ | Name of the file. |
| | __comment__ | formData | _string_ | A descriptive comment to identify the file for other users. |
| | __is_confidential__ | formData | _boolean_ | Defines visibility of this file in Falcon MalQuery, either via the API or the Falcon console.  - `true`: File is only shown to users within your customer account - `false`: File can be seen by other CrowdStrike customers   Default: `true`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

PAYLOAD = {
    "file_name": "string",
    "comment": "string",
    "is_confidential": boolean
}

response = falcon.upload_sample(data=PAYLOAD, files=[('file', ('testfile.jpg', open('testfile.jpg','rb').read(), 'image/jpg'))])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

PAYLOAD = {
    "file_name": "string",
    "comment": "string",
    "is_confidential": boolean
}

response = falcon.UploadSampleV2(data=PAYLOAD, files=[('file', ('testfile.jpg', open('testfile.jpg','rb').read(), 'image/jpg'))])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "file_name": "string",
    "comment": "string",
    "is_confidential": boolean
}

response = falcon.command("UploadSampleV2", data=PAYLOAD, files=[('file', ('testfile.jpg', open('testfile.jpg','rb').read(), 'image/jpg'))])
print(response)
```

### DeleteSampleV2
Removes a sample, including file, meta and submissions from the collection

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | The file SHA256. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_sample(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteSampleV2(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteSampleV2", ids=id_list)
print(response)
```

### QuerySampleV1
Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Pass a list of sha256s to check if the exist. It will be returned the list of existing hashes. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.query_sample(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.QuerySampleV1(body=BODY)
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

response = falcon.command("QuerySampleV1", body=BODY)
print(response)
```

