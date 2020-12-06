# installation-tokens
## audit-events-read
Gets the details of one or more audit events by id.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | IDs of audit events to retrieve details for |
## customer-settings-read
Check current installation token settings.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
## tokens-read
Gets the details of one or more tokens by id.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __ids__ | query | array (_string_) | IDs of tokens to retrieve details for |
## tokens-create
Creates a token.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 
## tokens-delete
Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The token ids to delete. |
## tokens-update
Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | The token ids to update. |
| :white_check_mark: | __body__ | body | _string_ 
## audit-events-query
Search for audit events by providing an FQL filter and paging details.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. |
| | __limit__ | query | _integer_ | The maximum records to return. [1-1000]. Defaults to 50. |
| | __sort__ | query | _string_ | The property to sort by (e.g. timestamp.desc). |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results (e.g., `action:'token_create'`). |
## tokens-query
Search for tokens by providing an FQL filter and paging details.

#### Parameters
| <sub><sup>Required</sup></sub> | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The offset to start retrieving records from. |
| | __limit__ | query | _integer_ | The maximum records to return. [1-1000]. Defaults to 50. |
| | __sort__ | query | _string_ | The property to sort by (e.g. created_timestamp.desc). |
| | __filter__ | query | _string_ | The filter expression that should be used to limit the results (e.g., `status:'valid'`). |
