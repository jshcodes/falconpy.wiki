# d4c-registration
## GetCSPMAzureAccount
Return information about Azure account registration

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | SubscriptionIDs of accounts to select for this status operation. If this is empty then all accounts are returned. |
| | __scan-type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
## CreateCSPMAzureAccount
Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
## UpdateCSPMAzureAccountClientID
Update an Azure service account in our system by with the user-created client_id created with the public key we've provided

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | ClientID to use for the Service Principal associated with the customer's Azure account |
## GetCSPMAzureUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
## GetCSPMAzureUserScripts
Return a script for customer to run in their cloud environment to grant us access to their Azure environment

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
## GetCSPMCGPAccount
Returns information about the current status of an GCP account.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __scan-type__ | query | _string_ | Type of scan, dry or full, to perform on selected accounts |
| | __ids__ | query | array (_string_) | Parent IDs of accounts |
## CreateCSPMGCPAccount
Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
## GetCSPMGCPUserScriptsAttachment
Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
## GetCSPMGCPUserScripts
Return a script for customer to run in their cloud environment to grant us access to their GCP environment

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
