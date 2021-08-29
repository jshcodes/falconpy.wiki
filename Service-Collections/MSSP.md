![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the MSSP (Flight Control) service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Method | Operation ID | Description |
| :--- | :--- | :--- |
| [get_children](#getchildren) | [getChildren](#getchildren) | Get link to child customer by child CID(s) |
| [get_cid_group_members_by](#getcidgroupmembersby) | [getCIDGroupMembersBy](#getcidgroupmembersby) | Get CID Group members by CID Group IDs. |
| [add_cid_group_members](#addcidgroupmembers) | [addCIDGroupMembers](#addcidgroupmembers) | Add new CID Group member. |
| [delete_cid_group_members](#deletecidgroupmembers) | [deleteCIDGroupMembers](#deletecidgroupmembers) | Delete CID Group members entry. |
| [get_cid_group_by_id](#getcidgroupbyid) | [getCIDGroupById](#getcidgroupbyid) | Get CID Group(s) by ID(s). |
| [create_cid_groups](#createcidgroups) | [createCIDGroups](#createcidgroups) | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| [delete_cid_groups](#deletecidgroups) | [deleteCIDGroups](#deletecidgroups) | Delete CID Group(s) by ID(s). |
| [update_cid_groups](#updatecidgroups) | [updateCIDGroups](#updatecidgroups) | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| [get_roles_by_id](#getrolesbyid) | [getRolesByID](#getrolesbyid) | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| [add_role](#addrole) | [addRole](#addrole) | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| [delete_roles](#deletedroles) | [deletedRoles](#deletedroles) | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| [get_user_group_members_by_id](#getusergroupmembersbyid) | [getUserGroupMembersByID](#getusergroupmembersbyid) | Get User Group members by User Group ID(s). |
| [add_user_group_members](#addusergroupmembers) | [addUserGroupMembers](#addusergroupmembers) | Add new User Group member. Maximum 500 members allowed per User Group. |
| [delete_user_group_members](#deleteusergroupmembers) | [deleteUserGroupMembers](#deleteusergroupmembers) | Delete User Group members entry. |
| [get_user_groups_by_id](#getusergroupsbyid) | [getUserGroupsByID](#getusergroupsbyid) | Get User Group by ID(s). |
| [create_user_groups](#createusergroups) | [createUserGroups](#createusergroups) | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| [delete_user_groups](#deleteusergroups) | [deleteUserGroups](#deleteusergroups) | Delete User Group(s) by ID(s). |
| [update_user_groups](#updateusergroups) | [updateUserGroups](#updateusergroups) | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| [query_children](#querychildren) | [queryChildren](#querychildren) | Query for customers linked as children |
| [query_cid_group_members](#querycidgroupmembers) | [queryCIDGroupMembers](#querycidgroupmembers) | Query a CID Groups members by associated CID. |
| [query_cid_groups](#querycidgroups) | [queryCIDGroups](#querycidgroups) | Query CID Groups. |
| [query_roles](#queryroles) | [queryRoles](#queryroles) | Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional. |
| [query_user_group_members](#queryusergroupmembers) | [queryUserGroupMembers](#queryusergroupmembers) | Query User Group member by User UUID. |
| [query_user_groups](#queryusergroups) | [queryUserGroups](#queryusergroups) | Query User Groups. |


### getChildren
Get link to child customer by child CID(s)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | CID of a child customer |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_children(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getChildren(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getChildren", ids=id_list)
print(response)
```

### getCIDGroupMembersBy
Get CID Group members by CID Group IDs.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID Group IDs to be searched on |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_cid_group_members_by(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getCIDGroupMembersBy(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cid_group_ids": [
       "string",
       "string"
    ]
}

response = falcon.command("getCIDGroupMembersBy", parameters=PARAMS)
print(response)
```

### addCIDGroupMembers
Add new CID Group member.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.add_cid_group_members(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.addCIDGroupMembers(body=BODY)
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

response = falcon.command("addCIDGroupMembers", body=BODY)
print(response)
```

### deleteCIDGroupMembers
Delete CID Group members entry.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.delete_cid_group_members(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.deleteCIDGroupMembers(body=BODY)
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

response = falcon.command("deleteCIDGroupMembers", body=BODY)
print(response)
```

### getCIDGroupById
Get CID Group(s) by ID(s).

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID Group IDs to be searched on |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_cid_group_by_id(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getCIDGroupById(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cid_group_ids": [
       "string",
       "string"
    ]
}

response = falcon.command("getCIDGroupById", parameters=PARAMS)
print(response)
```

### createCIDGroups
Create new CID Group(s). Maximum 500 CID Group(s) allowed.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_cid_groups(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createCIDGroups(body=BODY)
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

response = falcon.command("createCIDGroups", body=BODY)
print(response)
```

### deleteCIDGroups
Delete CID Group(s) by ID(s).

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID group ids to be deleted |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.delete_cid_groups(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.deleteCIDGroups(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cid_group_ids": [
       "string",
       "string"
    ]
}

response = falcon.command("deleteCIDGroups", parameters=PARAMS)
print(response)
```

### updateCIDGroups
Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_cid_groups(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateCIDGroups(body=BODY)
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

response = falcon.command("updateCIDGroups", body=BODY)
print(response)
```

### getRolesByID
Get MSSP Role assignment(s). MSSP Role assignment is of the format :.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | MSSP Role assignment is of the format <user_group_id>:<cid_group_id> |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_roles_by_id(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getRolesByID(ids=id_list)
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getRolesByID", ids=id_list)
print(response)
```

### addRole
Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. 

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.add_role(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.addRole(body=BODY)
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

response = falcon.command("addRole", body=BODY)
print(response)
```

### deletedRoles
Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified).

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.delete_roles(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.deletedRoles(body=BODY)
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

response = falcon.command("deletedRoles", body=BODY)
print(response)
```

### getUserGroupMembersByID
Get User Group members by User Group ID(s).

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | _string_ | User Group IDs to search for |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_user_group_members_by_id(user_group_ids="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getUserGroupMembersByID(user_group_ids="string")
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_group_ids": "string"
}

response = falcon.command("getUserGroupMembersByID", parameters=PARAMS)
print(response)
```

### addUserGroupMembers
Add new User Group member. Maximum 500 members allowed per User Group.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.add_user_group_members(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.addUserGroupMembers(body=BODY)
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

response = falcon.command("addUserGroupMembers", body=BODY)
print(response)
```

### deleteUserGroupMembers
Delete User Group members entry.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.delete_user_group_members(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.deleteUserGroupMembers(body=BODY)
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

response = falcon.command("deleteUserGroupMembers", body=BODY)
print(response)
```

### getUserGroupsByID
Get User Group by ID(s).

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | array (_string_) | User Group IDs to search for |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_user_groups_by_id(user_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getUserGroupsByID(user_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_group_ids": [
       "string",
       "string"
    ]
}

response = falcon.command("getUserGroupsByID", parameters=PARAMS)
print(response)
```

### createUserGroups
Create new User Group(s). Maximum 500 User Group(s) allowed per customer.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_user_groups(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.createUserGroups(body=BODY)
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

response = falcon.command("createUserGroups", body=BODY)
print(response)
```

### deleteUserGroups
Delete User Group(s) by ID(s).

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | array (_string_) | User Group IDs |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.delete_user_groups(user_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.deleteUserGroups(user_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_group_ids": [
       "string",
       "string"
    ]
}

response = falcon.command("deleteUserGroups", parameters=PARAMS)
print(response)
```

### updateUserGroups
Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected.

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
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_user_groups(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.updateUserGroups(body=BODY)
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

response = falcon.command("updateUserGroups", body=BODY)
print(response)
```

### queryChildren
Query for customers linked as children

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_children(sort="string",
                                 offset=integer,
                                 limit=integer
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryChildren(sort="string",
                                offset=integer,
                                limit=integer
                                )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryChildren", parameters=PARAMS)
print(response)
```

### queryCIDGroupMembers
Query a CID Groups members by associated CID.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid__ | query | _string_ | CID to lookup associated CID group ID |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return id |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_cid_group_members(cid="string",
                                          sort="string",
                                          offset=integer,
                                          limit=integer
                                          )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryCIDGroupMembers(cid="string",
                                       sort="string",
                                       offset=integer,
                                       limit=integer
                                       )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cid": "string",
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryCIDGroupMembers", parameters=PARAMS)
print(response)
```

### queryCIDGroups
Query CID Groups.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __name__ | query | _string_ | Name to lookup groups for |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_cid_groups(name="string",
                                   sort="string",
                                   offset=integer,
                                   limit=integer
                                   )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryCIDGroups(name="string",
                                 sort="string",
                                 offset=integer,
                                 limit=integer
                                 )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "name": "string",
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryCIDGroups", parameters=PARAMS)
print(response)
```

### queryRoles
Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __user_group_id__ | query | _string_ | User Group ID to fetch MSSP role for |
| | __cid_group_id__ | query | _string_ | CID Group ID to fetch MSSP role for |
| | __role_id__ | query | _string_ | Role ID to fetch MSSP role for |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_roles(user_group_id="string",
                              cid_group_id="string",
                              role_id="string",
                              sort="string",
                              offset=integer,
                              limit=integer
                              )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryRoles(user_group_id="string",
                             cid_group_id="string",
                             role_id="string",
                             sort="string",
                             offset=integer,
                             limit=integer
                             )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_group_id": "string",
    "cid_group_id": "string",
    "role_id": "string",
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryRoles", parameters=PARAMS)
print(response)
```

### queryUserGroupMembers
Query User Group member by User UUID.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_uuid__ | query | _string_ | User UUID to lookup associated user group ID |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_user_group_members(user_uuid="string",
                                           sort="string",
                                           offset=integer,
                                           limit=integer
                                           )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryUserGroupMembers(user_uuid="string",
                                        sort="string",
                                        offset=integer,
                                        limit=integer
                                        )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "user_uuid": "string",
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryUserGroupMembers", parameters=PARAMS)
print(response)
```

### queryUserGroups
Query User Groups.

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __name__ | query | _string_ | Name to lookup groups for |
| | __sort__ | query | _string_ | The sort expression used to sort the results |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids |
| | __limit__ | query | _integer_ | Number of ids to return |

#### Usage

##### Service class example (PEP8 syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.query_user_groups(name="string",
                                    sort="string",
                                    offset=integer,
                                    limit=integer
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python3
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.queryUserGroups(name="string",
                                  sort="string",
                                  offset=integer,
                                  limit=integer
                                  )
print(response)

```

##### Uber class example

```python3
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "name": "string",
    "sort": "string",
    "offset": integer,
    "limit": integer
}

response = falcon.command("queryUserGroups", parameters=PARAMS)
print(response)
```

