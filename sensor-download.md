# sensor-download
## GetCombinedSensorInstallersByQuery
Get sensor installer details by provided query

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first item to return, where 0 is the latest item. Use with the limit parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The number of items to return in this response (default: 100, max: 500). Use with the offset parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort items using their properties. Common sort options include:  <ul><li>version|asc</li><li>release_date|desc</li></ul> |
| | __filter__ | query | _string_ | Filter items using a query in Falcon Query Language (FQL). An asterisk wildcard * includes all results.  Common filter options include: <ul><li>platform:"windows"</li><li>version:>"5.2"</li></ul> |
## DownloadSensorInstallerById
Download sensor installer by SHA256 ID

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __id__ | query | _string_ | SHA256 of the installer to download |
## GetSensorInstallersEntities
Get sensor installer details by provided SHA256 IDs

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | The IDs of the installers |
## GetSensorInstallersCCIDByQuery
Get CCID to use with sensor installers

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
## GetSensorInstallersByQuery
Get sensor installer IDs by provided query

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | The first item to return, where 0 is the latest item. Use with the limit parameter to manage pagination of results. |
| | __limit__ | query | _integer_ | The number of items to return in this response (default: 100, max: 500). Use with the offset parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort items using their properties. Common sort options include:  <ul><li>version|asc</li><li>release_date|desc</li></ul> |
| | __filter__ | query | _string_ | Filter items using a query in Falcon Query Language (FQL). An asterisk wildcard * includes all results.  Common filter options include: <ul><li>platform:"windows"</li><li>version:>"5.2"</li></ul> |
