# cloud-connect-aws
## QueryAWSAccounts
Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500]. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __sort__ | query | _string_ | The property to sort by (e.g. alias.desc or state.asc) |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
## GetAWSSettings
Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
## GetAWSAccounts
Retrieve a set of AWS Accounts by specifying their IDs

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to retrieve details |
## ProvisionAWSAccounts
Provision AWS Accounts by specifying details about the accounts to provision

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __mode__ | query | _string_ | Mode for provisioning. Allowed values are `manual` or `cloudformation`. Defaults to manual if not defined. |
| :white_check_mark: | __body__ | body | _string_ 
## DeleteAWSAccounts
Delete a set of AWS Accounts by specifying their IDs

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to remove |
## UpdateAWSAccounts
Update AWS Accounts by specifying the ID of the account and details to update

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
## CreateOrUpdateAWSSettings
Create or update Global Settings which are applicable to all provisioned AWS accounts

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
## VerifyAWSAccountAccess
Performs an Access Verification check on the specified AWS Account IDs

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of accounts to verify access on |
## QueryAWSAccountsForIDs
Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __limit__ | query | _integer_ | The maximum records to return. [1-500]. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
| | __sort__ | query | _string_ | The property to sort by (e.g. alias.desc or state.asc) |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results |
