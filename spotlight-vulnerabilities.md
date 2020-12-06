# spotlight-vulnerabilities
## getVulnerabilities
Get details on vulnerabilities by providing one or more IDs

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | One or more vulnerability IDs (max: 400). Find vulnerability IDs with GET /spotlight/queries/vulnerabilities/v1 |
## queryVulnerabilities
Search for Vulnerabilities in your environment by providing an FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __after__ | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| | __limit__ | query | _integer_ | The number of items to return in this response (default: 100, max: 400). Use with the after parameter to manage pagination of results. |
| | __sort__ | query | _string_ | Sort vulnerabilities by their properties. Common sort options include:  <ul><li>created_timestamp|desc</li><li>closed_timestamp|asc</li></ul> |
| :ballot_box_with_check: | __filter__ | query | _string_ | Filter items using a query in Falcon Query Language (FQL). Wildcards * are unsupported.   Common filter options include:  <ul><li>created_timestamp:>'2019-11-25T22:36:12Z'</li><li>closed_timestamp:>'2019-11-25T22:36:12Z'</li><li>aid:'8e7656b27d8c49a34a1af416424d6231'</li></ul> |
