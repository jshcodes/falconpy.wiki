![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the User Management service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.1.1-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/user_management)

> This service collection has [code examples](https://github.com/CrowdStrike/falconpy/tree/main/samples/user_management) posted to the repository.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetRoles](#getroles)__</td></tr><tr><td>PEP 8</td><td>[get_roles](#getroles)</td></tr></table> | Get info about a role |
| <table><tr><td colspan='2'>__[GrantUserRoleIds](#grantuserroleids)__</td></tr><tr><td>PEP 8</td><td>[grant_user_role_ids](#grantuserroleids)</td></tr></table> | Assign one or more roles to a user |
| <table><tr><td colspan='2'>__[RevokeUserRoleIds](#revokeuserroleids)__</td></tr><tr><td>PEP 8</td><td>[revoke_user_role_ids](#revokeuserroleids)</td></tr></table> | Revoke one or more roles from a user |
| <table><tr><td colspan='2'>__[GetAvailableRoleIds](#getavailableroleids)__</td></tr><tr><td>PEP 8</td><td>[get_available_role_ids](#getavailableroleids)</td></tr></table> | Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to [GetRoles](#getroles). |
| <table><tr><td colspan='2'>__[GetUserRoleIds](#getuserroleids)__</td></tr><tr><td>PEP 8</td><td>[get_user_role_ids](#getuserroleids)</td></tr></table> | Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to [GetRoles](#getroles). |
| <table><tr><td colspan='2'>__[RetrieveUser](#retrieveuser)__</td></tr><tr><td>PEP 8</td><td>[retrieve_user](#retrieveuser)</td></tr></table> | Get info about a user |
| <table><tr><td colspan='2'>__[CreateUser](#createuser)__</td></tr><tr><td>PEP 8</td><td>[create_user](#createuser)</td></tr></table> | Create a new user. After creating a user, assign one or more roles with [GrantUserRoleIds](#grantuserroleids). |
| <table><tr><td colspan='2'>__[DeleteUser](#deleteuser)__</td></tr><tr><td>PEP 8</td><td>[delete_user](#deleteuser)</td></tr></table> | Delete a user permanently |
| <table><tr><td colspan='2'>__[UpdateUser](#updateuser)__</td></tr><tr><td>PEP 8</td><td>[update_user](#updateuser)</td></tr></table> | Modify an existing user's first or last name |
| <table><tr><td colspan='2'>__[RetrieveEmailsByCID](#retrieveemailsbycid)__</td></tr><tr><td>PEP 8</td><td>[retrieve_emails_by_cid](#retrieveemailsbycid)</td></tr></table> | List the usernames (usually an email address) for all users in your customer account |
| <table><tr><td colspan='2'>__[RetrieveUserUUIDsByCID](#retrieveuseruuidsbycid)__</td></tr><tr><td>PEP 8</td><td>[retrieve_user_uuids_by_cid](#retrieveuseruuidsbycid)</td></tr></table> | List user IDs for all users in your customer account. For more information on each user, provide the user ID to [RetrieveUser](#retrieveuser). |
| <table><tr><td colspan='2'>__[RetrieveUserUUID](#retrieveuseruuid)__</td></tr><tr><td>PEP 8</td><td>[retrieve_user_uuid](#retrieveuseruuid)</td></tr></table> | Get a user's ID by providing a username (usually an email address) |


### GetRoles
Get info about a role

#### PEP8 method name
*get_roles*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_
    
#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="100"> | query | _string_ or _list of strings_ | ID of a role. Find a role ID from [GetAvailableRoleIds](#getavailableroleids) or [GetUserRoleIds](#getuserroleids). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_roles(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetRoles(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetRoles", ids=id_list)
print(response)

```

### GrantUserRoleIds
Assign one or more roles to a user

#### PEP8 method name
*grant_user_role_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _string_ | Role ID(s) of the role you want to assign. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __role_ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ or _list of strings_ | Role ID(s) of the role you want to assign. Can also use the keyword `roleIds`. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ | ID of a user. Find a user's ID using [RetrieveUserUUID](#retrieveuseruuid). |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.grant_user_role_ids(user_uuid="string", role_ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GrantUserRoleIds(user_uuid="string", role_ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "roleIds": [
        "string"
    ]
}

response = falcon.command("GrantUserRoleIds", user_uuid="string", body=BODY)
print(response)

```

### RevokeUserRoleIds
Revoke one or more roles from a user

#### PEP8 method name
*revoke_user_role_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more role IDs to revoke. Find a role's ID using [GetAvailableRoleIds](#getavailableroleids). |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ | ID of a user. Find a user's ID using [RetrieveUserUUID](#retrieveuseruuid). |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.revoke_user_role_ids(user_uuid="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RevokeUserRoleIds(user_uuid="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RevokeUserRoleIds", user_uuid="string", ids=id_list)
print(response)

```

### GetAvailableRoleIds
Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to [GetRoles](#getroles).

#### PEP8 method name
*get_available_role_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_available_role_ids()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetAvailableRoleIds()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetAvailableRoleIds")
print(response)

```

### GetUserRoleIds
Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to [GetRoles](#getroles).

#### PEP8 method name
*get_user_role_ids*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ | ID of a user. Find a user's ID using [RetrieveUserUUID](#retrieveuseruuid). |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.get_user_role_ids(user_uuid="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.GetUserRoleIds(user_uuid="string")
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("GetUserRoleIds", user_uuid="string")
print(response)

```

### RetrieveUser
Get info about a user

#### PEP8 method name
*retrieve_user*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ID of a user. Find a user's ID using [RetrieveUserUUID](#retrieveuseruuid). |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.retrieve_user(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RetrieveUser(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RetrieveUser", ids=id_list)
print(response)

```

### CreateUser
Create a new user. After creating a user, assign one or more roles with [GrantUserRoleIds](#grantuserroleids).

#### PEP8 method name
*create_user*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="350"> | body | _string_ | Attributes for this user. `uid` (required) is the user's email address, which is their username in Falcon.  Optional attributes:  <ul><li>`firstName`</li><li>`lastName`</li><li>`password`</li></ul>  As a best practice, we recommend omitting `password`. If single sign-on is enabled for your customer account, the `password` attribute is ignored. If single sign-on is not enabled, we send a user activation request to their email address when you create the user with no `password`. The user should use the activation email to set their own password. |
| __first_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | First name of the user. (Can also use the keyword firstName.) |
| __last_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | Last name of the user. (Can also use the keyword lastName.) |
| __password__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | Assigned password. String.<BR/><BR/>As a best practice, we recommend ommitting password. If single sign-on is enabled for your customer account, the password attribute is ignored. If single sign-on is not enabled, we send a user activation request to their email address when you create the user with no password. The user should use the activation email to set their own password. |
| __uid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | The user's email address, which will be the assigned username. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.create_user(first_name="string",
                              last_name="string",
                              uid="username@domain.com"
                              )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.CreateUser(first_name="string",
                             last_name="string",
                             uid="username@domain.com"
                             )
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "firstName": "string",
    "lastName": "string",
    "password": "string",
    "uid": "username@domain.com"
}

response = falcon.command("CreateUser", body=BODY)
print(response)

```

### DeleteUser
Delete a user permanently

#### PEP8 method name
*delete_user*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ | ID of a user. Find a user's ID using [RetrieveUserUUID](#retrieveuseruuid). |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.delete_user(user_uuid="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.DeleteUser(user_uuid="string")
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("DeleteUser", user_uuid="string")
print(response)

```

### UpdateUser
Modify an existing user's first or last name

#### PEP8 method name
*update_user*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format. |
| __first_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | First name of the user. (Can also use the keyword firstName.) |
| __last_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="50"> | body | _string_ | Last name of the user. (Can also use the keyword lastName.) |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ | The user ID to modify. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.update_user(user_uuid="string",
                             first_name="string",
                             last_name="string"
                             )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.UpdateUser(user_uuid="string",
                             first_name="string",
                             last_name="string"
                             )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "firstName": "string",
    "lastName": "string"
}

response = falcon.command("UpdateUser", user_uuid="string", body=BODY)
print(response)
```

### RetrieveEmailsByCID
List the usernames (usually an email address) for all users in your customer account

#### PEP8 method name
*retrieve_emails_by_cid*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.retrieve_emails_by_cid()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.RetrieveEmailsByCID()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("RetrieveEmailsByCID")
print(response)

```

### RetrieveUserUUIDsByCID
List user IDs for all users in your customer account. For more information on each user, provide the user ID to [RetrieveUser](#retrieveuser).

#### PEP8 method name
*retrieve_user_uuids_by_cid*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.retrieve_user_uuids_by_cid()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

response = falcon.RetrieveUserUUIDsByCID()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

response = falcon.command("RetrieveUserUUIDsByCID")
print(response)

```

### RetrieveUserUUID
Get a user's ID by providing a username (usually an email address)

#### PEP8 method name
*retrieve_user_uuid*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __uid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="50"> | query | _string_ or _list of strings_ | List of User names to retrieve. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )
id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.retrieve_user_uuid(uid=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import UserManagement

falcon = UserManagement(client_id="API_CLIENT_ID_HERE",
                        client_secret="API_CLIENT_SECRET_HERE"
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RetrieveUserUUID(uid=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RetrieveUserUUID", uid=id_list)
print(response)

```

