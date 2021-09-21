![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Cloud Connect AWS service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[QueryAWSAccounts](#queryawsaccounts)__</td></tr><tr><td>PEP 8</td><td>[query_aws_accounts](#queryawsaccounts)</td></tr></table> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria |
| <table><tr><td colspan='2'>__[GetAWSSettings](#getawssettings)__</td></tr><tr><td>PEP 8</td><td>[get_aws_settings](#getawssettings)</td></tr></table> | Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts |
| <table><tr><td colspan='2'>__[GetAWSAccounts](#getawsaccounts)__</td></tr><tr><td>PEP 8</td><td>[get_aws_accounts](#getawsaccounts)</td></tr></table> | Retrieve a set of AWS Accounts by specifying their IDs |
| <table><tr><td colspan='2'>__[ProvisionAWSAccounts](#provisionawsaccounts)__</td></tr><tr><td>PEP 8</td><td>[provision_aws_accounts](#provisionawsaccounts)</td></tr></table> | Provision AWS Accounts by specifying details about the accounts to provision |
| <table><tr><td colspan='2'>__[DeleteAWSAccounts](#deleteawsaccounts)__</td></tr><tr><td>PEP 8</td><td>[delete_aws_accounts](#deleteawsaccounts)</td></tr></table> | Delete a set of AWS Accounts by specifying their IDs |
| <table><tr><td colspan='2'>__[UpdateAWSAccounts](#updateawsaccounts)__</td></tr><tr><td>PEP 8</td><td>[update_aws_accounts](#updateawsaccounts)</td></tr></table> | Update AWS Accounts by specifying the ID of the account and details to update |
| <table><tr><td colspan='2'>__[CreateOrUpdateAWSSettings](#createorupdateawssettings)__</td></tr><tr><td>PEP 8</td><td>[create_or_update_aws_settings](#createorupdateawssettings)</td></tr></table> | Create or update Global Settings which are applicable to all provisioned AWS accounts |
| <table><tr><td colspan='2'>__[VerifyAWSAccountAccess](#verifyawsaccountaccess)__</td></tr><tr><td>PEP 8</td><td>[verify_aws_account_access](#verifyawsaccountaccess)</td></tr></table> | Performs an Access Verification check on the specified AWS Account IDs |
| <table><tr><td colspan='2'>__[QueryAWSAccountsForIDs](#queryawsaccountsforids)__</td></tr><tr><td>PEP 8</td><td>[query_aws_accounts_for_ids](#queryawsaccountsforids)</td></tr></table> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria |


### QueryAWSAccounts
Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria

#### PEP8 method name
*query_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500]. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __sort__ | query | _string_ | The property to sort by (e.g. alias.desc or state.asc) |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.query_aws_accounts(limit=integer,
                                     offset=integer,
                                     sort="string",
                                     filter="string"
                                     )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.QueryAWSAccounts(limit=integer,
                                   offset=integer,
                                   sort="string",
                                   filter="string"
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
    "limit": integer,
    "offset": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("QueryAWSAccounts", parameters=PARAMS)
print(response)

```

### GetAWSSettings
Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts

#### PEP8 method name
*get_aws_settings*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_aws_settings()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetAWSSettings()
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetAWSSettings")
print(response)

```

### GetAWSAccounts
Retrieve a set of AWS Accounts by specifying their IDs

#### PEP8 method name
*get_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to retrieve details |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_aws_accounts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetAWSAccounts(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetAWSAccounts", ids=id_list)
print(response)

```

### ProvisionAWSAccounts
Provision AWS Accounts by specifying details about the accounts to provision

#### PEP8 method name
*provision_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __mode__ | query | _string_ | Mode for provisioning. Allowed values are `manual` or `cloudformation`. Defaults to manual if not defined. |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.provision_aws_accounts(mode="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.ProvisionAWSAccounts(mode="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "mode": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("ProvisionAWSAccounts", parameters=PARAMS, body=BODY)
print(response)

```

### DeleteAWSAccounts
Delete a set of AWS Accounts by specifying their IDs

#### PEP8 method name
*delete_aws_accounts*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to remove |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_aws_accounts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteAWSAccounts(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteAWSAccounts", ids=id_list)
print(response)

```

### UpdateAWSAccounts
Update AWS Accounts by specifying the ID of the account and details to update

#### PEP8 method name
*update_aws_accounts*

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
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_aws_accounts(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateAWSAccounts(body=BODY)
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

response = falcon.command("UpdateAWSAccounts", body=BODY)
print(response)

```

### CreateOrUpdateAWSSettings
Create or update Global Settings which are applicable to all provisioned AWS accounts

#### PEP8 method name
*create_or_update_aws_settings*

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
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_or_update_aws_settings(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateOrUpdateAWSSettings(body=BODY)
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

response = falcon.command("CreateOrUpdateAWSSettings", body=BODY)
print(response)

```

### VerifyAWSAccountAccess
Performs an Access Verification check on the specified AWS Account IDs

#### PEP8 method name
*verify_aws_account_access*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to verify access on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.verify_aws_account_access(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.VerifyAWSAccountAccess(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("VerifyAWSAccountAccess", ids=id_list)
print(response)

```

### QueryAWSAccountsForIDs
Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria

#### PEP8 method name
*query_aws_accounts_for_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500]. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __sort__ | query | _string_ | The property to sort by (e.g. alias.desc or state.asc) |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.query_aws_accounts_for_ids(limit=integer,
                                             offset=integer,
                                             sort="string",
                                             filter="string"
                                             )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cloud_connect_aws import CloudConnectAWS

falcon = CloudConnectAWS(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.QueryAWSAccountsForIDs(limit=integer,
                                         offset=integer,
                                         sort="string",
                                         filter="string"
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
    "limit": integer,
    "offset": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("QueryAWSAccountsForIDs", parameters=PARAMS)
print(response)

```

