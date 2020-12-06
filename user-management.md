# user-management
## GetRoles
Get info about a role

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | ID of a role. Find a role ID from `/customer/queries/roles/v1` or `/users/queries/roles/v1`. |
## GrantUserRoleIds
Assign one or more roles to a user

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :ballot_box_with_check: | __body__ | body | _string_ | Role ID(s) of the role you want to assign |
## RevokeUserRoleIds
Revoke one or more roles from a user

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | One or more role IDs to revoke. Find a role's ID from `/users/queries/roles/v1`. |
## GetAvailableRoleIds
Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## GetUserRoleIds
Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
## RetrieveUser
Get info about a user

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
## CreateUser
Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ | Attributes for this user. `uid` (required) is the user's email address, which is their username in Falcon.  Optional attributes:  <ul><li>`firstName`</li><li>`lastName`</li><li>`password`</li></ul>  As a best practice, we recommend omitting `password`. If single sign-on is enabled for your customer account, the `password` attribute is ignored. If single sign-on is not enabled, we send a user activation request to their email address when you create the user with no `password`. The user should use the activation email to set their own password. |
## DeleteUser
Delete a user permanently

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
## UpdateUser
Modify an existing user's first or last name

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __user_uuid__ | query | _string_ | ID of a user. Find a user's ID from `/users/entities/user/v1`. |
| :ballot_box_with_check: | __body__ | body | _string_ | Attributes for this user. All attributes (shown below) are optional. |
## RetrieveEmailsByCID
List the usernames (usually an email address) for all users in your customer account

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## RetrieveUserUUIDsByCID
List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## RetrieveUserUUID
Get a user's ID by providing a username (usually an email address)

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __uid__ | query | array (_string_) | A username. This is usually the user's email address, but may vary based on your configuration. |
