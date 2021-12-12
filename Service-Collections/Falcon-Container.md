![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Falcon Container service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) ![Page Updated](https://img.shields.io/badge/Page_Updated-0.8.0-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetCredentials](#getcredentials)__</td></tr><tr><td>PEP 8</td><td>[get_credentials](#getcredentials)</td></tr></table> | Gets the registry credentials |


### GetCredentials
Gets the registry credentials

#### PEP8 method name
*get_credentials*

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconContainer

falcon = FalconContainer(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_credentials()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconContainer

falcon = FalconContainer(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetCredentials()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCredentials")
print(response)

```

