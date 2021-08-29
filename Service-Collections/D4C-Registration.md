![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the D4C Registration service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_azure_account](#getcspmazureaccount) | [GetCSPMAzureAccount](#getcspmazureaccount) | Return information about Azure account registration |
| [create_azure_account](#createcspmazureaccount) | [CreateCSPMAzureAccount](#createcspmazureaccount) | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| [update_azure_account_client_id](#updatecspmazureaccountclientid) | [UpdateCSPMAzureAccountClientID](#updatecspmazureaccountclientid) | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| [get_azure_user_scripts_attachment](#getcspmazureuserscriptsattachment) | [GetCSPMAzureUserScriptsAttachment](#getcspmazureuserscriptsattachment) | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| [get_azure_user_scripts](#getcspmazureuserscripts) | [GetCSPMAzureUserScripts](#getcspmazureuserscripts) | Return a script for customer to run in their cloud environment to grant us access to their Azure environment |
| [get_gcp_account](#getcspmcgpaccount) | [GetCSPMCGPAccount](#getcspmcgpaccount) | Returns information about the current status of an GCP account. |
| [create_gcp_account](#createcspmgcpaccount) | [CreateCSPMGCPAccount](#createcspmgcpaccount) | Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access. |
| [get_gcp_user_scripts_attachment](#getcspmgcpuserscriptsattachment) | [GetCSPMGCPUserScriptsAttachment](#getcspmgcpuserscriptsattachment) | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |
| [get_gcp_user_scripts](#getcspmgcpuserscripts) | [GetCSPMGCPUserScripts](#getcspmgcpuserscripts) | Return a script for customer to run in their cloud environment to grant us access to their GCP environment |


### GetCSPMAzureAccount
Return information about Azure account registration

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | SubscriptionIDs of accounts to select for this status operation. If this is empty then all accounts are returned. |
| | __scan_type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_azure_account(scan_type="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCSPMAzureAccount(scan_type="string", ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "scan-type": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetCSPMAzureAccount", parameters=PARAMS, ids=id_list)
print(response)
```

### CreateCSPMAzureAccount
Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_azure_account(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateCSPMAzureAccount(body=BODY)
print(response)

```

##### Uber class example

```python3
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

### UpdateCSPMAzureAccountClientID
Update an Azure service account in our system by with the user-created client_id created with the public key we've provided

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | ClientID to use for the Service Principal associated with the customer's Azure account |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.update_azure_account_client_id(id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.UpdateCSPMAzureAccountClientID(id="string")
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string"
}

response = falcon.command("UpdateCSPMAzureAccountClientID", parameters=PARAMS)
print(response)
```

### GetCSPMAzureUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment

#### Content-Type
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_azure_user_scripts_attachment()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetCSPMAzureUserScriptsAttachment()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMAzureUserScriptsAttachment")
print(response)
```

### GetCSPMAzureUserScripts
Return a script for customer to run in their cloud environment to grant us access to their Azure environment

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_azure_user_scripts()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetCSPMAzureUserScripts()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMAzureUserScripts")
print(response)
```

### GetCSPMCGPAccount
Returns information about the current status of an GCP account.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __scan_type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __ids__ | query | array (_string_) | Parent IDs of accounts |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_gcp_account(scan_type="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCSPMCGPAccount(scan_type="string", ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "scan-type": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetCSPMCGPAccount", parameters=PARAMS, ids=id_list)
print(response)
```

### CreateCSPMGCPAccount
Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_gcp_account(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateCSPMGCPAccount(body=BODY)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("CreateCSPMGCPAccount", body=BODY)
print(response)
```

### GetCSPMGCPUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment

#### Content-Type
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_gcp_user_scripts_attachment()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetCSPMGCPUserScriptsAttachment()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMGCPUserScriptsAttachment")
print(response)
```

### GetCSPMGCPUserScripts
Return a script for customer to run in their cloud environment to grant us access to their GCP environment

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.get_gcp_user_scripts()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.d4c_registration import D4CRegistration

falcon = D4CRegistration(client_id="API_CLIENT_ID_HERE",
                         client_secret="API_CLIENT_SECRET_HERE"
                         )

response = falcon.GetCSPMGCPUserScripts()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetCSPMGCPUserScripts")
print(response)
```

