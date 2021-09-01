![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)

# Payload Handling
There are multiple types of payloads that are consumed by CrowdStrike API endpoints.
+ [Body](#Body-payloads)
+ [Query string](#Query-string-payloads)
    - [Parameter Abstraction](#Parameter-Abstraction)
+ [Form data](#Form-data-payloads)
+ [File data](#File-data-payloads)
    - [Raw file data](#Raw-file-data)
    - [File arrays](#File-arrays)
* [Headers](#Customizing-headers)

## Body payloads
Body payloads are typically used for __PATCH__, __POST__, __PUT__ and __UPDATE__ operations, but this is not a hard restriction. They are either JSON formatted or binary depending on the endpoint.

Body payloads are specified using the `body` keyword.

#### Example
```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "device_id": "123a4bc567de890f123a4b56cde"
}

response = falcon.init_session(body=BODY)
print(response)
```

## Query string payloads
Query string payloads are typically used for __GET__ or __DELETE__ operations, but this is not a hard restriction. Query string payloads are typically JSON formatted.

Query string payloads can be specified individually as keywords (Parameter Abstraction), or as a singular JSON dictionary using the `parameters` keyword.

#### Example
```python
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )
PARAMS = {
    "limit": 100
}
# Query string provided as a dictionary
response = falcon.query_exclusions(parameters=PARAMS)
print(response)
```

### Parameter Abstraction
The Parameter Abstraction feature was released in [version 0.5.4](../releases/tag/v0.5.4). This functionality allows developers to specify query string parameters as keywords as opposed to crafting a JSON dictionary and then providing this newly created dictionary as the `parameters` keyword value.

#### Example
```python
from falconpy.sensor_visibility_exclusions import SensorVisibilityExclusions

falcon = SensorVisibilityExclusions(client_id="API_CLIENT_ID_HERE",
                                    client_secret="API_CLIENT_SECRET_HERE"
                                    )

# Query string provided using parameter abstraction
response = falcon.query_exclusions(limit=100)
print(response)
```


> **NOTE!** The Uber Class does not currently support Parameter Abstraction. Query string payloads must be specified to the Uber Class using the `parameters` keyword.

#### Example
```python
# Uber class example
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )
PARAMS = {
    "limit": 100
}
# Query string must be provided as a dictionary
response = falcon.command("querySensorVisibilityExclusionsV1", parameters=PARAMS)
print(response)
```

## Form data payloads
Form data payloads are typically used for __PATCH__, __POST__ or __PUT__ requests, but this may not always be the case. They are frequently JSON formatted, but may contain (or be completely comprised) of binary data.

Form data payloads can be specified using the `data` keyword.

#### Example
```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "Just a test file",
    "name": "testfile.txt",
    "comments_for_audit_log": "Testing"
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.create_put_files(data=PAYLOAD, files=file_upload)
print(response)

```

## File data payloads
There are two types of file data payloads, raw file data and file arrays.

### Raw file data
Raw file data payloads are typically used for __PATCH__, __POST__ or __PUT__ operations and contain binary data.

Raw file data payloads can be specified using the `file_data` keyword.

#### Example
```python
from falconpy.sample_uploads import SampleUploads

falcon = SampleUploads(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

FILENAME = 'test_file.ext'
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.upload_sample(file_data=PAYLOAD,
                                file_name="string",
                                comment='string',
                                is_confidential=boolean
                                )
print(response)


```

### File arrays
File array payloads are typically used for __PATCH__, __POST__ or __PUT__ operations. They contain a list of tuples that provide file information as well as the binary file data.

File array payloads can be specified using the `files` keyword.

#### Example
```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.create_scripts(data=PAYLOAD, files=file_upload)
print(response)


```

## Customizing headers
Custom headers can be used with any endpoint and any HTTP method. Most operations do not require custom header payloads, as a default header dictionary is maintained for every operation. Typically custom headers are used to specify content type, but can be used for other payload delivery purposes.

#### Example
```python
from falconpy.falconx_sandbox import FalconXSandbox

falcon = FalconXSandbox(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

HEADERS = {
    "Accept-Encoding": "gzip"
}

save_file = "downloaded.gz"

response = falcon.get_artifacts(id="123456", name="testfile.gz", headers=HEADERS)
open(save_file, 'wb').write(response)
```