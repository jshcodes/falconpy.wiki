![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Kubernetes Protection service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetAWSAccountsMixin0](#getawsaccountsmixin0)__</td></tr><tr><td>PEP 8</td><td>[get_aws_accounts](#getawsaccountsmixin0)</td></tr></table> | Provides a list of AWS accounts. |
| <table><tr><td colspan='2'>__[CreateAWSAccount](#createawsaccount)__</td></tr><tr><td>PEP 8</td><td>[create_aws_account](#createawsaccount)</td></tr></table> | Creates a new AWS account in our system for a customer and generates the installation script |
| <table><tr><td colspan='2'>__[DeleteAWSAccountsMixin0](#deleteawsaccountsmixin0)__</td></tr><tr><td>PEP 8</td><td>[delete_aws_accounts](#deleteawsaccountsmixin0)</td></tr></table> | Delete AWS accounts. |
| <table><tr><td colspan='2'>__[UpdateAWSAccount](#updateawsaccount)__</td></tr><tr><td>PEP 8</td><td>[update_aws_account](#updateawsaccount)</td></tr></table> | Updates the AWS account per the query parameters provided |
| <table><tr><td colspan='2'>__[GetLocations](#getlocations)__</td></tr><tr><td>PEP 8</td><td>[get_locations](#getlocations)</td></tr></table> | Provides the cloud locations acknowledged by the Kubernetes Protection service |
| <table><tr><td colspan='2'>__[GetHelmValuesYaml](#gethelmvaluesyaml)__</td></tr><tr><td>PEP 8</td><td>[get_helm_values_yaml](#gethelmvaluesyaml)</td></tr></table> | Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart |
| <table><tr><td colspan='2'>__[RegenerateAPIKey](#regenerateapikey)__</td></tr><tr><td>PEP 8</td><td>[regenerate](#regenerateapikey)</td></tr></table> | Regenerate API key for docker registry integrations |
| <table><tr><td colspan='2'>__[GetClusters](#getclusters)__</td></tr><tr><td>PEP 8</td><td>[get_clusters](#getclusters)</td></tr></table> | Provides the clusters acknowledged by the Kubernetes Protection service |
| <table><tr><td colspan='2'>__[TriggerScan](#triggerscan)__</td></tr><tr><td>PEP 8</td><td>[trigger_scan](#triggerscan)</td></tr></table> | Triggers a dry run or a full scan of a customer's kubernetes footprint |


### GetAWSAccountsMixin0
Provides a list of AWS accounts.

#### PEP8 method name
*get_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | AWS Account IDs |
| | __status__ | query | _string_ | Filter by account status |
| | __limit__ | query | _integer_ | Limit returned accounts |
| | __offset__ | query | _integer_ | Offset returned accounts |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_aws_accounts(status="string",
                                   limit=integer,
                                   offset=integer,
                                   ids=id_list
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAWSAccountsMixin0(status="string",
                                       limit=integer,
                                       offset=integer,
                                       ids=id_list
                                       )
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "status": "string",
    "limit": integer,
    "offset": integer
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAWSAccountsMixin0", parameters=PARAMS, ids=id_list)
print(response)

```

### CreateAWSAccount
Creates a new AWS account in our system for a customer and generates the installation script

#### PEP8 method name
*create_aws_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_aws_account(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateAWSAccount(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("CreateAWSAccount", body=BODY)
print(response)

```

### DeleteAWSAccountsMixin0
Delete AWS accounts.

#### PEP8 method name
*delete_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | AWS Account IDs |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_aws_accounts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteAWSAccountsMixin0(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteAWSAccountsMixin0", ids=id_list)
print(response)

```

### UpdateAWSAccount
Updates the AWS account per the query parameters provided

#### PEP8 method name
*update_aws_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | AWS Account ID |
| | __region__ | query | _string_ | Default Region for Account Automation |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.update_aws_account(region="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.UpdateAWSAccount(region="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "region": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("UpdateAWSAccount", parameters=PARAMS, ids=id_list)
print(response)

```

### GetLocations
Provides the cloud locations acknowledged by the Kubernetes Protection service

#### PEP8 method name
*get_locations*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __clouds__ | query | array (_string_) | Cloud Provider |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.get_locations(clouds=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.GetLocations(clouds=["string", "string"])
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "clouds": [
       "string",
       "string"
    ]
}

response = falcon.command("GetLocations", parameters=PARAMS)
print(response)

```

### GetHelmValuesYaml
Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart

#### PEP8 method name
*get_helm_values_yaml*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/yaml_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cluster_name__ | query | _string_ | Cluster name. For EKS it will be cluster ARN. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.get_helm_values_yaml(cluster_name="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.GetHelmValuesYaml(cluster_name="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cluster_name": "string"
}

response = falcon.command("GetHelmValuesYaml", parameters=PARAMS)
print(response)

```

### RegenerateAPIKey
Regenerate API key for docker registry integrations

#### PEP8 method name
*regenerate*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.regenerate()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.RegenerateAPIKey()
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("RegenerateAPIKey")
print(response)

```

### GetClusters
Provides the clusters acknowledged by the Kubernetes Protection service

#### PEP8 method name
*get_clusters*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __cluster_names__ | query | array (_string_) | Cluster name. For EKS it will be cluster ARN. |
| | __account_ids__ | query | array (_string_) | Cluster Account id. For EKS it will be AWS account ID. |
| | __locations__ | query | array (_string_) | Cloud location |
| | __cluster_service__ | query | _string_ | Cluster Service |
| | __limit__ | query | _integer_ | Limit returned accounts |
| | __offset__ | query | _integer_ | Offset returned accounts |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.get_clusters(cluster_names=["string", "string"],
                               account_ids=["string", "string"],
                               locations=["string", "string"],
                               cluster_service="string",
                               limit=integer,
                               offset=integer
                               )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.GetClusters(cluster_names=["string", "string"],
                              account_ids=["string", "string"],
                              locations=["string", "string"],
                              cluster_service="string",
                              limit=integer,
                              offset=integer
                              )
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cluster_names": [
       "string",
       "string"
    ],
    "account_ids": [
       "string",
       "string"
    ],
    "locations": [
       "string",
       "string"
    ],
    "cluster_service": "string",
    "limit": integer,
    "offset": integer
}

response = falcon.command("GetClusters", parameters=PARAMS)
print(response)

```

### TriggerScan
Triggers a dry run or a full scan of a customer's kubernetes footprint

#### PEP8 method name
*trigger_scan*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __scan_type__ | query | _string_ | Scan Type to do |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.trigger_scan(scan_type="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.kubernetes_protection import KubernetesProtection

falcon = KubernetesProtection(client_id="API_CLIENT_ID_HERE",
                              client_secret="API_CLIENT_SECRET_HERE"
                              )

response = falcon.TriggerScan(scan_type="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "scan_type": "string"
}

response = falcon.command("TriggerScan", parameters=PARAMS)
print(response)

```

