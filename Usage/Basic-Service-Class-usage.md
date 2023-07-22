![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using Service Classes

![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.3.0-19F?logo=gitbook&logoColor=white)

A _Service Class_ provides a one-to-one interface to a single CrowdStrike API [service collection](Terminology#service-collection) with methods defined for every operation that exists within that [service collection](Terminology#service-collection).

+ [Import and Authentication](#import-and-authentication)
+ [Performing a request](#performing-a-request)
+ [API responses](#api-responses)
+ [Service Class architecture](#service-class-architecture)

## Import and Authentication
To make use of a [Service Class](Terminology#service-class) to communicate with a specific CrowdStrike API [service collection](Terminology#service-collection), you will need to construct an [instance](Terminology#instance) of it. This involves importing the class, and then providing API credentials and additional [configuration options](Environment-Configuration) for your environment.

Service Classes support multiple methods of authentication depending on the needs of your solution.

+ [Direct Authentication](#direct-authentication)
+ [Credential Authentication](#credential-authentication)
+ [Object Authentcation](#object-authentication)
+ [Environment Authentication](#environment-authentication)
+ [Legacy Authentication](#legacy-authentication)

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials.
> Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_NOT_** recommend hard coding API credentials or customer identifiers within source code.

### Direct Authentication
Direct Authentication allows you to pass your credentials directly to the class as keywords when you create it.

```python
from falconpy import Hosts

hosts = Hosts(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)
```

For more detail, please review the full [Direct Authentication](Authenticating-to-the-API#direct-authentication) documentation.

### Credential Authentication
Credential Authentication allows you to pass your credentials as a dictionary directly to the Service Class when you create it.

```python
from falconpy import Hosts

hosts = Hosts(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})
```

For more detail, please review the full [Credential Authentication](Authenticating-to-the-API#credential-authentication) documentation.

### Object Authentication
Object Authentication allows you to create an instance of the OAuth2 Service Class, authenticate, and then use
this object to interact with other API service collections. Either [Direct Authentication](#direct-authentication) or [Credential Authentication](#credential-authentication) may be used to create the instance of the OAuth2 Service Class (`auth_object`).

#### Object Authentication using keywords

```python
from falconpy import Hosts, OAuth2

auth = OAuth2(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)

hosts = Hosts(auth_object=auth)
```

For more detail, please review the full [Object Authentication](Authenticating-to-the-API#object-authentication) documentation.

#### Object Authentication using a credential dictionary

```python
from falconpy import Detects, Hosts

hosts = Hosts(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})
# We do not need to use an instance of the OAuth2 Service Class for Object Authentication.
# Any Service Class can share it's auth_object with another.
detects = Detects(auth_object=hosts)
```

### Environment Authentication
Environment Authentication enables the storage of credentials within the running environment. When present, these credentials
are leveraged to authentication to the CrowdStrike API if no other credentials are provided. These variables are named `FALCON_CLIENT_ID` and `FALCON_CLIENT_SECRET`.

```python
from falconpy import Detects

detects = Detects()

print(detects.query_detects())
```

### Legacy Authentication
In order to make use of legacy authentication, you will first need to create an instance of the [`OAuth2`](/Service-Collections/OAuth2) [derivative class](Extensibility) in order to generate a token. You may use [Direct Authentication](#direct-authentication), [Credential Authentication](#credential-authentication) or [Environment Authentication](#environment-authentication) when you create an instance of this class.

```python
from falconpy import OAuth2
from falconpy import Hosts

authorization = OAuth2(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})

try:
    token = authorization.token()["body"]["access_token"]
    falcon = Hosts(access_token=token)
except:
    token = False
    # Failure handling here
```

For more detail, please review the full [Legacy Authentication](Authenticating-to-the-API#legacy-authentication) documentation.

## Performing a request
Once you have provided your API credentials (and any necessary [customization options](Environment-Configuration)) you are ready to interact with different API service collections. Each Service Class has a method defined for every [Operation](All-Operations) within the [API service collection](Operations-by-Collection). You may leverage either [PEP8](Terminology#PEP8) or [Operation ID](Operations-Overview#Operation-Ids) syntax to perform the operations. Depending on the requirements of the selected operation, different [payloads](Payload-Handling) will also need to be specified at the time of the request. More detail regarding the requirements of specific API operations and their payloads are provided in the wiki page for the related API service collection.

> This examples leverages the Cloud Connect AWS service class to interact with the CrowdStrike OAuth2 API regarding Amazon Web Service deployments.

```python
from falconpy import CloudConnectAWS

falcon = CloudConnectAWS(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

# You can use PEP8 or Operation ID syntax for this call
account_list = falcon.query_aws_accounts(limit=100)
# Show our results
print(account_list)
```

## API responses
Most API response results will be in the form of a JSON formatted dictionary. 

> Review the Content-Type section within the operation details of the related service collection wiki page to identify operations that produce results that are binary and will require being saved to a file.

```json
{
    "status_code": 200,
    "headers": {
        "Content-Encoding": "gzip",
        "Content-Length": "699",
        "Content-Type": "application/json",
        "Date": "Thu, 12 Nov 2020 20:18:29 GMT",
        "X-Cs-Region": "us-1",
        "X-Ratelimit-Limit": "6000",
        "X-Ratelimit-Remaining": "5987"
    },
    "body": {
        "meta": {
            "query_time": 0.003052599,
            "pagination": {
                "offset": 3,
                "limit": 100,
                "total": 3
            },
            "powered_by": "cloud-connect-manager",
            "trace_id": "7c182b49-fe3c-4704-9042-12345678e8d3"
        },
        "errors": [],
        "resources": [
            {
                "cid": "123456-redacted-cid",
                "id": "987654321098",
                "iam_role_arn": "arn:aws:iam::987654321098:role/FalconDiscover",
                "external_id": "IwXe54tosfaSDfsE32dS",
                "policy_version": "1",
                "cloudtrail_bucket_owner_id": "987654321098",
                "cloudtrail_bucket_region": "eu-west-1",
                "created_timestamp": "2020-11-12T20:18:28Z",
                "last_modified_timestamp": "2020-11-12T20:18:28Z",
                "last_scanned_timestamp": "2020-11-12T20:18:28Z",
                "provisioning_state": "registered"
            },
            {
                "cid": "123456-redacted-cid",
                "id": "2109876543210",
                "iam_role_arn": "arn:aws:iam::2109876543210:role/CrowdStrikeFalcon",
                "external_id": "AnotherExternalID",
                "policy_version": "1",
                "cloudtrail_bucket_owner_id": "2109876543210",
                "cloudtrail_bucket_region": "eu-west-1",
                "created_timestamp": "2020-10-08T12:44:49Z",
                "last_modified_timestamp": "2020-10-08T12:44:49Z",
                "last_scanned_timestamp": "2020-11-01T00:14:13Z",
                "provisioning_state": "registered",
                "access_health": {
                    "api": {
                        "valid": true,
                        "last_checked": "2020-11-12T20:18:00Z"
                    }
                }
            },
            {
                "cid": "123456-redacted-cid",
                "id": "0123456789012",
                "iam_role_arn": "arn:aws:iam::0123456789012:role/FalconDiscover",
                "external_id": "CrossAccountExternalID",
                "policy_version": "1",
                "cloudtrail_bucket_owner_id": "0123456789012",
                "cloudtrail_bucket_region": "us-east-1",
                "created_timestamp": "2020-08-12T12:43:16Z",
                "last_modified_timestamp": "2020-10-07T09:44:00Z",
                "last_scanned_timestamp": "2020-11-01T00:13:12Z",
                "provisioning_state": "registered",
                "access_health": {
                    "api": {
                        "valid": false,
                        "last_checked": "2020-11-12T20:18:00Z",
                        "reason": "Assume role failed. IAM role arn and/or external is invalid."
                    }
                }
            }
        ]
    }
}
```

## Service Class architecture
Upon creation, Service Classes authenticate the attached [`auth_object`](Extensibility#falconinterface) using the specified authentication mechanism. The following default functionality is available in all regular Service Classes.

> [OAuth2](/Service-Collections/OAuth2) is a derivative of the [`FalconInterface`](Extensibility#falconinterface) class, hence it is considered an `auth_object` and does not function like regular Service Classes.

### Attributes
The following attributes are available in all regular Service Classes regardless of [service collection](Terminology#service-collection).

| Name | Purpose | Data type |
| :-- | :-- | :-: |
| `auth_object` | The attached [`FalconInterface`](#falconinterface) object used for authentication and maintaining state. | <img src="https://img.shields.io/badge/-FalconInterface-darkred" width="170px" alt="FalconInterface"> |
| `validate_payloads` | Flag indicating if payload contents sent to the API should be validated before being sent. This functionality is only implemented in a limited number of Service Classes at this time. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |


### Methods
The following methods are available in all Service Classes regardless of [service collection](Terminology#service-collection).
Service Classes will also have methods available specific to the [service collection](/Operations/Operations-by-Collection) they represent.
Documentation regarding specific API operations can be found in the related service collection documentation page.

| Name | Purpose | Returns |
| :-- | :-- | :-- |
| `authenticated` | Method handler that returns the current authentication state. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |
| `login` | Performs a request for a bearer token and updates the authentication objects current state. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `logout` | Revokes the current API bearer token and updates the objects current state. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `token_expired` | Method handler that returns the current token expiration status. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |

### Properties
The following properties are available in all regular Service Classes regardless of [service collection](Terminology#service-collection).

| Name | Purpose | Mutable? |
| :-- | :-- | :-: |
| `base_url` | The [base URL](Environment-Configuration#base-url) address for the target CrowdStrike API. This can be the shortname, or the full address. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `ssl_verify` | The SSL verification setting (boolean or certificate location). | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `log` | The logger object for this object. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![No](https://img.shields.io/badge/-No-red) |
| `headers` | The headers that are sent for all API requests performed. This includes authentication headers that are requested from the attached [`auth_object`](Extensibility#falconinterface) and any custom headers provided when the object is created via the `ext_headers` keyword argument provide upon construction. | ![No](https://img.shields.io/badge/-No-red) |
| `timeout` | Amount of time before considering a connection as __timed out__. When specififying a float for this value, the timeout is used for the entire request. When specified as a tuple this is used for `read` and `connect`. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `token` | The current token value as a string | ![No](https://img.shields.io/badge/-No-red) |
| `token_status` | The returned status code when the token was generated for this Service Class. For successful authentication scenarios, this value will be `201`. | ![No](https://img.shields.io/badge/-No-red) |
| `token_fail_reason` | API authentication failure reason. This property is only populated upon token generation failure. | ![No](https://img.shields.io/badge/-No-red) |
| `refreshable` | Boolean flag indicating if the current bearer token can be automatically refreshed. | ![No](https://img.shields.io/badge/-No-red) |
| `debug` | Boolean flag indicating if the current object has debug mode enabled. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute.| ![No](https://img.shields.io/badge/-No-red) |
| `proxy` | Proxy dictionary that is leveraged to perform API requests from this object. This property can be set to a unique value per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `renew_window` | The amount of time in seconds before the token expires and the token is automatically refreshed. This property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. Changing this value will impact all classes that leverage this same authentication object. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `token_renew_window`<BR /><BR />![DEPRECATED](https://img.shields.io/badge/_DEPRECATED-red) | This property recreates the functionality of a legacy Service Class attribute and is deprecated. Developers should make use of the `renew_window` property to make changes to the token renewal window. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `user_agent` | The `User-Agent` string that is sent as part of the headers for all API requests performed. This property can be set to a unique value per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `debug_record_count` | The maximum number of records per API call performed to be logged in debug logs. This property can be set to a unique value per Service Class regardless of the setting speficied in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specificially set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `sanitize_log` | Boolean flag indicating if `client_id`, `client_secret`, `member_cid` and bearer token values should be sanitized from debug logs. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `pythonic` | Boolean flag indicating if results returned from the API should be provided as a JSON dictionary or a pythonic object. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![No](https://img.shields.io/badge/-No-red) |