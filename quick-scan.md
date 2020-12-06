# quick-scan
## GetScansAggregates
Get scans aggregations as specified via json in request body.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
## GetScans
Check the status of a volume scan. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | ID of a submitted scan |
## ScanSamples
Submit a volume of files for ml scanning. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ | Submit a batch of SHA256s for ml scanning. The samples must have been previously uploaded through `/samples/entities/samples/v3` |
## QuerySubmissionsMixin0
Find IDs for submitted scans by providing an FQL filter and paging details. Returns a set of volume IDs that match your criteria.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | Optional filter and sort criteria in the form of an FQL query. For more information about FQL queries, see [our FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | The offset to start retrieving submissions from. |
| | __limit__ | query | _integer_ | Maximum number of volume IDs to return. Max: 5000. |
| | __sort__ | query | _string_ | Sort order: `asc` or `desc`. |
