![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Consuming responses from the CrowdStrike API

![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) ![Page Updated](https://img.shields.io/badge/Page_Updated-0.8.10-19F?logo=gitbook&logoColor=white)

## Response types
The responses received from the CrowdStrike Falcon API will be in either `binary` or `JSON` format, with the bulk of these responses being JSON. All requests to the API resulting in an error will produce a JSON formatted response.

- [Binary Responses](#binary-responses)
- [JSON Responses](#json-responses)

### Binary responses
Binary responses are files that have been requested by the operation performed, and can have varying file formats. These return payloads are intended to be saved locally as part of your handling of the result.

#### Example

```python
from falconpy import SampleUploads

falcon = SampleUploads(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

# File unique identifier
file_sha = "50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c"

# Name of the file we are saving our result to. The extension should
# be aligned to match the requested file format. (This particular
# API operation example returns the result in ZIP format.)
save_file = "api_response.zip"

# We use the 'password_protected' keyword to inform the API we want
# the result bundled in a zip archive with a password applied.
response = falcon.get_sample(password_protected=True, ids=file_sha)

# We can then write the response we've received from the API to a file.
with open(save_file, 'wb') as save_file:
    save_file.write(response)
```

### JSON responses
The bulk of the responses from the CrowdStrike Falcon API are in JSON format and have a standardized structure across all API service collections.

```json
{
    "status_code": integer,
    "headers": {
        "Content-Encoding": "string",
        "Content-Length": "integer string",
        "Content-Type": "application/json",
        "Date": "GMT timestamp",
        "X-Cs-Region": "string",
        "X-Ratelimit-Limit": "integer string",          
        "X-Ratelimit-Remaining": "integer string"
    },
    "body": {
        "meta": {
            "query_time": float,
            "pagination": {
                "offset": integer,
                "limit": integer,
                "total": integer
            },
            "powered_by": "string",
            "trace_id": "1c142b37-fa3f-4e04-9042-12345678e8d3"
        },
        "errors": [],
        "resources": [
            Results will be returned here either as a list of strings,
            a list of integers, or a list of JSON dictionaries
        ]
    }
}
```

#### Key elements found within an API response
API responses are segregated into 3 main branches.

| Branch name | Description |
| :--- | :--- |
| `status_code` | This will contain the resulting HTTP status code received from the API in integer format. These results follow standard HTTP status code syntax.<BR/><ul><li>`200` - `299` - Successes</li><li>`400` - `499` - Failures</li><li>`500` - `599` - Server errors</li></ul> |
| `headers` | The header branch contains details regarding the returned payload. This will include content details, the time of the request, the CrowdStrike cloud returning the response, and the overall remaining requests available within your current rate limit. |
| `body`| This branch contains the primary result for the response. The body branch has three sub-branches.<BR/><ul><li>`meta` - Additional metadata regarding the request. This will include overall query time, pagination details and the `trace_id`.</li><li>`errors` - Errors received from the API will be found in this branch and will vary based upon the type of error generated. The errors branch is always a list, with individual errors returned as objects within the list. Each error object will contain a single `code` and `message` value.</li><li>`resources` - The resources branch is always a list, and contains the successful results received from the API. These results may be a list of strings, a list of integers, or a list of dictionaries depending upon the API and the operation performed.</li></ul> |

##### Example
In this example we will interact with the Hosts API to create a list of IDs. For example purposes, we're going to drop the limit down and build our list using multiple requests to the API.

```python
# Maximum number of rows to return. Different
# operations support different limit maximums.
max_rows = 100
# Set our total to one so our loop begins
total = 1
# Start with the first record
offset = 0
# List to hold all of the IDs returned by our example
all_ids = []
# Start our loop
while offset < total:
    # We use the same integer we use to control our loop for our offset.
    response = falcon.query_devices_by_filter(sort="hostname|asc",
                                              limit=max_rows,
                                              offset=offset
                                              )
    if response["status_code"] == 200:
        # Retrieve our body branch
        result = response["body"]
        # Retrieve the value of the offset.
        offset_value = result["meta"]["pagination"]["offset"]
        # Set the value of offset to be the offset returned.
        offset = offset_value
        # This will be the same every time, overrides our initial value of 1.
        total = result["meta"]["pagination"]["total"]
        # Retrieve the list of IDs returned.
        id_list = result["resources"]
        # Append this list to our running list of all IDs.
        # In a normal program, processing would occur here.
        all_ids.extend(id_list)
    else:
        # API error has occurred
        for error_result in response["body"]["errors"]:
            print(error_result["message"])
# We're done, show our entire list.
print(all_ids)
```