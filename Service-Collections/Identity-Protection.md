![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Identity Protection service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[api_preempt_proxy_post_graphql](#api_preempt_proxy_post_graphql)__</td></tr><tr><td>PEP 8</td><td>[graphql](#api_preempt_proxy_post_graphql)</td></tr></table> | Identity Protection GraphQL API. Allows to retrieve entities, timeline activities, identity-based incidents and security assessment. Allows to perform actions on entities and identity-based incidents. |


### api_preempt_proxy_post_graphql
Identity Protection GraphQL API. Allows to retrieve entities, timeline activities, identity-based incidents and security assessment. Allows to perform actions on entities and identity-based incidents.

#### PEP8 method name
*graphql*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __Authorization__ | header | _string_ | Authorization Header |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.identity_protection import IdentityProtection

falcon = IdentityProtection(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

HEADERS = {
    "Authorization": "string"
}

response = falcon.graphql(headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.identity_protection import IdentityProtection

falcon = IdentityProtection(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

HEADERS = {
    "Authorization": "string"
}

response = falcon.api_preempt_proxy_post_graphql(headers=HEADERS)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

HEADERS = {
    "Authorization": "string"
}

response = falcon.command("api_preempt_proxy_post_graphql", headers=HEADERS)
print(response)

```

