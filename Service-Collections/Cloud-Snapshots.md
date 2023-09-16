![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Cloud Snapshots service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page%20Updated-1.3.2-19F?logo=gitbook&logoColor=white)


## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetCredentialsMixin0](#getcredentialsmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_credentials](#getcredentialsmixin0)</td></tr></table> | Gets the registry credentials. |
| <table><tr><td colspan='2'>__[CreateInventory](#createinventory)__</td></tr><tr><td>PEP 8</td><td>[create_inventory](#createinventory)</td></tr></table> | Create inventory from data received from snapshot. |
| <table><tr><td colspan='2'>__[RegisterCspmSnapshotAccount](#registercspmsnapshotaccount)__</td></tr><tr><td>PEP 8</td><td>[register_account](#registercspmsnapshotaccount)</td></tr></table> | Register a cloud account for snapshot scanning. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.

### GetCredentialsMixin0
Gets the registry credentials

#### PEP8 method name
*get_credentials*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/snapshots/entities/image-registry-credentials/v1` |

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconContainer

# Do not hardcode API credentials!
falcon = FalconContainer(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.get_credentials()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconContainer

# Do not hardcode API credentials!
falcon = FalconContainer(client_id=CLIENT_ID,
                         client_secret=CLIENT_SECRET
                         )

response = falcon.GetCredentialsMixin0()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("GetCredentialsMixin0")
print(response)

```

### CreateInventory
Create inventory from data received from a snapshot.

#### PEP8 method name
*create_inventory*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-PATCH-af0) | `/snapshots/entities/inventories/v1`|

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _list of dictionaries_ | Full body payload in JSON format. |
| __cloud_provider__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Name of the cloud provider. Overriden if `job_metadata` keyword is provided. |
| __instance_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | ID of the instance. Overriden if `job_metadata` keyword is provided. |
| __job_end_time__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | End time for the job. UTC date format. Overriden if `job_metadata` keyword is provided. |
| __job_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Job ID. Overriden if `job_metadata` keyword is provided. |
| __job_start_time__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Start time for the job. UTC date format. Overriden if `job_metadata` keyword is provided. |
| __message__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Message received upon job completion. Overriden if `job_metadata` keyword is provided. |
| __scanner_version__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Version identifier for the scanner used. Overriden if `job_metadata` keyword is provided. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Job completion status. Overriden if `job_metadata` keyword is provided. |
| __results__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _dictionary_ | Full results payload. |
| __os_version__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Operating system version. Overriden if `results` keyword is specified. |
| __applications__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _list of dictionaries_ | Complete application list. Overriden if `results` keyword is specified. |
| __major_version__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Application major version. Overriden if `results` or `applications` keywords are specified. |
| __package_hash__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Package hash. Overriden if `results` or `applications` keywords are specified. |
| __package_provider__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Package provider. Overriden if `results` or `applications` keywords are specified. |
| __path__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Application path. Overriden if `results` or `applications` keywords are specified. |
| __product__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Application product name. Overriden if `results` or `applications` keywords are specified. |
| __software_architecture__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Running architecture for the application. Overriden if `results` or `applications` keywords are specified. |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Application type. Overriden if `results` or `applications` keywords are specified. |
| __vendor__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Application vendor. Overriden if `results` or `applications` keywords are specified. |
| __job_metadata__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _dictionary_ | Complete job metadata. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.filevantage import FileVantage

falcon = FileVantage(client_id=CLIENT_ID,
                     client_secret=CLIENT_SECRET
                     )

response = falcon.create_inventory(cloud_provider="string",
                                   instance_id="string",
                                   job_end_time="string",
                                   job_id="string",
                                   job_start_time="string",
                                   message="string",
                                   scanner_version="string",
                                   status="string",
                                   os_version="string",
                                   major_version="string",
                                   package_hash="string",
                                   package_provider="string",
                                   path="string",
                                   product="string",
                                   software_architecture="string",
                                   type="string",
                                   vendor="string"
                                   )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FileVantage

falcon = FileVantage(client_id=CLIENT_ID,
                     client_secret=CLIENT_SECRET
                     )

response = falcon.CreateInventory(cloud_provider="string",
                                  instance_id="string",
                                  job_end_time="string",
                                  job_id="string",
                                  job_start_time="string",
                                  message="string",
                                  scanner_version="string",
                                  status="string",
                                  os_version="string",
                                  major_version="string",
                                  package_hash="string",
                                  package_provider="string",
                                  path="string",
                                  product="string",
                                  software_architecture="string",
                                  type="string",
                                  vendor="string"
                                  )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

body_payload = {
    "job_metadata": {
        "cloud_provider": "string",
        "instance_id": "string",
        "job_end_time": "string",
        "job_id": "string",
        "job_start_time": "string",
        "message": "string",
        "scanner_version": "string",
        "status": "string"
    },
    "results": {
        "applications": [
            {
                "major_version": "string",
                "package_hash": "string",
                "package_provider": "string",
                "package_source": "string",
                "path": "string",
                "product": "string",
                "software_architecture": "string",
                "type": "string",
                "vendor": "string"
            }
        ],
        "os_version": "string"
    }
}

response = falcon.command("updateScheduledExclusions", body=body_payload)

print(response)
```

### RegisterCspmSnapshotAccount
Register a cloud account for snapshot scanning.

#### PEP8 method name
*register_account*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-PATCH-af0) | `/snapshots/entities/accounts/v1`|

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _list of dictionaries_ | Full body payload in JSON format. |
| __aws_accounts__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _list of dictionaries_ | Complete list of AWS accounts to register. |
| __account_number__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | AWS account number. Overriden if `aws_accounts` keyword is provided. |
| __batch_regions__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | Region the batch is executed within. Overriden if `aws_accounts` keyword is provided. |
| __iam_external_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | The external ID of the IAM account used. Overriden if `aws_accounts` keyword is provided. |
| __iam_role_arn__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | The AWS ARN for the IAM account used. Overriden if `aws_accounts` keyword is provided. |
| __kms_alias__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | The KMS alias for the IAM account used. Overriden if `aws_accounts` keyword is provided. |
| __processing_account__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | body | _string_ | The ID of the processing account. Overriden if `aws_accounts` keyword is provided. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.filevantage import FileVantage

falcon = FileVantage(client_id=CLIENT_ID,
                     client_secret=CLIENT_SECRET
                     )

response = falcon.register_account(account_number="string",
                                   batch_regions="string",
                                   iam_external_id="string",
                                   iam_role_arn="string",
                                   kms_alias="string",
                                   processing_account="string"
                                   )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FileVantage

falcon = FileVantage(client_id=CLIENT_ID,
                     client_secret=CLIENT_SECRET
                     )

response = falcon.RegisterCspmSnapshotAccount(account_number="string",
                                              batch_regions="string",
                                              iam_external_id="string",
                                              iam_role_arn="string",
                                              kms_alias="string",
                                              processing_account="string"
                                              )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

body_payload = {
    "aws_accounts": [
        {
            "account_number": "string",
            "batch_regions": [
                {
                    "job_definition_name": "string",
                    "job_queue": "string",
                    "region": "string"
                }
            ],
            "iam_external_id": "string",
            "iam_role_arn": "string",
            "kms_alias": "string",
            "processing_account": "string"
        }
    ]
}

response = falcon.command("RegisterCspmSnapshotAccount", body=body_payload)

print(response)
```