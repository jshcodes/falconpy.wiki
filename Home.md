![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)

![PyPI - Downloads](https://img.shields.io/pypi/dm/crowdstrike-falconpy)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)

# Welcome to the FalconPy SDK Wiki 
This wiki is focused on documenting the FalconPy SDK for the CrowdStrike Falcon OAuth2 API.

## What is the FalconPy SDK for?
The FalconPy SDK contains a collection of Python classes that abstract CrowdStrike Falcon OAuth2 API interaction, 
removing duplicative code and allowing developers to focus on just the logic of their solution requirements. 

## SDK Contents
This SDK provides two distinct methods for interacting with the CrowdStrike Falcon OAuth2 API.
+ Service classes, representing a single service collection, with methods defined for every available operation.
+ The Uber class, which provides a single harness for interacting with the entire API, covering every available operation within every service collection.

> Examples for interacting with service classes are shown when available. Uber class examples are shown for all operations.

### Service collections with available service classes
There are currently 24 service classes defined that provide an interface to individual service collections within the CrowdStrike Falcon OAuth2 API. 

> There are 10 additional service classes planned that will cover remaining available service collections. 
> Customers needing to access service collections that are not covered by one of the existing service classes 
> may make use of the Uber class in order to access these service collections.

| Service Collection | Purpose |
| :--- | :--- |
| [cloud_connect_aws](cloud-connect-aws) | Falcon Discover for Cloud and Containers - Amazon Web Services |
| [cspm_registration](cspm-registration) | CrowdStrike Falcon Horizon API |
| [custom_ioa](custom-ioa) | CrowdStrike Custom Indicators of Attack API |
| [detects](detects) | CrowdStrike Detections API |
| [device_control_policies](device-control-policies) | CrowdStrike Device Control API |
| [event_streams](event-streams) | CrowdStrike Event Streams API |
| [falconx_sandbox](falconx-sandbox) | CrowdStrike Falcon Sandbox API |
| [firewall_management](firewall-management) | CrowdStrike Firewall Management API |
| [firewall_policies](firewall-policies) | CrowdStrike Firewall Policy Management API |
| [host_group](host-group) | CrowdStrike Host Groups API |
| [hosts](hosts) | CrowdStrike Hosts API |
| [incidents](incidents) | CrowdStrike Incidents and Detection Monitoring API |
| [intel](intel) | CrowdStrike Threat Intel API |
| [iocs](iocs) | CrowdStrike Custom Indicators of Compromise API |
| [oauth2](oauth2) | CrowdStrike OAuth2 Token API |
| [prevention_policy](prevention-policies) | CrowdStrike Prevention Policy API |
| [quick_scan](quick-scan) | CrowdStrike Quick Scan API |
| [real_time_response_admin](real-time-response-admin) | CrowdStrike Real Time Response (RTR) Administration API |
| [real_time_response](real-time-response) | CrowdStrike Real Time Response (RTR) API |
| [sample_uploads](sample-uploads) | CrowdStrike Sample Uploads API |
| [sensor_download](sensor-download) | CrowdStrike Sensor Download API |
| [sensor_update_policy](sensor-update-policy) | CrowdStrike Sensor Policy Management API |
| [spotlight_vulnerabilities](spotlight-vulnerabilities) | CrowdStrike Spotlight API |
| [user_management](user-management) | CrowdStrike User and Roles API |

### Service collections only available via the Uber class
| Service Collection | Purpose |
| :--- | :--- |
| [d4c_registration](d4c-registration) | Falcon Discover for Cloud and Containers - Azure / GCP |
| [installation_tokens](installation-tokens) | CrowdStrike Installation Token API |
| [falcon_complete_dashboard](falcon-complete-dashboard) | CrowdStrike Falcon Complete Dashboard API |
| [MSSP](mssp) | CrowdStrike Falcon Flight Control API |
| [falcon_overwatch_dashboard](overwatch-dashboard) | CrowdStrike Falcon Overwatch Dashboard API |
| [malquery](malquery) | CrowdStrike Malquery API |
| [ioa_exclusions](ioa-exclusions) | CrowdStrike Indicators of Attack Exclusions API |
| [ml_exclusions](ml-exclusions) | CrowdStrike ML Exclusions API |
| [sensor_visibility_exclusions](sensor-visibility-exclusions) | CrowdStrike Sensor Visibility Exclusions API |
| [zero_trust_assessment](zero-trust-assessment) | CrowdStrike Zero Trust Assessment API |


## Installation
![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)
![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Implementation](https://img.shields.io/pypi/implementation/crowdstrike-falconpy)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy)

More details regarding installation can be found at [Installation, Upgrading and Removal](Installation-Upgrades-and-Removal).

## Basic usage
The following two examples show interaction with the Cloud Connect AWS service collection using the service class and the uber class.
Additional examples can be found in the service collection wiki pages.

### Service class example
In order to make use of a service class, you will first need to create an instance of the OAuth2 class in order to generate a token.
```python
from falconpy import oauth2 as FalconAuth
authorization = FalconAuth.OAuth2(creds={
        'client_id': falcon_client_id,
        'client_secret': falcon_client_secret
    }
)
try:
    token = authorization.token()["body"]["access_token"]
except:
    token = False
```

Once retrieved, the token is leveraged in subsequent requests to different API services. 
> This examples leverages the Cloud Connect AWS service class to interact with the CrowdStrike 
> Falcon OAuth2 API regarding Amazon Web Service deployments.

```python
from falconpy import cloud_connect_aws as FalconAWS
falcon = FalconAWS.Cloud_Connect_AWS(access_token=token)
account_list = falcon.QueryAWSAccounts(parameters={ "limit" : "100" })
print(account_list)
authorization.revoke(token=token)
```

#### Example result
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

### Uber class example
The Uber class farther abstracts token administration allowing the developer to skip this step entirely if desired.
> You will not authenticate until your first request to the API is made. If you check your authentication status,
your token or your token_expiration before doing so, the results will be __False__.

```python
from falconpy import api_complete as FalconSDK
falcon = FalconSDK.APIHarness(creds={
        'client_id': falcon_client_id,
        'client_secret': falcon_client_secret
    }
)
account_list = falcon.command(action="QueryAWSAccounts", parameters={ "limit" : "100" })
print(account_list)
falcon.deauthenticate()
```

#### Example result
```json
{
    "status_code": 200,
    "headers": {
        "Content-Encoding": "gzip",
        "Content-Length": "699",
        "Content-Type": "application/json",
        "Date": "Thu, 12 Nov 2020 22:34:47 GMT",
        "X-Cs-Region": "us-1",
        "X-Ratelimit-Limit": "6000",
        "X-Ratelimit-Remaining": "5954"
    },
    "body": {
        "meta": {
            "query_time": 0.0030413,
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
                        "last_checked": "2020-11-12T22:34:00Z"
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
                        "last_checked": "2020-11-12T22:34:00Z",
                        "reason": "Assume role failed. IAM role arn and/or external is invalid."
                    }
                }
            }
        ]
    }
}
```

Authorization status and the token are still available via the Uber class as constants.
```python
from falconpy import api_complete as FalconSDK
falcon = FalconSDK.APIHarness(creds={
        'client_id': falcon_client_id,
        'client_secret': falcon_client_secret
    }
)
falcon.authenticate()
if falcon.authenticated:
    print(falcon.token)
```

#### Example result
```bash
$ eyJhbGciOiJSUzI1NiIsImtpZCI6InB1YmxpYzph...really long token string
```

## CrowdStrike FalconPy is completely _free_
![PyPI - License](https://img.shields.io/pypi/l/crowdstrike-falconpy)

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <https://unlicense.org>

