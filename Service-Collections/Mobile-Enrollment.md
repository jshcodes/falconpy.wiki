![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Mobile Enrollment service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) ![Page Updated](https://img.shields.io/badge/Page_Updated-1.1.6-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[RequestDeviceEnrollmentV3](#requestdeviceenrollmentv1)__</td></tr><tr><td>PEP 8</td><td>[device_enroll](#requestdeviceenrollmentv1)</td></tr></table> | Gets the registry credentials |


### RequestDeviceEnrollmentV3
Trigger on-boarding process for a mobile device.

#### PEP8 method name
*device_enroll*

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __action_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="100"> | query | _string_ | Action to perform.<BR/>Allowed values: `enroll`, `re-enroll`. |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format, not required when using other keywords. |
| __email_addresses__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="100"> | body | _string_ or _list of strings_ | User IDs to apply actions to. Supports comma-delimited strings. Must be provided as a keyword or as part of the `body` payload. |
| __expires_at__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="100"> | body | _string_ | Expiration date for the enrollment. UTC date format. |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="100"> | query | _string_ | [FQL formatted](Usage/Falcon-Query-Language) filter. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query parameters payload in JSON format, not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MobileEnrollment

falcon = MobileEnrollment(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

emails = "address@somewhere.com,address2@somewhere.com"

response = falcon.device_enroll(action_name="string",
                                email_addresses=emails,
                                expires_at="string",
                                filter="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MobileEnrollment

falcon = MobileEnrollment(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

emails = "address@somewhere.com,address2@somewhere.com"

response = falcon.RequestDeviceEnrollmentV3(action_name="string",
                                            email_addresses=emails,
                                            expires_at="string",
                                            filter="string"
                                            )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

emails = ["address@somewhere.com", "address2@somewhere.com"]

BODY = {
    "email_address": emails,
    "expires_at": "string"
}
response = falcon.command("RequestDeviceEnrollmentV3",
                          action_name="string",
                          filter="string",
                          body=BODY
                          )
print(response)

```

