![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the MSSP (Flight Control) service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[getChildren](#getchildren)__</td></tr><tr><td>PEP 8</td><td>[get_children](#getchildren)</td></tr></table> | Get link to child customer by child CID(s) |
| <table><tr><td colspan='2'>__[getCIDGroupMembersBy](#getcidgroupmembersby)__</td></tr><tr><td>PEP 8</td><td>[get_cid_group_members_by](#getcidgroupmembersby)</td></tr></table> | Get CID Group members by CID Group IDs. |
| <table><tr><td colspan='2'>__[addCIDGroupMembers](#addcidgroupmembers)__</td></tr><tr><td>PEP 8</td><td>[add_cid_group_members](#addcidgroupmembers)</td></tr></table> | Add new CID Group member. |
| <table><tr><td colspan='2'>__[deleteCIDGroupMembers](#deletecidgroupmembers)__</td></tr><tr><td>PEP 8</td><td>[delete_cid_group_members](#deletecidgroupmembers)</td></tr></table> | Delete CID Group members entry. |
| <table><tr><td colspan='2'>__[getCIDGroupById](#getcidgroupbyid)__</td></tr><tr><td>PEP 8</td><td>[get_cid_group_by_id](#getcidgroupbyid)</td></tr></table> | Get CID Group(s) by ID(s). |
| <table><tr><td colspan='2'>__[createCIDGroups](#createcidgroups)__</td></tr><tr><td>PEP 8</td><td>[create_cid_groups](#createcidgroups)</td></tr></table> | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| <table><tr><td colspan='2'>__[deleteCIDGroups](#deletecidgroups)__</td></tr><tr><td>PEP 8</td><td>[delete_cid_groups](#deletecidgroups)</td></tr></table> | Delete CID Group(s) by ID(s). |
| <table><tr><td colspan='2'>__[updateCIDGroups](#updatecidgroups)__</td></tr><tr><td>PEP 8</td><td>[update_cid_groups](#updatecidgroups)</td></tr></table> | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| <table><tr><td colspan='2'>__[getRolesByID](#getrolesbyid)__</td></tr><tr><td>PEP 8</td><td>[get_roles_by_id](#getrolesbyid)</td></tr></table> | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| <table><tr><td colspan='2'>__[addRole](#addrole)__</td></tr><tr><td>PEP 8</td><td>[add_role](#addrole)</td></tr></table> | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| <table><tr><td colspan='2'>__[deletedRoles](#deletedroles)__</td></tr><tr><td>PEP 8</td><td>[delete_roles](#deletedroles)</td></tr></table> | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| <table><tr><td colspan='2'>__[getUserGroupMembersByID](#getusergroupmembersbyid)__</td></tr><tr><td>PEP 8</td><td>[get_user_group_members_by_id](#getusergroupmembersbyid)</td></tr></table> | Get User Group members by User Group ID(s). |
| <table><tr><td colspan='2'>__[addUserGroupMembers](#addusergroupmembers)__</td></tr><tr><td>PEP 8</td><td>[add_user_group_members](#addusergroupmembers)</td></tr></table> | Add new User Group member. Maximum 500 members allowed per User Group. |
| <table><tr><td colspan='2'>__[deleteUserGroupMembers](#deleteusergroupmembers)__</td></tr><tr><td>PEP 8</td><td>[delete_user_group_members](#deleteusergroupmembers)</td></tr></table> | Delete User Group members entry. |
| <table><tr><td colspan='2'>__[getUserGroupsByID](#getusergroupsbyid)__</td></tr><tr><td>PEP 8</td><td>[get_user_groups_by_id](#getusergroupsbyid)</td></tr></table> | Get User Group by ID(s). |
| <table><tr><td colspan='2'>__[createUserGroups](#createusergroups)__</td></tr><tr><td>PEP 8</td><td>[create_user_groups](#createusergroups)</td></tr></table> | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| <table><tr><td colspan='2'>__[deleteUserGroups](#deleteusergroups)__</td></tr><tr><td>PEP 8</td><td>[delete_user_groups](#deleteusergroups)</td></tr></table> | Delete User Group(s) by ID(s). |
| <table><tr><td colspan='2'>__[updateUserGroups](#updateusergroups)__</td></tr><tr><td>PEP 8</td><td>[update_user_groups](#updateusergroups)</td></tr></table> | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| <table><tr><td colspan='2'>__[queryChildren](#querychildren)__</td></tr><tr><td>PEP 8</td><td>[query_children](#querychildren)</td></tr></table> | Query for customers linked as children |
| <table><tr><td colspan='2'>__[queryCIDGroupMembers](#querycidgroupmembers)__</td></tr><tr><td>PEP 8</td><td>[query_cid_group_members](#querycidgroupmembers)</td></tr></table> | Query a CID Groups members by associated CID. |
| <table><tr><td colspan='2'>__[queryCIDGroups](#querycidgroups)__</td></tr><tr><td>PEP 8</td><td>[query_cid_groups](#querycidgroups)</td></tr></table> | Query CID Groups. |
| <table><tr><td colspan='2'>__[queryRoles](#queryroles)__</td></tr><tr><td>PEP 8</td><td>[query_roles](#queryroles)</td></tr></table> | Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional. |
| <table><tr><td colspan='2'>__[queryUserGroupMembers](#queryusergroupmembers)__</td></tr><tr><td>PEP 8</td><td>[query_user_group_members](#queryusergroupmembers)</td></tr></table> | Query User Group member by User UUID. |
| <table><tr><td colspan='2'>__[queryUserGroups](#queryusergroups)__</td></tr><tr><td>PEP 8</td><td>[query_user_groups](#queryusergroups)</td></tr></table> | Query User Groups. |


### getChildren
Get link to child customer by child CID(s)

#### PEP8 method name
*get_children*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | CID of a child customer |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_children(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getChildren(ids=id_list)
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*get_cid_group_members_by*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID Group IDs to be searched on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_cid_group_members_by(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getCIDGroupMembersBy(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*add_cid_group_members*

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

```python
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

```python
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

#### PEP8 method name
*delete_cid_group_members*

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

```python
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

```python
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

#### PEP8 method name
*get_cid_group_by_id*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID Group IDs to be searched on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_cid_group_by_id(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getCIDGroupById(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*create_cid_groups*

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

```python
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

```python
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

#### PEP8 method name
*delete_cid_groups*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cid_group_ids__ | query | array (_string_) | CID group ids to be deleted |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.delete_cid_groups(cid_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.deleteCIDGroups(cid_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*update_cid_groups*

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

```python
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

```python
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

#### PEP8 method name
*get_roles_by_id*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | MSSP Role assignment is of the format <user_group_id>:<cid_group_id> |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_roles_by_id(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getRolesByID(ids=id_list)
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*add_role*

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

```python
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

```python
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

#### PEP8 method name
*delete_roles*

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

```python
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

```python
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

#### PEP8 method name
*get_user_group_members_by_id*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | _string_ | User Group IDs to search for |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_user_group_members_by_id(user_group_ids="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getUserGroupMembersByID(user_group_ids="string")
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*add_user_group_members*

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

```python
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

```python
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

#### PEP8 method name
*delete_user_group_members*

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

```python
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

```python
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

#### PEP8 method name
*get_user_groups_by_id*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | array (_string_) | User Group IDs to search for |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.get_user_groups_by_id(user_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.getUserGroupsByID(user_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*create_user_groups*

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

```python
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

```python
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

#### PEP8 method name
*delete_user_groups*

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __user_group_ids__ | query | array (_string_) | User Group IDs |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.delete_user_groups(user_group_ids=["string", "string"])
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.mssp import FlightControl

falcon = FlightControl(client_id="API_CLIENT_ID_HERE",
                       client_secret="API_CLIENT_SECRET_HERE"
                       )

response = falcon.deleteUserGroups(user_group_ids=["string", "string"])
print(response)

```

##### Uber class example

```python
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

#### PEP8 method name
*update_user_groups*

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

```python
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

```python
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

#### PEP8 method name
*query_children*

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

```python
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

```python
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

```python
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

#### PEP8 method name
*query_cid_group_members*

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

```python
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

```python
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

```python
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

#### PEP8 method name
*query_cid_groups*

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

```python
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

```python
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

```python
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

#### PEP8 method name
*query_roles*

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

```python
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

```python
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

```python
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

#### PEP8 method name
*query_user_group_members*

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

```python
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

```python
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

```python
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

#### PEP8 method name
*query_user_groups*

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

```python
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

```python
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

```python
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

