![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)
# Table of Contents
| | | | |
| :--- | :--- | :--- | :--- |
| [Cloud Connect AWS](#Cloud-Connect-AWS) | [D4C Registration](#D4C-Registration) | [CSPM Registration](#CSPM-Registration) | [Detects](#Detects) |
| [Host Group](#Host-Group) | [Hosts](#Hosts) | [Falcon Complete Dashboard](#Falcon-Complete-Dashboard) | [Falconx Sandbox](#Falconx-Sandbox) |
| [Firewall Management](#Firewall-Management) | [Incidents](#Incidents) | [IOCs](#IOCs) | [Installation Tokens](#Installation-Tokens) |
| [Intel](#Intel) | [Custom IOA](#Custom-IOA) | [Malquery](#Malquery) | [MSSP (Flight Control)](#MSSP-Flight-Control) |
| [OAuth2](#OAuth2) | [Overwatch Dashboard](#Overwatch-Dashboard) | [Device Control Policies](#Device-Control-Policies) | [Firewall Policies](#Firewall-Policies) |
| [Prevention Policies](#Prevention-Policies) | [Sensor Update Policies](#Sensor-Update-Policies) | [IOA Exclusions](#IOA-Exclusions) | [ML Exclusions](#ML-Exclusions) |
| [Sensor Visibility Exclusions](#Sensor-Visibility-Exclusions) | [Real Time Response](#Real-Time-Response) | [Real Time Response Admin](#Real-Time-Response-Admin) | [Sample Uploads](#Sample-Uploads) |
| [Quick Scan](#Quick-Scan) | [Sensor Download](#Sensor-Download) | [Event Streams](#Event-Streams) | [Spotlight Vulnerabilities](#Spotlight-Vulnerabilities) |
| [User Management](#User-Management) | [Zero Trust Assessment](#Zero-Trust-Assessment) | | |


# All Operations by Service Collection

## Cloud Connect AWS
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#QueryAWSAccounts' title='QueryAWSAccounts'>QueryAWSAccounts</a> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#GetAWSSettings' title='GetAWSSettings'>GetAWSSettings</a> | Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#GetAWSAccounts' title='GetAWSAccounts'>GetAWSAccounts</a> | Retrieve a set of AWS Accounts by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#ProvisionAWSAccounts' title='ProvisionAWSAccounts'>ProvisionAWSAccounts</a> | Provision AWS Accounts by specifying details about the accounts to provision |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#DeleteAWSAccounts' title='DeleteAWSAccounts'>DeleteAWSAccounts</a> | Delete a set of AWS Accounts by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#UpdateAWSAccounts' title='UpdateAWSAccounts'>UpdateAWSAccounts</a> | Update AWS Accounts by specifying the ID of the account and details to update |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#CreateOrUpdateAWSSettings' title='CreateOrUpdateAWSSettings'>CreateOrUpdateAWSSettings</a> | Create or update Global Settings which are applicable to all provisioned AWS accounts |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#VerifyAWSAccountAccess' title='VerifyAWSAccountAccess'>VerifyAWSAccountAccess</a> | Performs an Access Verification check on the specified AWS Account IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/cloud-connect-aws#QueryAWSAccountsForIDs' title='QueryAWSAccountsForIDs'>QueryAWSAccountsForIDs</a> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria |

## D4C Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMAzureAccount' title='GetCSPMAzureAccount'>GetCSPMAzureAccount</a> | Return information about Azure account registration |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#CreateCSPMAzureAccount' title='CreateCSPMAzureAccount'>CreateCSPMAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#UpdateCSPMAzureAccountClientID' title='UpdateCSPMAzureAccountClientID'>UpdateCSPMAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMAzureUserScriptsAttachment' title='GetCSPMAzureUserScriptsAttachment'>GetCSPMAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMAzureUserScripts' title='GetCSPMAzureUserScripts'>GetCSPMAzureUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment |

## CSPM Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMAwsAccount' title='GetCSPMAwsAccount'>GetCSPMAwsAccount</a> | Returns information about the current status of an AWS account. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#CreateCSPMAwsAccount' title='CreateCSPMAwsAccount'>CreateCSPMAwsAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#DeleteCSPMAwsAccount' title='DeleteCSPMAwsAccount'>DeleteCSPMAwsAccount</a> | Deletes an existing AWS account or organization in our system. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMAwsConsoleSetupURLs' title='GetCSPMAwsConsoleSetupURLs'>GetCSPMAwsConsoleSetupURLs</a> | Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMAwsAccountScriptsAttachment' title='GetCSPMAwsAccountScriptsAttachment'>GetCSPMAwsAccountScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMAzureAccount' title='GetCSPMAzureAccount'>GetCSPMAzureAccount</a> | Return information about Azure account registration |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#CreateCSPMAzureAccount' title='CreateCSPMAzureAccount'>CreateCSPMAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#DeleteCSPMAzureAccount' title='DeleteCSPMAzureAccount'>DeleteCSPMAzureAccount</a> | Deletes an Azure subscription from the system. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#UpdateCSPMAzureAccountClientID' title='UpdateCSPMAzureAccountClientID'>UpdateCSPMAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMAzureUserScriptsAttachment' title='GetCSPMAzureUserScriptsAttachment'>GetCSPMAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMCGPAccount' title='GetCSPMCGPAccount'>GetCSPMCGPAccount</a> | Returns information about the current status of an GCP account. |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#CreateCSPMGCPAccount' title='CreateCSPMGCPAccount'>CreateCSPMGCPAccount</a> | Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access. |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMGCPUserScriptsAttachment' title='GetCSPMGCPUserScriptsAttachment'>GetCSPMGCPUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |
| <a href='https://github.com/jshcodes/falconpy/wiki/d4c-registration#GetCSPMGCPUserScripts' title='GetCSPMGCPUserScripts'>GetCSPMGCPUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment |

## Detects
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/detects#GetAggregateDetects' title='GetAggregateDetects'>GetAggregateDetects</a> | Get detect aggregates as specified via json in request body. |
| <a href='https://github.com/jshcodes/falconpy/wiki/detects#UpdateDetectsByIdsV2' title='UpdateDetectsByIdsV2'>UpdateDetectsByIdsV2</a> | Modify the state, assignee, and visibility of detections |
| <a href='https://github.com/jshcodes/falconpy/wiki/detects#GetDetectSummaries' title='GetDetectSummaries'>GetDetectSummaries</a> | View information about detections |
| <a href='https://github.com/jshcodes/falconpy/wiki/detects#QueryDetects' title='QueryDetects'>QueryDetects</a> | Search for detection IDs that match a given query |

## Host Group
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#queryCombinedGroupMembers' title='queryCombinedGroupMembers'>queryCombinedGroupMembers</a> | Search for members of a Host Group in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#queryCombinedHostGroups' title='queryCombinedHostGroups'>queryCombinedHostGroups</a> | Search for Host Groups in your environment by providing an FQL filter and paging details. Returns a set of Host Groups which match the filter criteria |

## Hosts
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#PerformActionV2' title='PerformActionV2'>PerformActionV2</a> | Take various actions on the hosts in your environment. Contain or lift containment on a host. Delete or restore a host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#UpdateDeviceTags' title='UpdateDeviceTags'>UpdateDeviceTags</a> | Append or remove one or more Falcon Grouping Tags on one or more hosts. |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#GetDeviceDetails' title='GetDeviceDetails'>GetDeviceDetails</a> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#performGroupAction' title='performGroupAction'>performGroupAction</a> | Perform the specified action on the Host Groups specified in the request |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#getHostGroups' title='getHostGroups'>getHostGroups</a> | Retrieve a set of Host Groups by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#createHostGroups' title='createHostGroups'>createHostGroups</a> | Create Host Groups by specifying details about the group to create |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#deleteHostGroups' title='deleteHostGroups'>deleteHostGroups</a> | Delete a set of Host Groups by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#updateHostGroups' title='updateHostGroups'>updateHostGroups</a> | Update Host Groups by specifying the ID of the group and details to update |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#QueryHiddenDevices' title='QueryHiddenDevices'>QueryHiddenDevices</a> | Retrieve hidden hosts that match the provided filter criteria. |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#QueryDevicesByFilterScroll' title='QueryDevicesByFilterScroll'>QueryDevicesByFilterScroll</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria with continuous pagination capability (based on offset pointer which expires after 2 minutes with no maximum limit) |
| <a href='https://github.com/jshcodes/falconpy/wiki/hosts#QueryDevicesByFilter' title='QueryDevicesByFilter'>QueryDevicesByFilter</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria. |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#queryGroupMembers' title='queryGroupMembers'>queryGroupMembers</a> | Search for members of a Host Group in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/host-group#queryHostGroups' title='queryHostGroups'>queryHostGroups</a> | Search for Host Groups in your environment by providing an FQL filter and paging details. Returns a set of Host Group IDs which match the filter criteria |

## Falcon Complete Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateAllowList' title='AggregateAllowList'>AggregateAllowList</a> | Retrieve aggregate allowlist ticket values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateBlockList' title='AggregateBlockList'>AggregateBlockList</a> | Retrieve aggregate blocklist ticket values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateDetections' title='AggregateDetections'>AggregateDetections</a> | Retrieve aggregate detection values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateDeviceCountCollection' title='AggregateDeviceCountCollection'>AggregateDeviceCountCollection</a> | Retrieve aggregate host/devices count based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateEscalations' title='AggregateEscalations'>AggregateEscalations</a> | Retrieve aggregate escalation ticket values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateFCIncidents' title='AggregateFCIncidents'>AggregateFCIncidents</a> | Retrieve aggregate incident values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#AggregateRemediations' title='AggregateRemediations'>AggregateRemediations</a> | Retrieve aggregate remediation ticket values based on the matched filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryAllowListFilter' title='QueryAllowListFilter'>QueryAllowListFilter</a> | Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryBlockListFilter' title='QueryBlockListFilter'>QueryBlockListFilter</a> | Retrieve block listtickets that match the provided filter criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryDetectionIdsByFilter' title='QueryDetectionIdsByFilter'>QueryDetectionIdsByFilter</a> | Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#GetDeviceCountCollectionQueriesByFilter' title='GetDeviceCountCollectionQueriesByFilter'>GetDeviceCountCollectionQueriesByFilter</a> | Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryEscalationsFilter' title='QueryEscalationsFilter'>QueryEscalationsFilter</a> | Retrieve escalation tickets that match the provided filter criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryIncidentIdsByFilter' title='QueryIncidentIdsByFilter'>QueryIncidentIdsByFilter</a> | Retrieve incidents that match the provided filter criteria with scrolling enabled |
| <a href='https://github.com/jshcodes/falconpy/wiki/Falcon-Complete-Dashboard#QueryRemediationsFilter' title='QueryRemediationsFilter'>QueryRemediationsFilter</a> | Retrieve remediation tickets that match the provided filter criteria with scrolling enabled |

## Falconx Sandbox
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#GetArtifacts' title='GetArtifacts'>GetArtifacts</a> | Download IOC packs, PCAP files, and other analysis artifacts. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#GetSummaryReports' title='GetSummaryReports'>GetSummaryReports</a> | Get a short summary version of a sandbox report. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#GetReports' title='GetReports'>GetReports</a> | Get a full sandbox report. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#DeleteReport' title='DeleteReport'>DeleteReport</a> | Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#GetSubmissions' title='GetSubmissions'>GetSubmissions</a> | Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#Submit' title='Submit'>Submit</a> | Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#QueryReports' title='QueryReports'>QueryReports</a> | Find sandbox reports by providing an FQL filter and paging details. Returns a set of report IDs that match your criteria. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#QuerySubmissions' title='QuerySubmissions'>QuerySubmissions</a> | Find submission IDs for uploaded files by providing an FQL filter and paging details. Returns a set of submission IDs that match your criteria. |

## Firewall Management
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#aggregate_events' title='aggregate_events'>aggregate_events</a> | Aggregate events for customer |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#aggregate_policy_rules' title='aggregate_policy_rules'>aggregate_policy_rules</a> | Aggregate rules within a policy for customer |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#aggregate_rule_groups' title='aggregate_rule_groups'>aggregate_rule_groups</a> | Aggregate rule groups for customer |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#aggregate_rules' title='aggregate_rules'>aggregate_rules</a> | Aggregate rules for customer |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_events' title='get_events'>get_events</a> | Get events entities by ID and optionally version |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_firewall_fields' title='get_firewall_fields'>get_firewall_fields</a> | Get the firewall field specifications by ID |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_platforms' title='get_platforms'>get_platforms</a> | Get platforms by ID, e.g., windows or mac or droid |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_policy_containers' title='get_policy_containers'>get_policy_containers</a> | Get policy container entities by policy ID |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#update_policy_container' title='update_policy_container'>update_policy_container</a> | Update an identified policy container |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_rule_groups' title='get_rule_groups'>get_rule_groups</a> | Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order. |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#create_rule_group' title='create_rule_group'>create_rule_group</a> | Create new rule group on a platform for a customer with a name and description, and return the ID |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#delete_rule_groups' title='delete_rule_groups'>delete_rule_groups</a> | Delete rule group entities by ID |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#update_rule_group' title='update_rule_group'>update_rule_group</a> | Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#get_rules' title='get_rules'>get_rules</a> | Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string) |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_events' title='query_events'>query_events</a> | Find all event IDs matching the query with filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_firewall_fields' title='query_firewall_fields'>query_firewall_fields</a> | Get the firewall field specification IDs for the provided platform |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_platforms' title='query_platforms'>query_platforms</a> | Get the list of platform names |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_policy_rules' title='query_policy_rules'>query_policy_rules</a> | Find all firewall rule IDs matching the query with filter, and return them in precedence order |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_rule_groups' title='query_rule_groups'>query_rule_groups</a> | Find all rule group IDs matching the query with filter |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-management#query_rules' title='query_rules'>query_rules</a> | Find all rule IDs matching the query with filter |

## Incidents
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#CrowdScore' title='CrowdScore'>CrowdScore</a> | Query environment wide CrowdScore and return the entity data |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#GetBehaviors' title='GetBehaviors'>GetBehaviors</a> | Get details on behaviors by providing behavior IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#PerformIncidentAction' title='PerformIncidentAction'>PerformIncidentAction</a> | Perform a set of actions on one or more incidents, such as adding tags or comments or updating the incident name or description |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#GetIncidents' title='GetIncidents'>GetIncidents</a> | Get details on incidents by providing incident IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#QueryBehaviors' title='QueryBehaviors'>QueryBehaviors</a> | Search for behaviors by providing an FQL filter, sorting, and paging details |
| <a href='https://github.com/jshcodes/falconpy/wiki/incidents#QueryIncidents' title='QueryIncidents'>QueryIncidents</a> | Search for incidents by providing an FQL filter, sorting, and paging details |

## IOCs
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#DevicesCount' title='DevicesCount'>DevicesCount</a> | Number of hosts in your customer account that have observed a given custom IOC |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#GetIOC' title='GetIOC'>GetIOC</a> | Get an IOC by providing a type and value |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#CreateIOC' title='CreateIOC'>CreateIOC</a> | Create a new IOC |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#DeleteIOC' title='DeleteIOC'>DeleteIOC</a> | Delete an IOC by providing a type and value |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#UpdateIOC' title='UpdateIOC'>UpdateIOC</a> | Update an IOC by providing a type and value |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#DevicesRanOn' title='DevicesRanOn'>DevicesRanOn</a> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#QueryIOCs' title='QueryIOCs'>QueryIOCs</a> | Search the custom IOCs in your customer account |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#ProcessesRanOn' title='ProcessesRanOn'>ProcessesRanOn</a> | Search for processes associated with a custom IOC |

## Installation Tokens
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#audit_events_read' title='audit_events_read'>audit_events_read</a> | Gets the details of one or more audit events by id. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#customer_settings_read' title='customer_settings_read'>customer_settings_read</a> | Check current installation token settings. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#tokens_read' title='tokens_read'>tokens_read</a> | Gets the details of one or more tokens by id. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#tokens_create' title='tokens_create'>tokens_create</a> | Creates a token. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#tokens_delete' title='tokens_delete'>tokens_delete</a> | Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#tokens_update' title='tokens_update'>tokens_update</a> | Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#audit_events_query' title='audit_events_query'>audit_events_query</a> | Search for audit events by providing an FQL filter and paging details. |
| <a href='https://github.com/jshcodes/falconpy/wiki/installation-tokens#tokens_query' title='tokens_query'>tokens_query</a> | Search for tokens by providing an FQL filter and paging details. |

## Intel
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelActorEntities' title='QueryIntelActorEntities'>QueryIntelActorEntities</a> | Get info about actors that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelIndicatorEntities' title='QueryIntelIndicatorEntities'>QueryIntelIndicatorEntities</a> | Get info about indicators that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelReportEntities' title='QueryIntelReportEntities'>QueryIntelReportEntities</a> | Get info about reports that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelActorEntities' title='GetIntelActorEntities'>GetIntelActorEntities</a> | Retrieve specific actors using their actor IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelIndicatorEntities' title='GetIntelIndicatorEntities'>GetIntelIndicatorEntities</a> | Retrieve specific indicators using their indicator IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelReportPDF' title='GetIntelReportPDF'>GetIntelReportPDF</a> | Return a Report PDF attachment |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelReportEntities' title='GetIntelReportEntities'>GetIntelReportEntities</a> | Retrieve specific reports using their report IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelRuleFile' title='GetIntelRuleFile'>GetIntelRuleFile</a> | Download earlier rule sets. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetLatestIntelRuleFile' title='GetLatestIntelRuleFile'>GetLatestIntelRuleFile</a> | Download the latest rule set. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#GetIntelRuleEntities' title='GetIntelRuleEntities'>GetIntelRuleEntities</a> | Retrieve details for rule sets for the specified ids. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelActorIds' title='QueryIntelActorIds'>QueryIntelActorIds</a> | Get actor IDs that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelIndicatorIds' title='QueryIntelIndicatorIds'>QueryIntelIndicatorIds</a> | Get indicators IDs that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelReportIds' title='QueryIntelReportIds'>QueryIntelReportIds</a> | Get report IDs that match provided FQL filters. |
| <a href='https://github.com/jshcodes/falconpy/wiki/intel#QueryIntelRuleIds' title='QueryIntelRuleIds'>QueryIntelRuleIds</a> | Search for rule IDs that match provided filter criteria. |

## Custom IOA
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_patterns' title='get_patterns'>get_patterns</a> | Get pattern severities by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_platformsMixin0' title='get_platformsMixin0'>get_platformsMixin0</a> | Get platforms by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_rule_groupsMixin0' title='get_rule_groupsMixin0'>get_rule_groupsMixin0</a> | Get rule groups by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#create_rule_groupMixin0' title='create_rule_groupMixin0'>create_rule_groupMixin0</a> | Create a rule group for a platform with a name and an optional description. Returns the rule group. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#delete_rule_groupsMixin0' title='delete_rule_groupsMixin0'>delete_rule_groupsMixin0</a> | Delete rule groups by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#update_rule_groupMixin0' title='update_rule_groupMixin0'>update_rule_groupMixin0</a> | Update a rule group. The following properties can be modified: name, description, enabled. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_rule_types' title='get_rule_types'>get_rule_types</a> | Get rule types by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_rules_get' title='get_rules_get'>get_rules_get</a> | Get rules by ID and optionally version in the following format: `ID[:version]`. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#get_rulesMixin0' title='get_rulesMixin0'>get_rulesMixin0</a> | Get rules by ID and optionally version in the following format: `ID[:version]`. The max number of IDs is constrained by URL size. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#create_rule' title='create_rule'>create_rule</a> | Create a rule within a rule group. Returns the rule. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#delete_rules' title='delete_rules'>delete_rules</a> | Delete rules from a rule group by ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#update_rules' title='update_rules'>update_rules</a> | Update rules within a rule group. Return the updated rules. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#validate' title='validate'>validate</a> | Validates field values and checks for matches if a test string is provided. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_patterns' title='query_patterns'>query_patterns</a> | Get all pattern severity IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_platformsMixin0' title='query_platformsMixin0'>query_platformsMixin0</a> | Get all platform IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_rule_groups_full' title='query_rule_groups_full'>query_rule_groups_full</a> | Find all rule groups matching the query with optional filter. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_rule_groupsMixin0' title='query_rule_groupsMixin0'>query_rule_groupsMixin0</a> | Finds all rule group IDs matching the query with optional filter. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_rule_types' title='query_rule_types'>query_rule_types</a> | Get all rule type IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/custom-ioa#query_rulesMixin0' title='query_rulesMixin0'>query_rulesMixin0</a> | Finds all rule IDs matching the query with optional filter. |

## Malquery
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#GetMalQueryQuotasV1' title='GetMalQueryQuotasV1'>GetMalQueryQuotasV1</a> | Get information about search and download quotas in your environment |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#PostMalQueryFuzzySearchV1' title='PostMalQueryFuzzySearchV1'>PostMalQueryFuzzySearchV1</a> | Search Falcon MalQuery quickly, but with more potential for false positives. Search for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#GetMalQueryDownloadV1' title='GetMalQueryDownloadV1'>GetMalQueryDownloadV1</a> | Download a file indexed by MalQuery. Specify the file using its SHA256. Only one file is supported at this time |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#GetMalQueryMetadataV1' title='GetMalQueryMetadataV1'>GetMalQueryMetadataV1</a> | Retrieve indexed files metadata by their hash |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#GetMalQueryRequestV1' title='GetMalQueryRequestV1'>GetMalQueryRequestV1</a> | Check the status and results of an asynchronous request, such as hunt or exact-search. Supports a single request id at this time. |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#GetMalQueryEntitiesSamplesFetchV1' title='GetMalQueryEntitiesSamplesFetchV1'>GetMalQueryEntitiesSamplesFetchV1</a> | Fetch a zip archive with password 'infected' containing the samples. Call this once the /entities/samples-multidownload request has finished processing |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#PostMalQueryEntitiesSamplesMultidownloadV1' title='PostMalQueryEntitiesSamplesMultidownloadV1'>PostMalQueryEntitiesSamplesMultidownloadV1</a> | Schedule samples for download. Use the result id with the /request endpoint to check if the download is ready after which you can call the /entities/samples-fetch to get the zip |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#PostMalQueryExactSearchV1' title='PostMalQueryExactSearchV1'>PostMalQueryExactSearchV1</a> | Search Falcon MalQuery for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. You can filter results on criteria such as file type, file size and first seen date. Returns a request id which can be used with the /request endpoint |
| <a href='https://github.com/jshcodes/falconpy/wiki/malquery#PostMalQueryHuntV1' title='PostMalQueryHuntV1'>PostMalQueryHuntV1</a> | Schedule a YARA-based search for execution. Returns a request id which can be used with the /request endpoint |

## MSSP (Flight Control)
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getChildren' title='getChildren'>getChildren</a> | Get link to child customer by child CID(s) |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getCIDGroupMembersBy' title='getCIDGroupMembersBy'>getCIDGroupMembersBy</a> | Get CID Group members by CID Group IDs. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#addCIDGroupMembers' title='addCIDGroupMembers'>addCIDGroupMembers</a> | Add new CID Group member. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#deleteCIDGroupMembers' title='deleteCIDGroupMembers'>deleteCIDGroupMembers</a> | Delete CID Group members entry. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getCIDGroupById' title='getCIDGroupById'>getCIDGroupById</a> | Get CID Group(s) by ID(s). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#createCIDGroups' title='createCIDGroups'>createCIDGroups</a> | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#deleteCIDGroups' title='deleteCIDGroups'>deleteCIDGroups</a> | Delete CID Group(s) by ID(s). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#updateCIDGroups' title='updateCIDGroups'>updateCIDGroups</a> | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getRolesByID' title='getRolesByID'>getRolesByID</a> | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#addRole' title='addRole'>addRole</a> | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#deletedRoles' title='deletedRoles'>deletedRoles</a> | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getUserGroupMembersByID' title='getUserGroupMembersByID'>getUserGroupMembersByID</a> | Get User Group members by User Group ID(s). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#addUserGroupMembers' title='addUserGroupMembers'>addUserGroupMembers</a> | Add new User Group member. Maximum 500 members allowed per User Group. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#deleteUserGroupMembers' title='deleteUserGroupMembers'>deleteUserGroupMembers</a> | Delete User Group members entry. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#getUserGroupsByID' title='getUserGroupsByID'>getUserGroupsByID</a> | Get User Group by ID(s). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#createUserGroups' title='createUserGroups'>createUserGroups</a> | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#deleteUserGroups' title='deleteUserGroups'>deleteUserGroups</a> | Delete User Group(s) by ID(s). |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#updateUserGroups' title='updateUserGroups'>updateUserGroups</a> | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryChildren' title='queryChildren'>queryChildren</a> | Query for customers linked as children |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryCIDGroupMembers' title='queryCIDGroupMembers'>queryCIDGroupMembers</a> | Query a CID Groups members by associated CID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryCIDGroups' title='queryCIDGroups'>queryCIDGroups</a> | Query CID Groups. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryRoles' title='queryRoles'>queryRoles</a> | Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryUserGroupMembers' title='queryUserGroupMembers'>queryUserGroupMembers</a> | Query User Group member by User UUID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/mssp#queryUserGroups' title='queryUserGroups'>queryUserGroups</a> | Query User Groups. |

## OAuth2
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/oauth2#oauth2RevokeToken' title='oauth2RevokeToken'>oauth2RevokeToken</a> | Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan. |
| <a href='https://github.com/jshcodes/falconpy/wiki/oauth2#oauth2AccessToken' title='oauth2AccessToken'>oauth2AccessToken</a> | Generate an OAuth2 access token |

## Overwatch Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/Overwatch-Dashboard#AggregatesDetectionsGlobalCounts' title='AggregatesDetectionsGlobalCounts'>AggregatesDetectionsGlobalCounts</a> | Get the total number of detections pushed across all customers |
| <a href='https://github.com/jshcodes/falconpy/wiki/Overwatch-Dashboard#AggregatesEventsCollections' title='AggregatesEventsCollections'>AggregatesEventsCollections</a> | Get OverWatch detection event collection info by providing an aggregate query |
| <a href='https://github.com/jshcodes/falconpy/wiki/Overwatch-Dashboard#AggregatesEvents' title='AggregatesEvents'>AggregatesEvents</a> | Get aggregate OverWatch detection event info by providing an aggregate query |
| <a href='https://github.com/jshcodes/falconpy/wiki/Overwatch-Dashboard#AggregatesIncidentsGlobalCounts' title='AggregatesIncidentsGlobalCounts'>AggregatesIncidentsGlobalCounts</a> | Get the total number of incidents pushed across all customers |
| <a href='https://github.com/jshcodes/falconpy/wiki/Overwatch-Dashboard#AggregatesOWEventsGlobalCounts' title='AggregatesOWEventsGlobalCounts'>AggregatesOWEventsGlobalCounts</a> | Get the total number of OverWatch events across all customers |

## Device Control Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#queryCombinedDeviceControlPolicyMembers' title='queryCombinedDeviceControlPolicyMembers'>queryCombinedDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#queryCombinedDeviceControlPolicies' title='queryCombinedDeviceControlPolicies'>queryCombinedDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policies which match the filter criteria |

## Firewall Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#queryCombinedFirewallPolicyMembers' title='queryCombinedFirewallPolicyMembers'>queryCombinedFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#queryCombinedFirewallPolicies' title='queryCombinedFirewallPolicies'>queryCombinedFirewallPolicies</a> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policies which match the filter criteria |

## Prevention Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#queryCombinedPreventionPolicyMembers' title='queryCombinedPreventionPolicyMembers'>queryCombinedPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#queryCombinedPreventionPolicies' title='queryCombinedPreventionPolicies'>queryCombinedPreventionPolicies</a> | Search for Prevention Policies in your environment by providing an FQL filter and paging details. Returns a set of Prevention Policies which match the filter criteria |

## Sensor Update Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#revealUninstallToken' title='revealUninstallToken'>revealUninstallToken</a> | Reveals an uninstall token for a specific device. To retrieve the bulk maintenance token pass the value 'MAINTENANCE' as the value for 'device_id' |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#queryCombinedSensorUpdateBuilds' title='queryCombinedSensorUpdateBuilds'>queryCombinedSensorUpdateBuilds</a> | Retrieve available builds for use with Sensor Update Policies |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#queryCombinedSensorUpdatePolicyMembers' title='queryCombinedSensorUpdatePolicyMembers'>queryCombinedSensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#queryCombinedSensorUpdatePolicies' title='queryCombinedSensorUpdatePolicies'>queryCombinedSensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#queryCombinedSensorUpdatePoliciesV2' title='queryCombinedSensorUpdatePoliciesV2'>queryCombinedSensorUpdatePoliciesV2</a> | Search for Sensor Update Policies with additional support for uninstall protection in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#performDeviceControlPoliciesAction' title='performDeviceControlPoliciesAction'>performDeviceControlPoliciesAction</a> | Perform the specified action on the Device Control Policies specified in the request |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#setDeviceControlPoliciesPrecedence' title='setDeviceControlPoliciesPrecedence'>setDeviceControlPoliciesPrecedence</a> | Sets the precedence of Device Control Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#getDeviceControlPolicies' title='getDeviceControlPolicies'>getDeviceControlPolicies</a> | Retrieve a set of Device Control Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#createDeviceControlPolicies' title='createDeviceControlPolicies'>createDeviceControlPolicies</a> | Create Device Control Policies by specifying details about the policy to create |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#deleteDeviceControlPolicies' title='deleteDeviceControlPolicies'>deleteDeviceControlPolicies</a> | Delete a set of Device Control Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#updateDeviceControlPolicies' title='updateDeviceControlPolicies'>updateDeviceControlPolicies</a> | Update Device Control Policies by specifying the ID of the policy and details to update |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#performFirewallPoliciesAction' title='performFirewallPoliciesAction'>performFirewallPoliciesAction</a> | Perform the specified action on the Firewall Policies specified in the request |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#setFirewallPoliciesPrecedence' title='setFirewallPoliciesPrecedence'>setFirewallPoliciesPrecedence</a> | Sets the precedence of Firewall Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#getFirewallPolicies' title='getFirewallPolicies'>getFirewallPolicies</a> | Retrieve a set of Firewall Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#createFirewallPolicies' title='createFirewallPolicies'>createFirewallPolicies</a> | Create Firewall Policies by specifying details about the policy to create |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#deleteFirewallPolicies' title='deleteFirewallPolicies'>deleteFirewallPolicies</a> | Delete a set of Firewall Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#updateFirewallPolicies' title='updateFirewallPolicies'>updateFirewallPolicies</a> | Update Firewall Policies by specifying the ID of the policy and details to update |

## IOA Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/ioa-exclusions#getIOAExclusionsV1' title='getIOAExclusionsV1'>getIOAExclusionsV1</a> | Get a set of IOA Exclusions by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/ioa-exclusions#createIOAExclusionsV1' title='createIOAExclusionsV1'>createIOAExclusionsV1</a> | Create the IOA exclusions |
| <a href='https://github.com/jshcodes/falconpy/wiki/ioa-exclusions#deleteIOAExclusionsV1' title='deleteIOAExclusionsV1'>deleteIOAExclusionsV1</a> | Delete the IOA exclusions by id |
| <a href='https://github.com/jshcodes/falconpy/wiki/ioa-exclusions#updateIOAExclusionsV1' title='updateIOAExclusionsV1'>updateIOAExclusionsV1</a> | Update the IOA exclusions |

## ML Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/ml-exclusions#getMLExclusionsV1' title='getMLExclusionsV1'>getMLExclusionsV1</a> | Get a set of ML Exclusions by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/ml-exclusions#createMLExclusionsV1' title='createMLExclusionsV1'>createMLExclusionsV1</a> | Create the ML exclusions |
| <a href='https://github.com/jshcodes/falconpy/wiki/ml-exclusions#deleteMLExclusionsV1' title='deleteMLExclusionsV1'>deleteMLExclusionsV1</a> | Delete the ML exclusions by id |
| <a href='https://github.com/jshcodes/falconpy/wiki/ml-exclusions#updateMLExclusionsV1' title='updateMLExclusionsV1'>updateMLExclusionsV1</a> | Update the ML exclusions |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#performPreventionPoliciesAction' title='performPreventionPoliciesAction'>performPreventionPoliciesAction</a> | Perform the specified action on the Prevention Policies specified in the request |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#setPreventionPoliciesPrecedence' title='setPreventionPoliciesPrecedence'>setPreventionPoliciesPrecedence</a> | Sets the precedence of Prevention Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#getPreventionPolicies' title='getPreventionPolicies'>getPreventionPolicies</a> | Retrieve a set of Prevention Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#createPreventionPolicies' title='createPreventionPolicies'>createPreventionPolicies</a> | Create Prevention Policies by specifying details about the policy to create |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#deletePreventionPolicies' title='deletePreventionPolicies'>deletePreventionPolicies</a> | Delete a set of Prevention Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#updatePreventionPolicies' title='updatePreventionPolicies'>updatePreventionPolicies</a> | Update Prevention Policies by specifying the ID of the policy and details to update |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#performSensorUpdatePoliciesAction' title='performSensorUpdatePoliciesAction'>performSensorUpdatePoliciesAction</a> | Perform the specified action on the Sensor Update Policies specified in the request |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#setSensorUpdatePoliciesPrecedence' title='setSensorUpdatePoliciesPrecedence'>setSensorUpdatePoliciesPrecedence</a> | Sets the precedence of Sensor Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#getSensorUpdatePolicies' title='getSensorUpdatePolicies'>getSensorUpdatePolicies</a> | Retrieve a set of Sensor Update Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#createSensorUpdatePolicies' title='createSensorUpdatePolicies'>createSensorUpdatePolicies</a> | Create Sensor Update Policies by specifying details about the policy to create |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#deleteSensorUpdatePolicies' title='deleteSensorUpdatePolicies'>deleteSensorUpdatePolicies</a> | Delete a set of Sensor Update Policies by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#updateSensorUpdatePolicies' title='updateSensorUpdatePolicies'>updateSensorUpdatePolicies</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#getSensorUpdatePoliciesV2' title='getSensorUpdatePoliciesV2'>getSensorUpdatePoliciesV2</a> | Retrieve a set of Sensor Update Policies with additional support for uninstall protection by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#createSensorUpdatePoliciesV2' title='createSensorUpdatePoliciesV2'>createSensorUpdatePoliciesV2</a> | Create Sensor Update Policies by specifying details about the policy to create with additional support for uninstall protection |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#updateSensorUpdatePoliciesV2' title='updateSensorUpdatePoliciesV2'>updateSensorUpdatePoliciesV2</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update with additional support for uninstall protection |

## Sensor Visibility Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-visibility-exclusions#getSensorVisibilityExclusionsV1' title='getSensorVisibilityExclusionsV1'>getSensorVisibilityExclusionsV1</a> | Get a set of Sensor Visibility Exclusions by specifying their IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-visibility-exclusions#createSVExclusionsV1' title='createSVExclusionsV1'>createSVExclusionsV1</a> | Create the sensor visibility exclusions |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-visibility-exclusions#deleteSensorVisibilityExclusionsV1' title='deleteSensorVisibilityExclusionsV1'>deleteSensorVisibilityExclusionsV1</a> | Delete the sensor visibility exclusions by id |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-visibility-exclusions#updateSensorVisibilityExclusionsV1' title='updateSensorVisibilityExclusionsV1'>updateSensorVisibilityExclusionsV1</a> | Update the sensor visibility exclusions |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#queryDeviceControlPolicyMembers' title='queryDeviceControlPolicyMembers'>queryDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/device-control-policies#queryDeviceControlPolicies' title='queryDeviceControlPolicies'>queryDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policy IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#queryFirewallPolicyMembers' title='queryFirewallPolicyMembers'>queryFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/firewall-policies#queryFirewallPolicies' title='queryFirewallPolicies'>queryFirewallPolicies</a> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policy IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/ioa-exclusions#queryIOAExclusionsV1' title='queryIOAExclusionsV1'>queryIOAExclusionsV1</a> | Search for IOA exclusions. |
| <a href='https://github.com/jshcodes/falconpy/wiki/ml-exclusions#queryMLExclusionsV1' title='queryMLExclusionsV1'>queryMLExclusionsV1</a> | Search for ML exclusions. |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#queryPreventionPolicyMembers' title='queryPreventionPolicyMembers'>queryPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/prevention-policies#queryPreventionPolicies' title='queryPreventionPolicies'>queryPreventionPolicies</a> | Search for Prevention Policies in your environment by providing an FQL filter and paging details. Returns a set of Prevention Policy IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#querySensorUpdatePolicyMembers' title='querySensorUpdatePolicyMembers'>querySensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-update-policies#querySensorUpdatePolicies' title='querySensorUpdatePolicies'>querySensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policy IDs which match the filter criteria |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-visibility-exclusions#querySensorVisibilityExclusionsV1' title='querySensorVisibilityExclusionsV1'>querySensorVisibilityExclusionsV1</a> | Search for sensor visibility exclusions. |
| <a href='https://github.com/jshcodes/falconpy/wiki/iocs#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |

## Real Time Response
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_AggregateSessions' title='RTR_AggregateSessions'>RTR_AggregateSessions</a> | Get aggregates on session data. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchActiveResponderCmd' title='BatchActiveResponderCmd'>BatchActiveResponderCmd</a> | Batch executes a RTR active-responder command across the hosts mapped to the given batch ID. |

## Real Time Response Admin
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#BatchAdminCmd' title='BatchAdminCmd'>BatchAdminCmd</a> | Batch executes a RTR administrator command across the hosts mapped to the given batch ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchCmd' title='BatchCmd'>BatchCmd</a> | Batch executes a RTR read-only command across the hosts mapped to the given batch ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchGetCmdStatus' title='BatchGetCmdStatus'>BatchGetCmdStatus</a> | Retrieves the status of the specified batch get command.  Will return successful files when they are finished processing. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchGetCmd' title='BatchGetCmd'>BatchGetCmd</a> | Batch executes `get` command across hosts to retrieve files. After this call is made `GET /real-time-response/combined/batch-get-command/v1` is used to query for the results. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchInitSessions' title='BatchInitSessions'>BatchInitSessions</a> | Batch initialize a RTR session on multiple hosts.  Before any RTR commands can be used, an active session is needed on the host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#BatchRefreshSessions' title='BatchRefreshSessions'>BatchRefreshSessions</a> | Batch refresh a RTR session on multiple hosts. RTR sessions will expire after 10 minutes unless refreshed. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_CheckActiveResponderCommandStatus' title='RTR_CheckActiveResponderCommandStatus'>RTR_CheckActiveResponderCommandStatus</a> | Get status of an executed active-responder command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ExecuteActiveResponderCommand' title='RTR_ExecuteActiveResponderCommand'>RTR_ExecuteActiveResponderCommand</a> | Execute an active responder command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_CheckAdminCommandStatus' title='RTR_CheckAdminCommandStatus'>RTR_CheckAdminCommandStatus</a> | Get status of an executed RTR administrator command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_ExecuteAdminCommand' title='RTR_ExecuteAdminCommand'>RTR_ExecuteAdminCommand</a> | Execute a RTR administrator command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_CheckCommandStatus' title='RTR_CheckCommandStatus'>RTR_CheckCommandStatus</a> | Get status of an executed command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ExecuteCommand' title='RTR_ExecuteCommand'>RTR_ExecuteCommand</a> | Execute a command on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_GetExtractedFileContents' title='RTR_GetExtractedFileContents'>RTR_GetExtractedFileContents</a> | Get RTR extracted file contents for specified session and sha256. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ListFiles' title='RTR_ListFiles'>RTR_ListFiles</a> | Get a list of files for the specified RTR session. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_DeleteFile' title='RTR_DeleteFile'>RTR_DeleteFile</a> | Delete a RTR session file. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_GetPut_Files' title='RTR_GetPut_Files'>RTR_GetPut_Files</a> | Get put-files based on the ID's given. These are used for the RTR `put` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_CreatePut_Files' title='RTR_CreatePut_Files'>RTR_CreatePut_Files</a> | Upload a new put-file to use for the RTR `put` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_DeletePut_Files' title='RTR_DeletePut_Files'>RTR_DeletePut_Files</a> | Delete a put-file based on the ID given.  Can only delete one file at a time. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ListQueuedSessions' title='RTR_ListQueuedSessions'>RTR_ListQueuedSessions</a> | Get queued session metadata by session ID. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_DeleteQueuedSession' title='RTR_DeleteQueuedSession'>RTR_DeleteQueuedSession</a> | Delete a queued session command |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_PulseSession' title='RTR_PulseSession'>RTR_PulseSession</a> | Refresh a session timeout on a single host. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_GetScripts' title='RTR_GetScripts'>RTR_GetScripts</a> | Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_CreateScripts' title='RTR_CreateScripts'>RTR_CreateScripts</a> | Upload a new custom-script to use for the RTR `runscript` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_DeleteScripts' title='RTR_DeleteScripts'>RTR_DeleteScripts</a> | Delete a custom-script based on the ID given.  Can only delete one script at a time. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_UpdateScripts' title='RTR_UpdateScripts'>RTR_UpdateScripts</a> | Upload a new scripts to replace an existing one. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ListSessions' title='RTR_ListSessions'>RTR_ListSessions</a> | Get session metadata by session id. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_InitSession' title='RTR_InitSession'>RTR_InitSession</a> | Initialize a new session with the RTR cloud. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_DeleteSession' title='RTR_DeleteSession'>RTR_DeleteSession</a> | Delete a session. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_ListPut_Files' title='RTR_ListPut_Files'>RTR_ListPut_Files</a> | Get a list of put-file ID's that are available to the user for the `put` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response-admin#RTR_ListScripts' title='RTR_ListScripts'>RTR_ListScripts</a> | Get a list of custom-script ID's that are available to the user for the `runscript` command. |
| <a href='https://github.com/jshcodes/falconpy/wiki/real-time-response#RTR_ListAllSessions' title='RTR_ListAllSessions'>RTR_ListAllSessions</a> | Get a list of session_ids. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#GetSampleV2' title='GetSampleV2'>GetSampleV2</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#UploadSampleV2' title='UploadSampleV2'>UploadSampleV2</a> | Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file. |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#DeleteSampleV2' title='DeleteSampleV2'>DeleteSampleV2</a> | Removes a sample, including file, meta and submissions from the collection |

## Sample Uploads
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/sample-uploads#GetSampleV3' title='GetSampleV3'>GetSampleV3</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='https://github.com/jshcodes/falconpy/wiki/sample-uploads#UploadSampleV3' title='UploadSampleV3'>UploadSampleV3</a> | Upload a file for further cloud analysis. After uploading, call the specific analysis API endpoint. |
| <a href='https://github.com/jshcodes/falconpy/wiki/sample-uploads#DeleteSampleV3' title='DeleteSampleV3'>DeleteSampleV3</a> | Removes a sample, including file, meta and submissions from the collection |
| <a href='https://github.com/jshcodes/falconpy/wiki/falconx-sandbox#QuerySampleV1' title='QuerySampleV1'>QuerySampleV1</a> | Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200 |

## Quick Scan
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/quick-scan#GetScansAggregates' title='GetScansAggregates'>GetScansAggregates</a> | Get scans aggregations as specified via json in request body. |
| <a href='https://github.com/jshcodes/falconpy/wiki/quick-scan#GetScans' title='GetScans'>GetScans</a> | Check the status of a volume scan. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='https://github.com/jshcodes/falconpy/wiki/quick-scan#ScanSamples' title='ScanSamples'>ScanSamples</a> | Submit a volume of files for ml scanning. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='https://github.com/jshcodes/falconpy/wiki/quick-scan#QuerySubmissionsMixin0' title='QuerySubmissionsMixin0'>QuerySubmissionsMixin0</a> | Find IDs for submitted scans by providing an FQL filter and paging details. Returns a set of volume IDs that match your criteria. |

## Sensor Download
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-download#GetCombinedSensorInstallersByQuery' title='GetCombinedSensorInstallersByQuery'>GetCombinedSensorInstallersByQuery</a> | Get sensor installer details by provided query |

## Event Streams
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/event-streams#refreshActiveStreamSession' title='refreshActiveStreamSession'>refreshActiveStreamSession</a> | Refresh an active event stream. Use the URL shown in a GET /sensors/entities/datafeed/v2 response. |
| <a href='https://github.com/jshcodes/falconpy/wiki/event-streams#listAvailableStreamsOAuth2' title='listAvailableStreamsOAuth2'>listAvailableStreamsOAuth2</a> | Discover all event streams in your environment |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-download#DownloadSensorInstallerById' title='DownloadSensorInstallerById'>DownloadSensorInstallerById</a> | Download sensor installer by SHA256 ID |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-download#GetSensorInstallersEntities' title='GetSensorInstallersEntities'>GetSensorInstallersEntities</a> | Get sensor installer details by provided SHA256 IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-download#GetSensorInstallersCCIDByQuery' title='GetSensorInstallersCCIDByQuery'>GetSensorInstallersCCIDByQuery</a> | Get CCID to use with sensor installers |
| <a href='https://github.com/jshcodes/falconpy/wiki/sensor-download#GetSensorInstallersByQuery' title='GetSensorInstallersByQuery'>GetSensorInstallersByQuery</a> | Get sensor installer IDs by provided query |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMPolicy' title='GetCSPMPolicy'>GetCSPMPolicy</a> | Given a policy ID, returns detailed policy information. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMPolicySettings' title='GetCSPMPolicySettings'>GetCSPMPolicySettings</a> | Returns information about current policy settings. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#UpdateCSPMPolicySettings' title='UpdateCSPMPolicySettings'>UpdateCSPMPolicySettings</a> | Updates a policy setting - can be used to override policy severity or to disable a policy entirely. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#GetCSPMScanSchedule' title='GetCSPMScanSchedule'>GetCSPMScanSchedule</a> | Returns scan schedule configuration for one or more cloud platforms. |
| <a href='https://github.com/jshcodes/falconpy/wiki/cspm-registration#UpdateCSPMScanSchedule' title='UpdateCSPMScanSchedule'>UpdateCSPMScanSchedule</a> | Updates scan schedule configuration for one or more cloud platforms. |

## Spotlight Vulnerabilities
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/spotlight-vulnerabilities#getVulnerabilities' title='getVulnerabilities'>getVulnerabilities</a> | Get details on vulnerabilities by providing one or more IDs |
| <a href='https://github.com/jshcodes/falconpy/wiki/spotlight-vulnerabilities#queryVulnerabilities' title='queryVulnerabilities'>queryVulnerabilities</a> | Search for Vulnerabilities in your environment by providing an FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria |

## User Management
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#GetRoles' title='GetRoles'>GetRoles</a> | Get info about a role |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#GrantUserRoleIds' title='GrantUserRoleIds'>GrantUserRoleIds</a> | Assign one or more roles to a user |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#RevokeUserRoleIds' title='RevokeUserRoleIds'>RevokeUserRoleIds</a> | Revoke one or more roles from a user |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#GetAvailableRoleIds' title='GetAvailableRoleIds'>GetAvailableRoleIds</a> | Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#GetUserRoleIds' title='GetUserRoleIds'>GetUserRoleIds</a> | Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#RetrieveUser' title='RetrieveUser'>RetrieveUser</a> | Get info about a user |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#CreateUser' title='CreateUser'>CreateUser</a> | Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1 |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#DeleteUser' title='DeleteUser'>DeleteUser</a> | Delete a user permanently |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#UpdateUser' title='UpdateUser'>UpdateUser</a> | Modify an existing user's first or last name |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#RetrieveEmailsByCID' title='RetrieveEmailsByCID'>RetrieveEmailsByCID</a> | List the usernames (usually an email address) for all users in your customer account |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#RetrieveUserUUIDsByCID' title='RetrieveUserUUIDsByCID'>RetrieveUserUUIDsByCID</a> | List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`. |
| <a href='https://github.com/jshcodes/falconpy/wiki/user-management#RetrieveUserUUID' title='RetrieveUserUUID'>RetrieveUserUUID</a> | Get a user's ID by providing a username (usually an email address) |

## Zero Trust Assessment
| Operation ID | Description |
| :--- | :--- |
| <a href='https://github.com/jshcodes/falconpy/wiki/zero-trust-assessment#getAssessmentV1' title='getAssessmentV1'>getAssessmentV1</a> | Get Zero Trust Assessment data for one or more hosts by providing agent IDs (AID) and a customer ID (CID). |

