![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Environment Configuration
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.2.11-19F?logo=gitbook&logoColor=white)

The following keywords can be provided to Service Classes and the Uber Class during instantiation to customize behavior to meet your specific environment requirements.

> These keywords may be mixed in any order or combination when creating an instance of the class. You will still need to provide authentication details based upon your selected [authentication method](Authenticating-to-the-API). For most scenarios, none of the keywords listed below are required in order to create an instance of a class.

| Name | Data type | Description |
| :--- | :--- | :--- |
| [`base_url`](#base-url) | String | The CrowdStrike base address target for API operations performed using this class.<BR/><BR/>Defaults to **_https://api.crowdstrike.com_**. |
| [`proxy`](#proxy) | Dictionary | A dictionary containing a list of proxy servers to utilize for making requests to the CrowdStrike API. |
| [`ssl_verify`](#ssl-verify) | Boolean or String | Boolean flag used to specify SSL verification configuration, or a string representing the path to a CA_BUNDLE file or directory with certificates of trusted CAs.<BR/><BR/>When set to _**False**_, API requests will accept any TLS certificate presented, and will ignore hostname mismatches and/or expired certificates.<BR/><BR/>Defaults to _**True**_ |
| [`timeout`](#timeout) | Float or Tuple | Connect / Read or Total timeout for requests made to the CrowdStrike API. |
| [`user_agent`](#user-agent) | String | Custom User-Agent string to use for requests to the API.<BR/><BR/>Recommended format: `vendor-productname/version`. |
| [`renew_window`](#renew-window) | Integer | Amount of buffer time allotted before token expiration where a token is refreshed automatically.<BR/><BR/>Minimum: __120 seconds__<BR/>Maximum: __1,200 seconds__<BR/>Default: __120__ |
| [`ext_headers`](#extended-headers) | String | Extended headers that are prepended to the default headers dictionary for the newly created Service Class.<BR/><BR/>**Service Classes only** |

## Usage examples
Simple examples of these keywords being used to configure an environment.

> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_NOT_** recommend hard coding API credentials or customer identifiers within source code.

### Base URL
The `base_url` keyword allows you to point your requests to the CrowdStrike cloud where your environment resides.
You may specify your base URL by using the address or the short name. Short names are __not__ case-sensitive.
> When not provided, the `base_url` keyword defaults to __https://api.crowdstrike.com__ (US1) when creating an instance of any class using [v0.8.5](https://github.com/CrowdStrike/falconpy/releases/tag/v0.8.5) or below.

#### Cloud region autodiscovery
Starting in [v0.8.6](https://github.com/CrowdStrike/falconpy/releases/tag/v0.8.6), developers using the `US1`, `US2` or `EU1` regions no
longer need to specify their `base_url` as this value is auto-discovered as part of the authentication process. 

> Please note: _`USGOV1` users will still need to provide this value_.

| Short name | Base URL | Auto discovery support? |
| :--- | :--- | :--: |
| US1 | https://api.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| US2 | https://api.us-2.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| EU1 | https://api.eu-1.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| USGOV1 | https://api.laggar.gcw.crowdstrike.com | ![No](https://img.shields.io/badge/No-red?logo=nutanix&logoColor=black&style=for-the-badge) |

> You may provide your base URL with or without the `https://` protocol specification.

#### Service Class examples
Specifying EU1 using the full Base URL.
```python
from falconpy import Recon

falcon = Recon(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET,
               base_url="https://api.eu-1.crowdstrike.com"
               )

response = falcon.query_rules(limit=100, q="search-string")
print(response)
```

Specifying US2 using the short name.
```python
from falconpy import Recon

falcon = Recon(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET,
               base_url="us2"
               )

response = falcon.query_rules(limit=100, q="search-string")
print(response)
```


#### Uber Class examples
Specifying EU1 using the full Base URL.
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    base_url="https://api.eu-1.crowdstrike.com"
                    )
PARAMS = {
    "limit": 100,
    "q": "search-string"
}

result = falcon.command("QueryRulesV1", parameters=PARAMS)
print(result)
```

Specifying US2 using the short name.
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    base_url="us2"
                    )

# This example also demonstrates Parameter Abstraction within the Uber Class (v0.8.0+)
result = falcon.command("QueryRulesV1", limit=100, q="search-string")
print(result)
```

### Proxy
For scenarios where you wish to route API request traffic through a proxy, or list of proxies, the `proxy` keyword may be utilized.

#### Service Class example
```python
from falconpy import Detects

falcon = Detects(client_id=CLIENT_ID,
                 client_secret=CLIENT_SECRET,
                 proxy={"http": "http://myproxy:8888",
                        "https": "https://myotherproxy:8080"
                        }
                 )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.query_detects()
print(result)
```

#### Uber Class example
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    proxy={"http": "http://myproxy:8888",
                           "https": "https://myotherproxy:8080"
                           }
                    )

result = falcon.command("QueryDetects")
print(result)
```

### SSL Verify
For environments where SSL verification cannot be performed at the application layer, you may disable SSL verification when creating your instance of the class using the `ssl_verify` keyword.

> When not specifically disabled, SSL Verification defaults to __True__ when creating an instance of any class.

#### Service Class example
```python
from falconpy import Hosts

falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET,
               ssl_verify=False
               )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.query_devices_by_filter()
print(result)
```

#### Uber Class example
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    ssl_verify=False
                    )

result = falcon.command("QueryDevicesByFilter")
print(result)
```

##### Setting the path to a CA_BUNDLE file

###### Service Class example
```python
from falconpy import Hosts

falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET,
               ssl_verify="/path/to/CA_BUNDLE"
               )
```

###### Uber Class example
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    ssl_verify="/path/to/CA_BUNDLE"
                    )
```

### Timeout
The `timeout` keyword can be used to specify timeouts for connect and read, or the entire operation.

#### Service Class examples
Specifying a global timeout for the entire operation.

```python
# Times out after thirty seconds for the entire operation
from falconpy import CloudConnectAWS

falcon = CloudConnectAWS(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET,
                         timeout=30
                         )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.query_aws_accounts()
print(result)
```

Specifying individual timeouts for connect and read operations.

```python
# Times out after 3 seconds for connect and 27 seconds for read
from falconpy import CloudConnectAWS

falcon = CloudConnectAWS(client_id=CLIENT_ID,
                   client_secret=CLIENT_SECRET
                   timeout=(3.05,26.95)
                   )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.QueryAWSAccounts()
print(result)
```

#### Uber Class examples
Specifying a global timeout for the entire operation.

```python
# Times out after thirty seconds for the entire operation
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    timeout=30
                    )

result = falcon.command("QueryAWSAccounts")
print(result)
```

Specifying individual timeouts for connect and read operations.

```python
# Times out after 3 seconds for connect and 27 seconds for read
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    timeout=(3.05,26.95)
                    )

result = falcon.command("QueryAWSAccounts")
print(result)
```

### User-Agent
Using the `user_agent` keyword, a custom string may be specified for the User-Agent HTTP request header.
This allows developers to properly identify their integrations as per CrowdStrike documented best practice.

#### Service Class example
```python
from falconpy import CloudConnectAWS

falcon = CloudConnectAWS(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET,
                         user_agent="company-productname/1.0"
                         )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.query_aws_accounts()
print(result)
```

#### Uber Class example
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    user_agent="company-productname/1.0"
                    )

result = falcon.command("QueryAWSAccounts")
print(result)
```

### Renew Window
The token renewal window is designed to allow developers to specify the amount of time to use for a buffer between token expiration and automatic token renewal.
This value is represented by an integer and expressed in seconds. The minimum allowed value is __120__ and the maximum allowed value is __1200__ with __120__ being the default.

#### Service Class example
```python
from falconpy import CloudConnectAWS

falcon = CloudConnectAWS(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET,
                         renew_window=180
                         )

# You can use PEP8 or Operation ID syntax for this call
result = falcon.query_aws_accounts()
print(result)
```

#### Uber Class example
```python
from falconpy import APIHarness

falcon = APIHarness(client_id=CLIENT_ID,
                    client_secret=CLIENT_SECRET,
                    renew_window=300
                    )

result = falcon.command("QueryAWSAccounts")
print(result)
```

### Extended Headers
You can provided additional headers that will be included in all requests made to the API by providing the `ext_headers` keyword. Values should be provided to the Service Class constructor as a dictionary.

> This keyword is not supported in the Uber Class as the Uber Class already supports providing custom headers using the `headers` keyword within the [`command`](Basic-Uber-Class-usage.html#the-command-method) method.

```python
from falconpy import Hosts

falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET,
               ext_headers={"X-SOME-HEADER", "Value"}
               )

result = falcon.query_devices_by_filter_scroll()
print(result)
```