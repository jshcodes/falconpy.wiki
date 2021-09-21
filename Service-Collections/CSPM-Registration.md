![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the CSPM Registration service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetCSPMAwsAccount](#getcspmawsaccount)__</td></tr><tr><td>PEP 8</td><td>[get_aws_account](#getcspmawsaccount)</td></tr></table> | Returns information about the current status of an AWS account. |
| <table><tr><td colspan='2'>__[CreateCSPMAwsAccount](#createcspmawsaccount)__</td></tr><tr><td>PEP 8</td><td>[create_aws_account](#createcspmawsaccount)</td></tr></table> | Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access. |
| <table><tr><td colspan='2'>__[DeleteCSPMAwsAccount](#deletecspmawsaccount)__</td></tr><tr><td>PEP 8</td><td>[delete_aws_account](#deletecspmawsaccount)</td></tr></table> | Deletes an existing AWS account or organization in our system. |
| <table><tr><td colspan='2'>__[PatchCSPMAwsAccount](#patchcspmawsaccount)__</td></tr><tr><td>PEP 8</td><td>[update_aws_account](#patchcspmawsaccount)</td></tr></table> | Patches a existing account in our system for a customer. |
| <table><tr><td colspan='2'>__[GetCSPMAwsConsoleSetupURLs](#getcspmawsconsolesetupurls)__</td></tr><tr><td>PEP 8</td><td>[get_aws_console_setup_urls](#getcspmawsconsolesetupurls)</td></tr></table> | Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment. |
| <table><tr><td colspan='2'>__[GetCSPMAwsAccountScriptsAttachment](#getcspmawsaccountscriptsattachment)__</td></tr><tr><td>PEP 8</td><td>[get_aws_account_scripts_attachment](#getcspmawsaccountscriptsattachment)</td></tr></table> | Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment. |
| <table><tr><td colspan='2'>__[GetCSPMAzureAccount](#getcspmazureaccount)__</td></tr><tr><td>PEP 8</td><td>[get_azure_account](#getcspmazureaccount)</td></tr></table> | Return information about Azure account registration |
| <table><tr><td colspan='2'>__[CreateCSPMAzureAccount](#createcspmazureaccount)__</td></tr><tr><td>PEP 8</td><td>[create_azure_account](#createcspmazureaccount)</td></tr></table> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <table><tr><td colspan='2'>__[DeleteCSPMAzureAccount](#deletecspmazureaccount)__</td></tr><tr><td>PEP 8</td><td>[delete_azure_account](#deletecspmazureaccount)</td></tr></table> | Deletes an Azure subscription from the system. |
| <table><tr><td colspan='2'>__[UpdateCSPMAzureAccountClientID](#updatecspmazureaccountclientid)__</td></tr><tr><td>PEP 8</td><td>[update_azure_account_client_id](#updatecspmazureaccountclientid)</td></tr></table> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <table><tr><td colspan='2'>__[UpdateCSPMAzureTenantDefaultSubscriptionID](#updatecspmazuretenantdefaultsubscriptionid)__</td></tr><tr><td>PEP 8</td><td>[update_azure_tenant_default_subscription_id](#updatecspmazuretenantdefaultsubscriptionid)</td></tr></table> | Update an Azure default subscription_id in our system for given tenant_id |
| <table><tr><td colspan='2'>__[GetCSPMAzureUserScriptsAttachment](#getcspmazureuserscriptsattachment)__</td></tr><tr><td>PEP 8</td><td>[get_azure_user_scripts_attachment](#getcspmazureuserscriptsattachment)</td></tr></table> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <table><tr><td colspan='2'>__[GetIOAEvents](#getioaevents)__</td></tr><tr><td>PEP 8</td><td>[get_ioa_events](#getioaevents)</td></tr></table> | For CSPM IOA events, gets list of IOA events. |
| <table><tr><td colspan='2'>__[GetIOAUsers](#getioausers)__</td></tr><tr><td>PEP 8</td><td>[get_ioa_users](#getioausers)</td></tr></table> | For CSPM IOA users, gets list of IOA users. |
| <table><tr><td colspan='2'>__[GetCSPMPolicy](#getcspmpolicy)__</td></tr><tr><td>PEP 8</td><td>[get_policy](#getcspmpolicy)</td></tr></table> | Given a policy ID, returns detailed policy information. |
| <table><tr><td colspan='2'>__[GetCSPMPolicySettings](#getcspmpolicysettings)__</td></tr><tr><td>PEP 8</td><td>[get_policy_settings](#getcspmpolicysettings)</td></tr></table> | Returns information about current policy settings. |
| <table><tr><td colspan='2'>__[UpdateCSPMPolicySettings](#updatecspmpolicysettings)__</td></tr><tr><td>PEP 8</td><td>[update_policy_settings](#updatecspmpolicysettings)</td></tr></table> | Updates a policy setting - can be used to override policy severity or to disable a policy entirely. |
| <table><tr><td colspan='2'>__[GetCSPMScanSchedule](#getcspmscanschedule)__</td></tr><tr><td>PEP 8</td><td>[get_scan_schedule](#getcspmscanschedule)</td></tr></table> | Returns scan schedule configuration for one or more cloud platforms. |
| <table><tr><td colspan='2'>__[UpdateCSPMScanSchedule](#updatecspmscanschedule)__</td></tr><tr><td>PEP 8</td><td>[update_scan_schedule](#updatecspmscanschedule)</td></tr></table> | Updates scan schedule configuration for one or more cloud platforms. |


### GetCSPMAwsAccount
Returns information about the current status of an AWS account.

#### PEP8 method name
*get_aws_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __scan_type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __ids__ | query | array (_string_) | AWS account IDs |
| | __organization_ids__ | query | array (_string_) | AWS organization IDs |
| | __status__ | query | _string_ | Account status to filter results by. |
| | __limit__ | query | _integer_ | The maximum records to return. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __group_by__ | query | _string_ | Field to group by. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_aws_account(scan_type="string",
                                  organization_ids=["string", "string"],
                                  status="string",
                                  limit=integer,
                                  offset=integer,
                                  group_by="string",
                                  ids=id_list
                                  )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCSPMAwsAccount(scan_type="string",
                                    organization_ids=["string", "string"],
                                    status="string",
                                    limit=integer,
                                    offset=integer,
                                    group_by="string",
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
    "scan-type": "string",
    "organization-ids": [
       "string",
       "string"
    ],
    "status": "string",
    "limit": integer,
    "offset": integer,
    "group_by": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetCSPMAwsAccount", parameters=PARAMS, ids=id_list)
print(response)

```

### CreateCSPMAwsAccount
Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access.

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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateCSPMAwsAccount(body=BODY)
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

response = falcon.command("CreateCSPMAwsAccount", body=BODY)
print(response)

```

### DeleteCSPMAwsAccount
Deletes an existing AWS account or organization in our system.

#### PEP8 method name
*delete_aws_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | AWS account IDs to remove |
| | __organization_ids__ | query | array (_string_) | AWS organization IDs to remove |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_aws_account(organization_ids=["string", "string"], ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteCSPMAwsAccount(organization_ids=["string", "string"], ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "organization-ids": [
       "string",
       "string"
    ]
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteCSPMAwsAccount", parameters=PARAMS, ids=id_list)
print(response)

```

### PatchCSPMAwsAccount
Patches a existing account in our system for a customer.

#### PEP8 method name
*update_aws_account*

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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_aws_account(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.PatchCSPMAwsAccount(body=BODY)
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

response = falcon.command("PatchCSPMAwsAccount", body=BODY)
print(response)

```

### GetCSPMAwsConsoleSetupURLs
Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment.

#### PEP8 method name
*get_aws_console_setup_urls*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_aws_console_setup_urls()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetCSPMAwsConsoleSetupURLs()
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMAwsConsoleSetupURLs")
print(response)

```

### GetCSPMAwsAccountScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment.

#### PEP8 method name
*get_aws_account_scripts_attachment*

#### Content-Type
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_aws_account_scripts_attachment()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetCSPMAwsAccountScriptsAttachment()
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMAwsAccountScriptsAttachment")
print(response)

```

### GetCSPMAzureAccount
Return information about Azure account registration

#### PEP8 method name
*get_azure_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | SubscriptionIDs of accounts to select for this status operation. If this is empty then all accounts are returned. |
| | __scan_type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __status__ | query | _string_ | Account status to filter results by. |
| | __limit__ | query | _integer_ | The maximum records to return. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_azure_account(scan_type="string",
                                    status="string",
                                    limit=integer,
                                    offset=integer,
                                    ids=id_list
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCSPMAzureAccount(scan_type="string",
                                      status="string",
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
    "scan-type": "string",
    "status": "string",
    "limit": integer,
    "offset": integer
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetCSPMAzureAccount", parameters=PARAMS, ids=id_list)
print(response)

```

### CreateCSPMAzureAccount
Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access.

#### PEP8 method name
*create_azure_account*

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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_azure_account(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateCSPMAzureAccount(body=BODY)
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

response = falcon.command("CreateCSPMAzureAccount", body=BODY)
print(response)

```

### DeleteCSPMAzureAccount
Deletes an Azure subscription from the system.

#### PEP8 method name
*delete_azure_account*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Azure subscription IDs to remove |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_azure_account(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteCSPMAzureAccount(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteCSPMAzureAccount", ids=id_list)
print(response)

```

### UpdateCSPMAzureAccountClientID
Update an Azure service account in our system by with the user-created client_id created with the public key we've provided

#### PEP8 method name
*update_azure_account_client_id*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | ClientID to use for the Service Principal associated with the customer's Azure account |
| | __tenant_id__ | query | _string_ | Tenant ID to update client ID for. Required if multiple tenants are registered. |
| :white_check_mark: | __body__ | body | _string_ | This is a placeholder only. Please ignore this field. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_azure_account_client_id(id="string", tenant_id="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateCSPMAzureAccountClientID(id="string", tenant_id="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string",
    "tenant-id": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("UpdateCSPMAzureAccountClientID", parameters=PARAMS, body=BODY)
print(response)

```

### UpdateCSPMAzureTenantDefaultSubscriptionID
Update an Azure default subscription_id in our system for given tenant_id

#### PEP8 method name
*update_azure_tenant_default_subscription_id*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __tenant_id__ | query | _string_ | Tenant ID to update client ID for. Required if multiple tenants are registered. |
| :white_check_mark: | __subscription_id__ | query | _string_ | Default Subscription ID to patch for all subscriptions belonged to a tenant. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.update_azure_tenant_default_subscription_id(tenant_id="string", subscription_id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.UpdateCSPMAzureTenantDefaultSubscriptionID(tenant_id="string", subscription_id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "tenant-id": "string",
    "subscription_id": "string"
}

response = falcon.command("UpdateCSPMAzureTenantDefaultSubscriptionID", parameters=PARAMS)
print(response)

```

### GetCSPMAzureUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment

#### PEP8 method name
*get_azure_user_scripts_attachment*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __tenant_id__ | query | _string_ | Tenant ID to generate script for. Defaults to most recently registered tenant. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_azure_user_scripts_attachment(tenant_id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetCSPMAzureUserScriptsAttachment(tenant_id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "tenant-id": "string"
}

response = falcon.command("GetCSPMAzureUserScriptsAttachment", parameters=PARAMS)
print(response)

```

### GetIOAEvents
For CSPM IOA events, gets list of IOA events.

#### PEP8 method name
*get_ioa_events*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __policy_id__ | query | _string_ | Policy ID |
| :white_check_mark: | __cloud_provider__ | query | _string_ | Cloud Provider (e.g.: aws|azure|gcp) |
| | __account_id__ | query | _string_ | Cloud account ID (e.g.: AWS accountID, Azure subscriptionID) |
| | __aws_account_id__ | query | _string_ | AWS accountID |
| | __azure_subscription_id__ | query | _string_ | Azure subscription ID |
| | __azure_tenant_id__ | query | _string_ | Azure tenant ID |
| | __user_ids__ | query | array (_string_) | user IDs |
| | __state__ | query | _string_ | state |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return events. |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500] |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_ioa_events(policy_id="string",
                                 cloud_provider="string",
                                 account_id="string",
                                 aws_account_id="string",
                                 azure_subscription_id="string",
                                 azure_tenant_id="string",
                                 user_ids=["string", "string"],
                                 state="string",
                                 offset=integer,
                                 limit=integer
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetIOAEvents(policy_id="string",
                               cloud_provider="string",
                               account_id="string",
                               aws_account_id="string",
                               azure_subscription_id="string",
                               azure_tenant_id="string",
                               user_ids=["string", "string"],
                               state="string",
                               offset=integer,
                               limit=integer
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
    "policy_id": "string",
    "cloud_provider": "string",
    "account_id": "string",
    "aws_account_id": "string",
    "azure_subscription_id": "string",
    "azure_tenant_id": "string",
    "user_ids": [
       "string",
       "string"
    ],
    "state": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("GetIOAEvents", parameters=PARAMS)
print(response)

```

### GetIOAUsers
For CSPM IOA users, gets list of IOA users.

#### PEP8 method name
*get_ioa_users*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __policy_id__ | query | _string_ | Policy ID |
| | __state__ | query | _string_ | state |
| :white_check_mark: | __cloud_provider__ | query | _string_ | Cloud Provider (e.g.: aws|azure|gcp) |
| | __account_id__ | query | _string_ | Cloud account ID (e.g.: AWS accountID, Azure subscriptionID) |
| | __aws_account_id__ | query | _string_ | AWS accountID |
| | __azure_subscription_id__ | query | _string_ | Azure subscription ID |
| | __azure_tenant_id__ | query | _string_ | Azure tenant ID |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_ioa_users(policy_id="string",
                                state="string",
                                cloud_provider="string",
                                account_id="string",
                                aws_account_id="string",
                                azure_subscription_id="string",
                                azure_tenant_id="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetIOAUsers(policy_id="string",
                              state="string",
                              cloud_provider="string",
                              account_id="string",
                              aws_account_id="string",
                              azure_subscription_id="string",
                              azure_tenant_id="string"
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
    "policy_id": "string",
    "state": "string",
    "cloud_provider": "string",
    "account_id": "string",
    "aws_account_id": "string",
    "azure_subscription_id": "string",
    "azure_tenant_id": "string"
}

response = falcon.command("GetIOAUsers", parameters=PARAMS)
print(response)

```

### GetCSPMPolicy
Given a policy ID, returns detailed policy information.

#### PEP8 method name
*get_policy*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | Policy ID |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_policy(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCSPMPolicy(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetCSPMPolicy", ids=id_list)
print(response)

```

### GetCSPMPolicySettings
Returns information about current policy settings.

#### PEP8 method name
*get_policy_settings*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __service__ | query | _string_ | Service type to filter policy settings by. |
| | __policy_id__ | query | _string_ | Policy ID |
| | __cloud_platform__ | query | _string_ | Cloud Platform (e.g.: aws|azure|gcp) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_policy_settings(service="string",
                                      policy_id="string",
                                      cloud_platform="string"
                                      )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetCSPMPolicySettings(service="string",
                                        policy_id="string",
                                        cloud_platform="string"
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
    "service": "string",
    "policy-id": "string",
    "cloud-platform": "string"
}

response = falcon.command("GetCSPMPolicySettings", parameters=PARAMS)
print(response)

```

### UpdateCSPMPolicySettings
Updates a policy setting - can be used to override policy severity or to disable a policy entirely.

#### PEP8 method name
*update_policy_settings*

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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_policy_settings(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateCSPMPolicySettings(body=BODY)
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

response = falcon.command("UpdateCSPMPolicySettings", body=BODY)
print(response)

```

### GetCSPMScanSchedule
Returns scan schedule configuration for one or more cloud platforms.

#### PEP8 method name
*get_scan_schedule*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __cloud_platform__ | query | array (_string_) | Cloud Platform |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.get_scan_schedule(cloud_platform=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.GetCSPMScanSchedule(cloud_platform=["string", "string"])
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cloud-platform": [
       "string",
       "string"
    ]
}

response = falcon.command("GetCSPMScanSchedule", parameters=PARAMS)
print(response)

```

### UpdateCSPMScanSchedule
Updates scan schedule configuration for one or more cloud platforms.

#### PEP8 method name
*update_scan_schedule*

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
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_scan_schedule(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.cspm_registration import CSPMRegistration

falcon = CSPMRegistration(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateCSPMScanSchedule(body=BODY)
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

response = falcon.command("UpdateCSPMScanSchedule", body=BODY)
print(response)

```

