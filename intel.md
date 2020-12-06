# intel
## QueryIntelActorEntities
Get info about actors that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return actors from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of actors to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__.  Ex: slug __full__.  Defaults to __basic__. |
## QueryIntelIndicatorEntities
Get info about indicators that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return indicators from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of indicators to return. The number must be between 1 and 50000 |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: published_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  _marker, actors, deleted, domain_types, id, indicator, ip_address_types, kill_chains, labels, labels.created_on, labels.last_valid_on, labels.name, last_updated, malicious_confidence, malware_families, published_date, reports, targets, threat_types, type, vulnerabilities. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __include_deleted__ | query | _boolean_ | If true, include both published and deleted indicators in the response. Defaults to false. |
## QueryIntelReportEntities
Get info about reports that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return reports from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of reports to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order. Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__.  Ex: slug __full__.  Defaults to __basic__. |
## GetIntelActorEntities
Retrieve specific actors using their actor IDs.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | The IDs of the actors you want to retrieve. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__.  Ex: slug __full__.  Defaults to __basic__. |
## GetIntelIndicatorEntities
Retrieve specific indicators using their indicator IDs.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __body__ | body | _string_ 
## GetIntelReportPDF
Return a Report PDF attachment

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __id__ | query | _string_ | The ID of the report you want to download as a PDF. |
## GetIntelReportEntities
Retrieve specific reports using their report IDs.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | The IDs of the reports you want to retrieve. |
| | __fields__ | query | array (_string_) | The fields to return, or a predefined set of fields in the form of the collection name surrounded by two underscores like:  __<collection>__.  Ex: slug __full__.  Defaults to __basic__. |
## GetIntelRuleFile
Download earlier rule sets.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __Accept__ | header | _string_ | Choose the format you want the rule set in. |
| :ballot_box_with_check: | __id__ | query | _integer_ | The ID of the rule set. |
| | __format__ | query | _string_ | Choose the format you want the rule set in. Valid formats are zip and gzip. Defaults to zip. |
## GetLatestIntelRuleFile
Download the latest rule set.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __Accept__ | header | _string_ | Choose the format you want the rule set in. |
| :ballot_box_with_check: | __type__ | query | _string_ | The rule news report type. Accepted values:  snort-suricata-master  snort-suricata-update  snort-suricata-changelog  yara-master  yara-update  yara-changelog  common-event-format  netwitness |
| | __format__ | query | _string_ | Choose the format you want the rule set in. Valid formats are zip and gzip. Defaults to zip. |
## GetIntelRuleEntities
Retrieve details for rule sets for the specified ids.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| :ballot_box_with_check: | __ids__ | query | array (_string_) | The ids of rules to return. |
## QueryIntelActorIds
Get actor IDs that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return actors IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of actor IDs to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
## QueryIntelIndicatorIds
Get indicators IDs that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return indicator IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of indicator IDs to return. The number must be between 1 and 50000 |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: published_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  _marker, actors, deleted, domain_types, id, indicator, ip_address_types, kill_chains, labels, labels.created_on, labels.last_valid_on, labels.name, last_updated, malicious_confidence, malware_families, published_date, reports, targets, threat_types, type, vulnerabilities. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
| | __include_deleted__ | query | _boolean_ | If true, include both published and deleted indicators in the response. Defaults to false. |
## QueryIntelReportIds
Get report IDs that match provided FQL filters.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return report IDs from. Defaults to 0. |
| | __limit__ | query | _integer_ | Set the number of report IDs to return. The value must be between 1 and 5000. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __filter__ | query | _string_ | Filter your query by specifying FQL filter parameters. Filter parameters include:  actors, actors.id, actors.name, actors.slug, actors.url, created_date, description, id, last_modified_date, motivations, motivations.id, motivations.slug, motivations.value, name, name.raw, short_description, slug, sub_type, sub_type.id, sub_type.name, sub_type.slug, tags, tags.id, tags.slug, tags.value, target_countries, target_countries.id, target_countries.slug, target_countries.value, target_industries, target_industries.id, target_industries.slug, target_industries.value, type, type.id, type.name, type.slug, url. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
## QueryIntelRuleIds
Search for rule IDs that match provided filter criteria.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Set the starting row number to return reports from. Defaults to 0. |
| | __limit__ | query | _integer_ | The number of rule IDs to return. Defaults to 10. |
| | __sort__ | query | _string_ | Order fields in ascending or descending order.  Ex: created_date|asc. |
| | __name__ | query | array (_string_) | Search by rule title. |
| :ballot_box_with_check: | __type__ | query | _string_ | The rule news report type. Accepted values:  snort-suricata-master  snort-suricata-update  snort-suricata-changelog  yara-master  yara-update  yara-changelog  common-event-format  netwitness |
| | __description__ | query | array (_string_) | Substring match on description field. |
| | __tags__ | query | array (_string_) | Search for rule tags. |
| | __min_created_date__ | query | _integer_ | Filter results to those created on or after a certain date. |
| | __max_created_date__ | query | _string_ | Filter results to those created on or before a certain date. |
| | __q__ | query | _string_ | Perform a generic substring search across all fields. |
