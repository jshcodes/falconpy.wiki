![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)
# Using the MSSP (Flight Control) service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-X%20No-red.svg)
## Table of Contents
| API Function | Description |
| :--- | :--- |
| [getChildren](#getchildren) | Get link to child customer by child CID(s) |
| [getCIDGroupMembersBy](#getcidgroupmembersby) | Get CID Group members by CID Group IDs. |
| [addCIDGroupMembers](#addcidgroupmembers) | Add new CID Group member. |
| [deleteCIDGroupMembers](#deletecidgroupmembers) | Delete CID Group members entry. |
| [getCIDGroupById](#getcidgroupbyid) | Get CID Group(s) by ID(s). |
| [createCIDGroups](#createcidgroups) | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| [deleteCIDGroups](#deletecidgroups) | Delete CID Group(s) by ID(s). |
| [updateCIDGroups](#updatecidgroups) | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| [getRolesByID](#getrolesbyid) | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| [addRole](#addrole) | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| [deletedRoles](#deletedroles) | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| [getUserGroupMembersByID](#getusergroupmembersbyid) | Get User Group members by User Group ID(s). |
| [addUserGroupMembers](#addusergroupmembers) | Add new User Group member. Maximum 500 members allowed per User Group. |
| [deleteUserGroupMembers](#deleteusergroupmembers) | Delete User Group members entry. |
| [getUserGroupsByID](#getusergroupsbyid) | Get User Group by ID(s). |
| [createUserGroups](#createusergroups) | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| [deleteUserGroups](#deleteusergroups) | Delete User Group(s) by ID(s). |
| [updateUserGroups](#updateusergroups) | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| [queryChildren](#querychildren) | Query for customers linked as children |
| [queryCIDGroupMembers](#querycidgroupmembers) | Query a CID Groups members by associated CID. |
| [queryCIDGroups](#querycidgroups) | Query CID Groups. |
| [queryRoles](#queryroles) | Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional. |
| [queryUserGroupMembers](#queryusergroupmembers) | Query User Group member by User UUID. |
| [queryUserGroups](#queryusergroups) | Query User Groups. |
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

IDS = 'ID1,ID2,ID3'

response = falcon.command('getChildren', ids=IDS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'cid_group_ids': [
       'string',
       'string'
    ]
}

response = falcon.command('getCIDGroupMembersBy', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('addCIDGroupMembers', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('deleteCIDGroupMembers', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'cid_group_ids': [
       'string',
       'string'
    ]
}

response = falcon.command('getCIDGroupById', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('createCIDGroups', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'cid_group_ids': [
       'string',
       'string'
    ]
}

response = falcon.command('deleteCIDGroups', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('updateCIDGroups', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

IDS = 'ID1,ID2,ID3'

response = falcon.command('getRolesByID', ids=IDS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('addRole', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('deletedRoles', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'user_group_ids': 'string'
}

response = falcon.command('getUserGroupMembersByID', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('addUserGroupMembers', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('deleteUserGroupMembers', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'user_group_ids': [
       'string',
       'string'
    ]
}

response = falcon.command('getUserGroupsByID', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('createUserGroups', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'user_group_ids': [
       'string',
       'string'
    ]
}

response = falcon.command('deleteUserGroups', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

BODY = {
    'Body Payload': 'See body description above'
}

response = falcon.command('updateUserGroups', body=BODY)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryChildren', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'cid': 'string',
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryCIDGroupMembers', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'name': 'string',
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryCIDGroups', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'user_group_id': 'string',
    'cid_group_id': 'string',
    'role_id': 'string',
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryRoles', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'user_uuid': 'string',
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryUserGroupMembers', parameters=PARAMS)
print(response)
falcon.deauthenticate()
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
##### Uber class example
```python
from falconpy import api_complete as FalconSDK

falcon = FalconSDK.APIHarness(creds={
      'client_id': falcon_client_id,
      'client_secret': falcon_client_secret
   }
)

PARAMS = {
    'name': 'string',
    'sort': 'string',
    'offset': integer,
    'limit': integer
}

response = falcon.command('queryUserGroups', parameters=PARAMS)
print(response)
falcon.deauthenticate()
```
