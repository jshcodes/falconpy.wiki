![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Installation Tokens service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[audit_events_read](#audit_events_read)__</td></tr><tr><td>PEP 8</td><td>[audit_events_read](#audit_events_read)</td></tr></table> | Gets the details of one or more audit events by id. |
| <table><tr><td colspan='2'>__[customer_settings_read](#customer_settings_read)__</td></tr><tr><td>PEP 8</td><td>[customer_settings_read](#customer_settings_read)</td></tr></table> | Check current installation token settings. |
| <table><tr><td colspan='2'>__[tokens_read](#tokens_read)__</td></tr><tr><td>PEP 8</td><td>[tokens_read](#tokens_read)</td></tr></table> | Gets the details of one or more tokens by id. |
| <table><tr><td colspan='2'>__[tokens_create](#tokens_create)__</td></tr><tr><td>PEP 8</td><td>[tokens_create](#tokens_create)</td></tr></table> | Creates a token. |
| <table><tr><td colspan='2'>__[tokens_delete](#tokens_delete)__</td></tr><tr><td>PEP 8</td><td>[tokens_delete](#tokens_delete)</td></tr></table> | Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead. |
| <table><tr><td colspan='2'>__[tokens_update](#tokens_update)__</td></tr><tr><td>PEP 8</td><td>[tokens_update](#tokens_update)</td></tr></table> | Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore. |
| <table><tr><td colspan='2'>__[audit_events_query](#audit_events_query)__</td></tr><tr><td>PEP 8</td><td>[audit_events_query](#audit_events_query)</td></tr></table> | Search for audit events by providing an FQL filter and paging details. |
| <table><tr><td colspan='2'>__[tokens_query](#tokens_query)__</td></tr><tr><td>PEP 8</td><td>[tokens_query](#tokens_query)</td></tr></table> | Search for tokens by providing an FQL filter and paging details. |


### audit_events_read
Gets the details of one or more audit events by id.

#### PEP8 method name
*audit_events_read*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | IDs of audit events to retrieve details for |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.audit_events_read(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("audit_events_read", ids=id_list)
print(response)

```

### customer_settings_read
Check current installation token settings.

#### PEP8 method name
*customer_settings_read*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.customer_settings_read()
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("customer_settings_read")
print(response)

```

### tokens_read
Gets the details of one or more tokens by id.

#### PEP8 method name
*tokens_read*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | IDs of tokens to retrieve details for |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.tokens_read(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("tokens_read", ids=id_list)
print(response)

```

### tokens_create
Creates a token.

#### PEP8 method name
*tokens_create*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.tokens_create(body=BODY)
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

response = falcon.command("tokens_create", body=BODY)
print(response)

```

### tokens_delete
Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead.

#### PEP8 method name
*tokens_delete*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The token ids to delete. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.tokens_delete(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("tokens_delete", ids=id_list)
print(response)

```

### tokens_update
Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore.

#### PEP8 method name
*tokens_update*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The token ids to update. |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

BODY = {
    "Body Payload": "See body description above"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.tokens_update(body=BODY, ids=id_list)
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

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("tokens_update", body=BODY, ids=id_list)
print(response)

```

### audit_events_query
Search for audit events by providing an FQL filter and paging details.

#### PEP8 method name
*audit_events_query*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. |
| | __limit__ | query | _integer_ | The maximum records to return. [1-1000]. Defaults to 50. |
| | __sort__ | query | _string_ | The property to sort by (e.g. timestamp.desc). |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results (e.g., `action:'token_create'`). |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.audit_events_query(offset=integer,
                                     limit=integer,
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
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("audit_events_query", parameters=PARAMS)
print(response)

```

### tokens_query
Search for tokens by providing an FQL filter and paging details.

#### PEP8 method name
*tokens_query*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. |
| | __limit__ | query | _integer_ | The maximum records to return. [1-1000]. Defaults to 50. |
| | __sort__ | query | _string_ | The property to sort by (e.g. created_timestamp.desc). |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results (e.g., `status:'valid'`). |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy.installation_tokens import InstallationTokens

falcon = InstallationTokens(client_id="API_CLIENT_ID_HERE",
                            client_secret="API_CLIENT_SECRET_HERE"
                            )

response = falcon.tokens_query(offset=integer,
                               limit=integer,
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
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("tokens_query", parameters=PARAMS)
print(response)

```

