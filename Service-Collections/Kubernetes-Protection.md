![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Kubernetes Protection service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.3.2-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetAWSAccountsMixin0](#getawsaccountsmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_aws_accounts](#getawsaccountsmixin0)</td></tr></table> | Provides a list of AWS accounts. |
| <table><tr><td colspan='2'>__[CreateAWSAccount](#createawsaccount)__</td></tr><tr><td>PEP 8</td><td>[create_aws_account](#createawsaccount)</td></tr></table> | Creates a new AWS account in our system for a customer and generates the installation script. |
| <table><tr><td colspan='2'>__[DeleteAWSAccountsMixin0](#deleteawsaccountsmixin0)__</td></tr><tr><td>PEP 8</td><td>[delete_aws_accounts](#deleteawsaccountsmixin0)</td></tr></table> | Delete AWS accounts. |
| <table><tr><td colspan='2'>__[UpdateAWSAccount](#updateawsaccount)__</td></tr><tr><td>PEP 8</td><td>[update_aws_account](#updateawsaccount)</td></tr></table> | Updates the AWS account per the query parameters provided. |
| <table><tr><td colspan='2'>__[ListAzureAccounts](#listazureaccounts)__</td></tr><tr><td>PEP 8</td><td>[list_azure_accounts](#listazureaccounts)</td></tr></table> | Provides the azure subscriptions registered to Kubernetes Protection. |
| <table><tr><td colspan='2'>__[CreateAzureSubscription](#createazuresubscription)__</td></tr><tr><td>PEP 8</td><td>[create_azure_subscription](#createazuresubscription)</td></tr></table> | Create Azure Subscriptions. |
| <table><tr><td colspan='2'>__[DeleteAzureSubscription](#deleteazuresubscription)__</td></tr><tr><td>PEP 8</td><td>[delete_azure_subscription](#deleteazuresubscription)</td></tr></table> | Delete Azure Subscriptions. |
| <table><tr><td colspan='2'>__[GetLocations](#getlocations)__</td></tr><tr><td>PEP 8</td><td>[get_locations](#getlocations)</td></tr></table> | Provides the cloud locations acknowledged by the Kubernetes Protection service. |
| <table><tr><td colspan='2'>__[GetCombinedCloudClusters](#getcombinedcloudclusters)__</td></tr><tr><td>PEP 8</td><td>[get_cloud_clusters](#getcombinedcloudclusters)</td></tr></table> | Returns a combined list of provisioned cloud accounts and known kubernetes clusters. |
| <table><tr><td colspan='2'>__[GetAzureTenantConfig](#getazuretenantconfig)__</td></tr><tr><td>PEP 8</td><td>[get_azure_tenant_config](#getazuretenantconfig)</td></tr></table> | Returns the Azure tenant config. |
| <table><tr><td colspan='2'>__[GetStaticScripts](#getstaticscripts)__</td></tr><tr><td>PEP 8</td><td>[get_static_scripts](#getstaticscripts)</td></tr></table> | Gets static bash scripts that are used during registration. |
| <table><tr><td colspan='2'>__[GetAzureTenantIDs](#getazuretenantids)__</td></tr><tr><td>PEP 8</td><td>[get_azure_tenant_ids](#getazuretenantids)</td></tr></table> | Provides all the azure subscriptions and tenants. |
| <table><tr><td colspan='2'>__[GetAzureInstallScript](#getazureinstallscript)__</td></tr><tr><td>PEP 8</td><td>[get_azure_install_script](#getazureinstallscript)</td></tr></table> | Provides the script to run for a given tenant id and subscription IDs. |
| <table><tr><td colspan='2'>__[GetHelmValuesYaml](#gethelmvaluesyaml)__</td></tr><tr><td>PEP 8</td><td>[get_helm_values_yaml](#gethelmvaluesyaml)</td></tr></table> | Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart. |
| <table><tr><td colspan='2'>__[RegenerateAPIKey](#regenerateapikey)__</td></tr><tr><td>PEP 8</td><td>[regenerate](#regenerateapikey)</td></tr></table> | Regenerate API key for docker registry integrations. |
| <table><tr><td colspan='2'>__[GetClusters](#getclusters)__</td></tr><tr><td>PEP 8</td><td>[get_clusters](#getclusters)</td></tr></table> | Provides the clusters acknowledged by the Kubernetes Protection service. |
| <table><tr><td colspan='2'>__[TriggerScan](#triggerscan)__</td></tr><tr><td>PEP 8</td><td>[trigger_scan](#triggerscan)</td></tr></table> | Triggers a dry run or a full scan of a customer's kubernetes footprint. |
| <table><tr><td colspan='2'>__[PatchAzureServicePrincipal](#patchazureserviceprincipal)__</td></tr><tr><td>PEP 8</td><td>[update_azure_service_principal](#patchazureserviceprincipal)</td></tr></table> | Adds the client ID for the given tenant ID to our system. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### GetAWSAccountsMixin0
Provides a list of AWS accounts.

#### PEP8 method name
*get_aws_accounts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/accounts/aws/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | AWS Account ID(s). |
| __is_horizon_account__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Filter by whether an account originates from Horizon or not. Allowed values: __False__ or __True__ |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of records to return. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Filter by account status. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_aws_accounts(status="string",
                                   limit=integer,
                                   offset=integer,
                                   ids=id_list,
                                   is_horizon_account="string"
                                   )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAWSAccountsMixin0(status="string",
                                       limit=integer,
                                       offset=integer,
                                       ids=id_list,
                                       is_horizon_account="string"
                                       )

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAWSAccountsMixin0",
                          status="string",
                          limit=integer,
                          offset=integer,
                          ids=id_list,
                          is_horizon_account="string"
                          )


print(response)
```

> Back to [Table of Contents](#table-of-contents)

### CreateAWSAccount
Creates a new AWS account in our system for a customer and generates the installation script

#### PEP8 method name
*create_aws_account*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/kubernetes-protection/entities/accounts/aws/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format. |
| __account_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Account ID. |
| __region__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Cloud region. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.create_aws_account(account_id="string", region="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.CreateAWSAccount(account_id="string", region="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

BODY = {
    "resources": [
        {
            "account_id": "string",
            "region": "string"
        }
    ]
}

response = falcon.command("CreateAWSAccount", body=BODY)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### DeleteAWSAccountsMixin0
Delete AWS accounts.

#### PEP8 method name
*delete_aws_accounts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/kubernetes-protection/entities/accounts/aws/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | AWS Account ID(s) to delete. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_aws_accounts(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteAWSAccountsMixin0(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteAWSAccountsMixin0", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### UpdateAWSAccount
Updates the AWS account per the query parameters provided

#### PEP8 method name
*update_aws_account*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/kubernetes-protection/entities/accounts/aws/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | AWS Account ID(s) to update. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __region__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Default region for account automation. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.update_aws_account(region="string", ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.UpdateAWSAccount(region="string", ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("UpdateAWSAccount", region="string", ids=id_list)

print(response)
```


> Back to [Table of Contents](#table-of-contents)

### ListAzureAccounts
Provides the azure subscriptions registered to Kubernetes Protection.

#### PEP8 method name
*list_azure_accounts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/accounts/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Azure Tenant ID(s). |
| __subscription_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Azure Subscription ID(s). |
| __is_horizon_account__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Flag indicating if we should filter by accounts originating from Horizon. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of records to return. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Filter by account status (`operational` or `provisioned`). |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

sub_list = 'SUB1,SUB2,SUB3'  # Can also pass a list here: ['SUB1', 'SUB2', 'SUB3']

response = falcon.list_azure_accounts(status="string",
                                      limit=integer,
                                      offset=integer,
                                      ids=id_list,
                                      subscription_id=sub_list,
                                      is_horizon_account=boolean
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

sub_list = 'SUB1,SUB2,SUB3'  # Can also pass a list here: ['SUB1', 'SUB2', 'SUB3']

response = falcon.ListAzureAccounts(status="string",
                                    limit=integer,
                                    offset=integer,
                                    ids=id_list,
                                    subscription_id=sub_list,
                                    is_horizon_account=boolean
                                    )

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

sub_list = 'SUB1,SUB2,SUB3'  # Can also pass a list here: ['SUB1', 'SUB2', 'SUB3']

response = falcon.command("ListAzureAccounts",
                          status="string",
                          limit=integer,
                          offset=integer,
                          ids=id_list,
                          subscription_id=sub_list,
                          is_horizon_account=boolean
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### CreateAzureSubscription
Creates a new Azure Subscription in our system

#### PEP8 method name
*create_azure_subscription*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/kubernetes-protection/entities/accounts/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format. |
| __subscription_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Azure Subscription ID. |
| __tenant_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Azure Tenant ID. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.create_azure_subscription(subscription_id="string", tenant_id="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.CreateAzureSubscription(subscription_id="string", tenant_id="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

BODY = {
    "resources": [
        {
            "subscription_id": "string",
            "tenant_id": "string"
        }
    ]
}

response = falcon.command("CreateAzureSubscription", body=BODY)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### DeleteAzureSubscription
Delete an Azure Subscription from the system.

#### PEP8 method name
*delete_azure_subscription*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/kubernetes-protection/entities/accounts/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Azure Subscription ID(s) to delete. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_azure_subscription(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteAzureSubscription(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteAzureSubscription", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetLocations
Provides the cloud locations acknowledged by the Kubernetes Protection service

#### PEP8 method name
*get_locations*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/cloud-locations/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __clouds__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud provider. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'aws,azure,gcp'  # Can also pass a list here: ['aws', 'azure', 'gcp']

response = falcon.get_locations(clouds=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'aws,azure,gcp'  # Can also pass a list here: ['aws', 'azure', 'gcp']

response = falcon.GetLocations(clouds=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'aws,azure,gcp'  # Can also pass a list here: ['aws', 'azure', 'gcp']

response = falcon.command("GetLocations", clouds=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetCombinedCloudClusters
Returns a combined list of provisioned cloud accounts and known kubernetes clusters.

#### PEP8 method name
*get_cloud_clusters*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/cloud_cluster/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __cluster_service__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster Service. |
| __cluster_status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster Status. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud Account IDs. |
| __locations__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud location. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Limit returned results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Pagination offset. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )


# You may provide the string lists as a string, a comma delimited string, or a list
response = falcon.get_cloud_clusters(cluster_service="string or list of strings",
                                     cluster_status="string or list of strings",
                                     ids="string or list of strings",
                                     locations="string or list of strings",
                                     limit=integer,
                                     offset=integer
                                     )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

# You may provide the string lists as a string, a comma delimited string, or a list
response = falcon.GetCombinedCloudClusters(cluster_service="string or list of strings",
                                           cluster_status="string or list of strings",
                                           ids="string or list of strings",
                                           locations="string or list of strings",
                                           limit=integer,
                                           offset=integer
                                           )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

# You may provide the string lists as a string, a comma delimited string, or a list
response = falcon.command("GetCombinedCloudClusters", 
                          cluster_service="string or list of strings",
                          cluster_status="string or list of strings",
                          ids="string or list of strings",
                          locations="string or list of strings",
                          limit=integer,
                          offset=integer
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetAzureTenantConfig
Returns the Azure tenant config.

#### PEP8 method name
*get_azure_tenant_config*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/config/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud Account IDs. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Limit returned results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Pagination offset. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_azure_tenant_config(ids=id_list,
                                          limit=integer,
                                          offset=integer
                                          )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAzureTenantConfig(ids=id_list,
                                       limit=integer,
                                       offset=integer
                                       )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAzureTenantConfig", 
                          ids=id_list,
                          limit=integer,
                          offset=integer
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetStaticScripts
Get static bash scripts that are used during registration.

#### PEP8 method name
*get_static_scripts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/gen/scripts/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/octet-stream_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.get_static_scripts()

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.GetStaticScripts()

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("GetStaticScripts")

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetAzureTenantIDs
Provides all the azure subscriptions and tenants IDs.

#### PEP8 method name
*get_azure_tenant_ids*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/tenants/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud Account IDs. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Cluster status. (`Not Installed`, `Running`, `Stopped`) |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Limit returned results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Pagination offset. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_azure_tenant_ids(ids=id_list,
                                       status="string",
                                       limit=integer,
                                       offset=integer
                                       )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAzureTenantIDs(ids=id_list,
                                    status="string",
                                    limit=integer,
                                    offset=integer
                                    )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )
id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAzureTenantIDs", 
                          ids=id_list,
                          status="string",
                          limit=integer,
                          offset=integer
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetAzureInstallScript
Provide the script to run for a given tenant id and subscription IDs.

#### PEP8 method name
*get_azure_install_script*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/user-script/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/octet-stream_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Azure Tenant ID. |
| __subscription_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Azure Subscription IDs. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_azure_install_script(id="string",
                                           subscription_id=id_list,
                                           )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAzureInstallScript(id="string",
                                        subscription_id=id_list
                                        )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = "ID1,ID2,ID3"  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAzureInstallScript", 
                          id="string",
                          subscription_id=id_list
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetHelmValuesYaml
Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart

#### PEP8 method name
*get_helm_values_yaml*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/integration/agent/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/yaml_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __cluster_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster name. For EKS this will be the cluster ARN. |
| __is_self_managed_cluster__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Set to `True` if the cluster is not managed by a cloud provider, and `False` if it is. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.get_helm_values_yaml(cluster_name="string", is_self_managed_cluster=boolean)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.GetHelmValuesYaml(cluster_name="string", is_self_managed_cluster=boolean)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("GetHelmValuesYaml",
                          cluster_name="string",
                          is_self_managed_cluster=boolean
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### RegenerateAPIKey
Regenerate API key for docker registry integrations.

#### PEP8 method name
*regenerate*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/kubernetes-protection/entities/integration/api-key/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
No keywords are arguments are required.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.regenerate()

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.RegenerateAPIKey()

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("RegenerateAPIKey")

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetClusters
Provides the clusters acknowledged by the Kubernetes Protection service

#### PEP8 method name
*get_clusters*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/kubernetes-protection/entities/kubernetes/clusters/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __cluster_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster name. For EKS this will be the cluster ARN. |
| __account_ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster account ID. For EKS this will be the AWS account ID. |
| __locations__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cloud location. |
| __cluster_service__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Cluster service. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of results to return. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting offset to begin returning results. |
| __status__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | Cluster status. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

clusters = 'CLID1,CLID2,CLID3'  # Can also pass a list here: ['CLID1', 'CLID2', 'CLID3']

accounts = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

locations = 'LOC1,LOC2,LOC3'  # Can also pass a list here: ['LOC1', 'LOC2', 'LOC3']

status_types = 'STAT1,STAT2,STAT3'  # Can also pass a list here: ['STAT1', 'STAT2', 'STAT3']

response = falcon.get_clusters(cluster_names=clusters,
                               account_ids=accounts,
                               locations=locations,
                               cluster_service="string",
                               limit=integer,
                               offset=integer,
                               status=status_types
                               )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

clusters = 'CLID1,CLID2,CLID3'  # Can also pass a list here: ['CLID1', 'CLID2', 'CLID3']

accounts = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

locations = 'LOC1,LOC2,LOC3'  # Can also pass a list here: ['LOC1', 'LOC2', 'LOC3']

status_types = 'STAT1,STAT2,STAT3'  # Can also pass a list here: ['STAT1', 'STAT2', 'STAT3']

response = falcon.GetClusters(cluster_names=clusters,
                              account_ids=accounts,
                              locations=locations,
                              cluster_service="string",
                              limit=integer,
                              offset=integer,
                              status=status_types
                              )

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

clusters = 'CLID1,CLID2,CLID3'  # Can also pass a list here: ['CLID1', 'CLID2', 'CLID3']

accounts = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

locations = 'LOC1,LOC2,LOC3'  # Can also pass a list here: ['LOC1', 'LOC2', 'LOC3']

status_types = 'STAT1,STAT2,STAT3'  # Can also pass a list here: ['STAT1', 'STAT2', 'STAT3']

response = falcon.command("GetClusters",
                          cluster_names=clusters,
                          account_ids=accounts,
                          locations=locations,
                          cluster_service="string",
                          limit=integer,
                          offset=integer,
                          status=status_types
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### TriggerScan
Triggers a dry run or a full scan of a customer's kubernetes footprint.

#### PEP8 method name
*trigger_scan*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/kubernetes-protection/entities/scan/trigger/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __scan_type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Type of scan to perform, `cluster-refresh`, `dry-run` or `full`. Defaults to `dry-run`. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.trigger_scan(scan_type="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.TriggerScan(scan_type="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("TriggerScan", scan_type="string")

print(response)
```



> Back to [Table of Contents](#table-of-contents)

### PatchAzureServicePrincipal
Adds the client ID for the given tenant ID to our system.

#### PEP8 method name
*update_azure_service_principal* or *patch_azure_service_principal*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-POST-af0) | `/kubernetes-protection/entities/service-principal/azure/v1` |

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Azure Tenant ID. |
| __client_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Azure Client ID. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.update_azure_service_principal(id="string", client_id="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import KubernetesProtection

# Do not hardcode API credentials!
falcon = KubernetesProtection(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.PatchAzureServicePrincipal(id="string", client_id="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("PatchAzureServicePrincipal", id="string", client_id="string")

print(response)
```


> Back to [Table of Contents](#table-of-contents)
