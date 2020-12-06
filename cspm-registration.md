# cspm-registration
## GetCSPMAwsAccount
Returns information about the current status of an AWS account.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __scan-type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __ids__ | query | array (_string_) | AWS account IDs |
| | __organization-ids__ | query | array (_string_) | AWS organization IDs |
| | __status__ | query | _string_ | Account status to filter results by. |
| | __limit__ | query | _integer_ | The maximum records to return. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
## CreateCSPMAwsAccount
Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
## DeleteCSPMAwsAccount
Deletes an existing AWS account or organization in our system.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | AWS account IDs to remove |
| | __organization-ids__ | query | array (_string_) | AWS organization IDs to remove |
## GetCSPMAwsConsoleSetupURLs
Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## GetCSPMAwsAccountScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## GetCSPMAzureAccount
Return information about Azure account registration

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | SubscriptionIDs of accounts to select for this status operation. If this is empty then all accounts are returned. |
| | __scan-type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __status__ | query | _string_ | Account status to filter results by. |
| | __limit__ | query | _integer_ | The maximum records to return. Defaults to 100. |
| | __offset__ | query | _integer_ | The offset to start retrieving records from |
## CreateCSPMAzureAccount
Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
## DeleteCSPMAzureAccount
Deletes an Azure subscription from the system.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | Azure subscription IDs to remove |
## UpdateCSPMAzureAccountClientID
Update an Azure service account in our system by with the user-created client_id created with the public key we've provided

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __id__ | query | _string_ | ClientID to use for the Service Principal associated with the customer's Azure account |
| | __tenant-id__ | query | _string_ | Tenant ID to update client ID for. Required if multiple tenants are registered. |
| :ballot_box_with_check: | __body__ | body | _string_ | This is a placeholder only. Please ignore this field. |
## GetCSPMAzureUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __tenant-id__ | query | _string_ | Tenant ID to generate script for. Defaults to most recently registered tenant. |
## GetCSPMPolicy
Given a policy ID, returns detailed policy information.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | _string_ | Policy ID |
## GetCSPMPolicySettings
Returns information about current policy settings.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __service__ | query | _string_ | Service type to filter policy settings by. |
| | __policy-id__ | query | _string_ | Policy ID |
## UpdateCSPMPolicySettings
Updates a policy setting - can be used to override policy severity or to disable a policy entirely.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
## GetCSPMScanSchedule
Returns scan schedule configuration for one or more cloud platforms.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __cloud-platform__ | query | array (_string_) | Cloud Platform |
## UpdateCSPMScanSchedule
Updates scan schedule configuration for one or more cloud platforms.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
