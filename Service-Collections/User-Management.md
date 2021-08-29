![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the User Management service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_roles](#getroles) | [GetRoles](#getroles) | Get info about a role |
| [grant_user_role_ids](#grantuserroleids) | [GrantUserRoleIds](#grantuserroleids) | Assign one or more roles to a user |
| [revoke_user_role_ids](#revokeuserroleids) | [RevokeUserRoleIds](#revokeuserroleids) | Revoke one or more roles from a user |
| [get_available_role_ids](#getavailableroleids) | [GetAvailableRoleIds](#getavailableroleids) | Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| [get_user_role_ids](#getuserroleids) | [GetUserRoleIds](#getuserroleids) | Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| [retrieve_user](#retrieveuser) | [RetrieveUser](#retrieveuser) | Get info about a user |
| [create_user](#createuser) | [CreateUser](#createuser) | Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1 |
| [delete_user](#deleteuser) | [DeleteUser](#deleteuser) | Delete a user permanently |
| [update_user](#updateuser) | [UpdateUser](#updateuser) | Modify an existing user's first or last name |
| [retrieve_emails_by_cid](#retrieveemailsbycid) | [RetrieveEmailsByCID](#retrieveemailsbycid) | List the usernames (usually an email address) for all users in your customer account |
| [retrieve_user_uuids_by_cid](#retrieveuseruuidsbycid) | [RetrieveUserUUIDsByCID](#retrieveuseruuidsbycid) | List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`. |
| [retrieve_user_uuid](#retrieveuseruuid) | [RetrieveUserUUID](#retrieveuseruuid) | Get a user's ID by providing a username (usually an email address) |


### GetRoles
Get info about a role

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ID of a role. Find a role ID from `/customer/queries/roles/v1` or `/users/queries/roles/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_roles(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetRoles(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetRoles", ids=id_list)
print(response)
```

### GrantUserRoleIds
Assign one or more roles to a user

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :white_check_mark: | __body__ | body | _string_ | Role ID(s) of the role you want to assign |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.grant_user_role_ids(user_uuid="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.GrantUserRoleIds(user_uuid="string", body=BODY)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("GrantUserRoleIds", parameters=PARAMS, body=BODY)
print(response)
```

### RevokeUserRoleIds
Revoke one or more roles from a user

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :white_check_mark: | __ids__ | query | array (_string_) | One or more role IDs to revoke. Find a role's ID from `/users/queries/roles/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.revoke_user_role_ids(user_uuid="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RevokeUserRoleIds(user_uuid="string", ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RevokeUserRoleIds", parameters=PARAMS, ids=id_list)
print(response)
```

### GetAvailableRoleIds
Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_available_role_ids()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetAvailableRoleIds()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetAvailableRoleIds")
print(response)
```

### GetUserRoleIds
Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_user_role_ids(user_uuid="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetUserRoleIds(user_uuid="string")
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string"
}

response = falcon.command("GetUserRoleIds", parameters=PARAMS)
print(response)
```

### RetrieveUser
Get info about a user

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | ID of a user. Find a user's ID from `/users/entities/user/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.retrieve_user(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RetrieveUser(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RetrieveUser", ids=id_list)
print(response)
```

### CreateUser
Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Attributes for this user. `uid` (required) is the user's email address, which is their username in Falcon.  Optional attributes:  <ul><li>`firstName`</li><li>`lastName`</li><li>`password`</li></ul>  As a best practice, we recommend omitting `password`. If single sign-on is enabled for your customer account, the `password` attribute is ignored. If single sign-on is not enabled, we send a user activation request to their email address when you create the user with no `password`. The user should use the activation email to set their own password. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_user(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateUser(body=BODY)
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

response = falcon.command("CreateUser", body=BODY)
print(response)
```

### DeleteUser
Delete a user permanently

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.delete_user(user_uuid="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.DeleteUser(user_uuid="string")
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string"
}

response = falcon.command("DeleteUser", parameters=PARAMS)
print(response)
```

### UpdateUser
Modify an existing user's first or last name

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :white_check_mark: | __body__ | body | _string_ | Attributes for this user. All attributes (shown below) are optional. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_user(user_uuid="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateUser(user_uuid="string", body=BODY)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("UpdateUser", parameters=PARAMS, body=BODY)
print(response)
```

### RetrieveEmailsByCID
List the usernames (usually an email address) for all users in your customer account

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.retrieve_emails_by_cid()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.RetrieveEmailsByCID()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("RetrieveEmailsByCID")
print(response)
```

### RetrieveUserUUIDsByCID
List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
No parameters
#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.retrieve_user_uuids_by_cid()
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.RetrieveUserUUIDsByCID()
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("RetrieveUserUUIDsByCID")
print(response)
```

### RetrieveUserUUID
Get a user's ID by providing a username (usually an email address)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __uid__ | query | array (_string_) | A username. This is usually the user's email address, but may vary based on your configuration. |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.retrieve_user_uuid(uid=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.user_management import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.RetrieveUserUUID(uid=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "uid": [
       "string",
       "string"
    ]
}

response = falcon.command("RetrieveUserUUID", parameters=PARAMS)
print(response)
```

