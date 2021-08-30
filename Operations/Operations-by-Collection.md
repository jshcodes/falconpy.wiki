![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)
# Table of Contents
| | | | |
| :--- | :--- | :--- | :--- |
| [Cloud Connect AWS](#Cloud-Connect-AWS) | [CSPM Registration](#CSPM-Registration) | [Custom IOA](#Custom-IOA) | [D4C Registration](#D4C-Registration) |
| [Detects](#Detects) | [Device Control Policies](#Device-Control-Policies) | [Event Streams](#Event-Streams) | [Falcon Complete Dashboard](#Falcon-Complete-Dashboard) |
| [Falcon Container](#Falcon-Container) | [Falconx Sandbox](#Falconx-Sandbox) | [Firewall Management](#Firewall-Management) | [Firewall Policies](#Firewall-Policies) |
| [Host Group](#Host-Group) | [Hosts](#Hosts) | [Identity Protection](#Identity-Protection) | [Incidents](#Incidents) |
| [IOA Exclusions](#IOA-Exclusions) | [IOC](#IOC) | [IOCs](#IOCs) | [Installation Tokens](#Installation-Tokens) |
| [Intel](#Intel) | [Kubernetes Protection](#Kubernetes-Protection) | [Malquery](#Malquery) | [ML Exclusions](#ML-Exclusions) |
| [MSSP (Flight Control)](#MSSP-Flight-Control) | [OAuth2](#OAuth2) | [Overwatch Dashboard](#Overwatch-Dashboard) | [Prevention Policies](#Prevention-Policies) |
| [Quarantine](#Quarantine) | [Quick Scan](#Quick-Scan) | [Real Time Response](#Real-Time-Response) | [Real Time Response Admin](#Real-Time-Response-Admin) |
| [Recon](#Recon) | [Report Executions](#Report-Executions) | [Response Policies](#Response-Policies) | [Sample Uploads](#Sample-Uploads) |
| [Scheduled Reports](#Scheduled-Reports) | [Sensor Download](#Sensor-Download) | [Sensor Update Policies](#Sensor-Update-Policies) | [Sensor Visibility Exclusions](#Sensor-Visibility-Exclusions) |
| [Spotlight Vulnerabilities](#Spotlight-Vulnerabilities) | [User Management](#User-Management) | [Zero Trust Assessment](#Zero-Trust-Assessment) | |


# All Operations by Service Collection

## Cloud Connect AWS
| Operation ID | Description |
| :--- | :--- |
| <a href='cloud-connect-aws#QueryAWSAccounts' title='QueryAWSAccounts'>QueryAWSAccounts</a> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria |
| <a href='cloud-connect-aws#GetAWSSettings' title='GetAWSSettings'>GetAWSSettings</a> | Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts |
| <a href='cloud-connect-aws#GetAWSAccounts' title='GetAWSAccounts'>GetAWSAccounts</a> | Retrieve a set of AWS Accounts by specifying their IDs |
| <a href='cloud-connect-aws#ProvisionAWSAccounts' title='ProvisionAWSAccounts'>ProvisionAWSAccounts</a> | Provision AWS Accounts by specifying details about the accounts to provision |
| <a href='cloud-connect-aws#DeleteAWSAccounts' title='DeleteAWSAccounts'>DeleteAWSAccounts</a> | Delete a set of AWS Accounts by specifying their IDs |
| <a href='cloud-connect-aws#UpdateAWSAccounts' title='UpdateAWSAccounts'>UpdateAWSAccounts</a> | Update AWS Accounts by specifying the ID of the account and details to update |
| <a href='cloud-connect-aws#CreateOrUpdateAWSSettings' title='CreateOrUpdateAWSSettings'>CreateOrUpdateAWSSettings</a> | Create or update Global Settings which are applicable to all provisioned AWS accounts |
| <a href='cloud-connect-aws#VerifyAWSAccountAccess' title='VerifyAWSAccountAccess'>VerifyAWSAccountAccess</a> | Performs an Access Verification check on the specified AWS Account IDs |
| <a href='cloud-connect-aws#QueryAWSAccountsForIDs' title='QueryAWSAccountsForIDs'>QueryAWSAccountsForIDs</a> | Search for provisioned AWS Accounts by providing an FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria |

## CSPM Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='cspm-registration#GetCSPMAwsAccount' title='GetCSPMAwsAccount'>GetCSPMAwsAccount</a> | Returns information about the current status of an AWS account. |
| <a href='cspm-registration#CreateCSPMAwsAccount' title='CreateCSPMAwsAccount'>CreateCSPMAwsAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access. |
| <a href='cspm-registration#DeleteCSPMAwsAccount' title='DeleteCSPMAwsAccount'>DeleteCSPMAwsAccount</a> | Deletes an existing AWS account or organization in our system. |
| <a href='cspm-registration#PatchCSPMAwsAccount' title='PatchCSPMAwsAccount'>PatchCSPMAwsAccount</a> | Patches a existing account in our system for a customer. |
| <a href='cspm-registration#GetCSPMAwsConsoleSetupURLs' title='GetCSPMAwsConsoleSetupURLs'>GetCSPMAwsConsoleSetupURLs</a> | Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment. |
| <a href='cspm-registration#GetCSPMAwsAccountScriptsAttachment' title='GetCSPMAwsAccountScriptsAttachment'>GetCSPMAwsAccountScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment. |
| <a href='cspm-registration#GetCSPMAzureAccount' title='GetCSPMAzureAccount'>GetCSPMAzureAccount</a> | Return information about Azure account registration |
| <a href='cspm-registration#CreateCSPMAzureAccount' title='CreateCSPMAzureAccount'>CreateCSPMAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='cspm-registration#DeleteCSPMAzureAccount' title='DeleteCSPMAzureAccount'>DeleteCSPMAzureAccount</a> | Deletes an Azure subscription from the system. |
| <a href='cspm-registration#UpdateCSPMAzureAccountClientID' title='UpdateCSPMAzureAccountClientID'>UpdateCSPMAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='cspm-registration#UpdateCSPMAzureTenantDefaultSubscriptionID' title='UpdateCSPMAzureTenantDefaultSubscriptionID'>UpdateCSPMAzureTenantDefaultSubscriptionID</a> | Update an Azure default subscription_id in our system for given tenant_id |
| <a href='cspm-registration#GetCSPMAzureUserScriptsAttachment' title='GetCSPMAzureUserScriptsAttachment'>GetCSPMAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='d4c-registration#GetCSPMCGPAccount' title='GetCSPMCGPAccount'>GetCSPMCGPAccount</a> | Returns information about the current status of an GCP account. |
| <a href='d4c-registration#CreateCSPMGCPAccount' title='CreateCSPMGCPAccount'>CreateCSPMGCPAccount</a> | Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access. |
| <a href='d4c-registration#GetCSPMGCPUserScriptsAttachment' title='GetCSPMGCPUserScriptsAttachment'>GetCSPMGCPUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |
| <a href='d4c-registration#GetCSPMGCPUserScripts' title='GetCSPMGCPUserScripts'>GetCSPMGCPUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment |

## Custom IOA
| Operation ID | Description |
| :--- | :--- |
| <a href='custom-ioa#get_patterns' title='get_patterns'>get_patterns</a> | Get pattern severities by ID. |
| <a href='custom-ioa#get_platformsMixin0' title='get_platformsMixin0'>get_platformsMixin0</a> | Get platforms by ID. |
| <a href='custom-ioa#get_rule_groupsMixin0' title='get_rule_groupsMixin0'>get_rule_groupsMixin0</a> | Get rule groups by ID. |
| <a href='custom-ioa#create_rule_groupMixin0' title='create_rule_groupMixin0'>create_rule_groupMixin0</a> | Create a rule group for a platform with a name and an optional description. Returns the rule group. |
| <a href='custom-ioa#delete_rule_groupsMixin0' title='delete_rule_groupsMixin0'>delete_rule_groupsMixin0</a> | Delete rule groups by ID. |
| <a href='custom-ioa#update_rule_groupMixin0' title='update_rule_groupMixin0'>update_rule_groupMixin0</a> | Update a rule group. The following properties can be modified: name, description, enabled. |
| <a href='custom-ioa#get_rule_types' title='get_rule_types'>get_rule_types</a> | Get rule types by ID. |
| <a href='custom-ioa#get_rules_get' title='get_rules_get'>get_rules_get</a> | Get rules by ID and optionally version in the following format: `ID[:version]`. |
| <a href='custom-ioa#get_rulesMixin0' title='get_rulesMixin0'>get_rulesMixin0</a> | Get rules by ID and optionally version in the following format: `ID[:version]`. The max number of IDs is constrained by URL size. |
| <a href='custom-ioa#create_rule' title='create_rule'>create_rule</a> | Create a rule within a rule group. Returns the rule. |
| <a href='custom-ioa#delete_rules' title='delete_rules'>delete_rules</a> | Delete rules from a rule group by ID. |
| <a href='custom-ioa#update_rules' title='update_rules'>update_rules</a> | Update rules within a rule group. Return the updated rules. |
| <a href='custom-ioa#validate' title='validate'>validate</a> | Validates field values and checks for matches if a test string is provided. |
| <a href='custom-ioa#query_patterns' title='query_patterns'>query_patterns</a> | Get all pattern severity IDs. |
| <a href='custom-ioa#query_platformsMixin0' title='query_platformsMixin0'>query_platformsMixin0</a> | Get all platform IDs. |
| <a href='custom-ioa#query_rule_groups_full' title='query_rule_groups_full'>query_rule_groups_full</a> | Find all rule groups matching the query with optional filter. |
| <a href='custom-ioa#query_rule_groupsMixin0' title='query_rule_groupsMixin0'>query_rule_groupsMixin0</a> | Finds all rule group IDs matching the query with optional filter. |
| <a href='custom-ioa#query_rule_types' title='query_rule_types'>query_rule_types</a> | Get all rule type IDs. |
| <a href='custom-ioa#query_rulesMixin0' title='query_rulesMixin0'>query_rulesMixin0</a> | Finds all rule IDs matching the query with optional filter. |

## D4C Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='d4c-registration#GetCSPMAzureAccount' title='GetCSPMAzureAccount'>GetCSPMAzureAccount</a> | Return information about Azure account registration |
| <a href='d4c-registration#CreateCSPMAzureAccount' title='CreateCSPMAzureAccount'>CreateCSPMAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='d4c-registration#UpdateCSPMAzureAccountClientID' title='UpdateCSPMAzureAccountClientID'>UpdateCSPMAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='d4c-registration#GetCSPMAzureUserScriptsAttachment' title='GetCSPMAzureUserScriptsAttachment'>GetCSPMAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='d4c-registration#GetCSPMAzureUserScripts' title='GetCSPMAzureUserScripts'>GetCSPMAzureUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment |

## Detects
| Operation ID | Description |
| :--- | :--- |
| <a href='detects#GetAggregateDetects' title='GetAggregateDetects'>GetAggregateDetects</a> | Get detect aggregates as specified via json in request body. |
| <a href='detects#UpdateDetectsByIdsV2' title='UpdateDetectsByIdsV2'>UpdateDetectsByIdsV2</a> | Modify the state, assignee, and visibility of detections |
| <a href='detects#GetDetectSummaries' title='GetDetectSummaries'>GetDetectSummaries</a> | View information about detections |
| <a href='detects#QueryDetects' title='QueryDetects'>QueryDetects</a> | Search for detection IDs that match a given query |

## Device Control Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='device-control-policies#queryCombinedDeviceControlPolicyMembers' title='queryCombinedDeviceControlPolicyMembers'>queryCombinedDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='device-control-policies#queryCombinedDeviceControlPolicies' title='queryCombinedDeviceControlPolicies'>queryCombinedDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policies which match the filter criteria |

## Event Streams
| Operation ID | Description |
| :--- | :--- |
| <a href='event-streams#refreshActiveStreamSession' title='refreshActiveStreamSession'>refreshActiveStreamSession</a> | Refresh an active event stream. Use the URL shown in a GET /sensors/entities/datafeed/v2 response. |
| <a href='event-streams#listAvailableStreamsOAuth2' title='listAvailableStreamsOAuth2'>listAvailableStreamsOAuth2</a> | Discover all event streams in your environment |
| <a href='sensor-download#DownloadSensorInstallerById' title='DownloadSensorInstallerById'>DownloadSensorInstallerById</a> | Download sensor installer by SHA256 ID |
| <a href='sensor-download#GetSensorInstallersEntities' title='GetSensorInstallersEntities'>GetSensorInstallersEntities</a> | Get sensor installer details by provided SHA256 IDs |
| <a href='sensor-download#GetSensorInstallersCCIDByQuery' title='GetSensorInstallersCCIDByQuery'>GetSensorInstallersCCIDByQuery</a> | Get CCID to use with sensor installers |
| <a href='sensor-download#GetSensorInstallersByQuery' title='GetSensorInstallersByQuery'>GetSensorInstallersByQuery</a> | Get sensor installer IDs by provided query |
| <a href='cspm-registration#GetCSPMPolicy' title='GetCSPMPolicy'>GetCSPMPolicy</a> | Given a policy ID, returns detailed policy information. |
| <a href='cspm-registration#GetCSPMPolicySettings' title='GetCSPMPolicySettings'>GetCSPMPolicySettings</a> | Returns information about current policy settings. |
| <a href='cspm-registration#UpdateCSPMPolicySettings' title='UpdateCSPMPolicySettings'>UpdateCSPMPolicySettings</a> | Updates a policy setting - can be used to override policy severity or to disable a policy entirely. |
| <a href='cspm-registration#GetCSPMScanSchedule' title='GetCSPMScanSchedule'>GetCSPMScanSchedule</a> | Returns scan schedule configuration for one or more cloud platforms. |
| <a href='cspm-registration#UpdateCSPMScanSchedule' title='UpdateCSPMScanSchedule'>UpdateCSPMScanSchedule</a> | Updates scan schedule configuration for one or more cloud platforms. |

## Falcon Complete Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='Falcon-Complete-Dashboard#AggregateAllowList' title='AggregateAllowList'>AggregateAllowList</a> | Retrieve aggregate allowlist ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateBlockList' title='AggregateBlockList'>AggregateBlockList</a> | Retrieve aggregate blocklist ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateDetections' title='AggregateDetections'>AggregateDetections</a> | Retrieve aggregate detection values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateDeviceCountCollection' title='AggregateDeviceCountCollection'>AggregateDeviceCountCollection</a> | Retrieve aggregate host/devices count based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateEscalations' title='AggregateEscalations'>AggregateEscalations</a> | Retrieve aggregate escalation ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateFCIncidents' title='AggregateFCIncidents'>AggregateFCIncidents</a> | Retrieve aggregate incident values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#AggregateRemediations' title='AggregateRemediations'>AggregateRemediations</a> | Retrieve aggregate remediation ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#QueryAllowListFilter' title='QueryAllowListFilter'>QueryAllowListFilter</a> | Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#QueryBlockListFilter' title='QueryBlockListFilter'>QueryBlockListFilter</a> | Retrieve block listtickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#QueryDetectionIdsByFilter' title='QueryDetectionIdsByFilter'>QueryDetectionIdsByFilter</a> | Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#GetDeviceCountCollectionQueriesByFilter' title='GetDeviceCountCollectionQueriesByFilter'>GetDeviceCountCollectionQueriesByFilter</a> | Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#QueryEscalationsFilter' title='QueryEscalationsFilter'>QueryEscalationsFilter</a> | Retrieve escalation tickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#QueryIncidentIdsByFilter' title='QueryIncidentIdsByFilter'>QueryIncidentIdsByFilter</a> | Retrieve incidents that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#QueryRemediationsFilter' title='QueryRemediationsFilter'>QueryRemediationsFilter</a> | Retrieve remediation tickets that match the provided filter criteria with scrolling enabled |

## Falcon Container
| Operation ID | Description |
| :--- | :--- |
| <a href='falcon-container#GetCredentials' title='GetCredentials'>GetCredentials</a> | Gets the registry credentials |

## Falconx Sandbox
| Operation ID | Description |
| :--- | :--- |
| <a href='falconx-sandbox#GetArtifacts' title='GetArtifacts'>GetArtifacts</a> | Download IOC packs, PCAP files, and other analysis artifacts. |
| <a href='falconx-sandbox#GetSummaryReports' title='GetSummaryReports'>GetSummaryReports</a> | Get a short summary version of a sandbox report. |
| <a href='falconx-sandbox#GetReports' title='GetReports'>GetReports</a> | Get a full sandbox report. |
| <a href='falconx-sandbox#DeleteReport' title='DeleteReport'>DeleteReport</a> | Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint. |
| <a href='falconx-sandbox#GetSubmissions' title='GetSubmissions'>GetSubmissions</a> | Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='falconx-sandbox#Submit' title='Submit'>Submit</a> | Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='falconx-sandbox#QueryReports' title='QueryReports'>QueryReports</a> | Find sandbox reports by providing an FQL filter and paging details. Returns a set of report IDs that match your criteria. |
| <a href='falconx-sandbox#QuerySubmissions' title='QuerySubmissions'>QuerySubmissions</a> | Find submission IDs for uploaded files by providing an FQL filter and paging details. Returns a set of submission IDs that match your criteria. |

## Firewall Management
| Operation ID | Description |
| :--- | :--- |
| <a href='firewall-management#aggregate_events' title='aggregate_events'>aggregate_events</a> | Aggregate events for customer |
| <a href='firewall-management#aggregate_policy_rules' title='aggregate_policy_rules'>aggregate_policy_rules</a> | Aggregate rules within a policy for customer |
| <a href='firewall-management#aggregate_rule_groups' title='aggregate_rule_groups'>aggregate_rule_groups</a> | Aggregate rule groups for customer |
| <a href='firewall-management#aggregate_rules' title='aggregate_rules'>aggregate_rules</a> | Aggregate rules for customer |
| <a href='firewall-management#get_events' title='get_events'>get_events</a> | Get events entities by ID and optionally version |
| <a href='firewall-management#get_firewall_fields' title='get_firewall_fields'>get_firewall_fields</a> | Get the firewall field specifications by ID |
| <a href='firewall-management#get_platforms' title='get_platforms'>get_platforms</a> | Get platforms by ID, e.g., windows or mac or droid |
| <a href='firewall-management#get_policy_containers' title='get_policy_containers'>get_policy_containers</a> | Get policy container entities by policy ID |
| <a href='firewall-management#update_policy_container' title='update_policy_container'>update_policy_container</a> | Update an identified policy container |
| <a href='firewall-management#get_rule_groups' title='get_rule_groups'>get_rule_groups</a> | Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order. |
| <a href='firewall-management#create_rule_group' title='create_rule_group'>create_rule_group</a> | Create new rule group on a platform for a customer with a name and description, and return the ID |
| <a href='firewall-management#delete_rule_groups' title='delete_rule_groups'>delete_rule_groups</a> | Delete rule group entities by ID |
| <a href='firewall-management#update_rule_group' title='update_rule_group'>update_rule_group</a> | Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| <a href='firewall-management#get_rules' title='get_rules'>get_rules</a> | Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string) |
| <a href='firewall-management#query_events' title='query_events'>query_events</a> | Find all event IDs matching the query with filter |
| <a href='firewall-management#query_firewall_fields' title='query_firewall_fields'>query_firewall_fields</a> | Get the firewall field specification IDs for the provided platform |
| <a href='firewall-management#query_platforms' title='query_platforms'>query_platforms</a> | Get the list of platform names |
| <a href='firewall-management#query_policy_rules' title='query_policy_rules'>query_policy_rules</a> | Find all firewall rule IDs matching the query with filter, and return them in precedence order |
| <a href='firewall-management#query_rule_groups' title='query_rule_groups'>query_rule_groups</a> | Find all rule group IDs matching the query with filter |
| <a href='firewall-management#query_rules' title='query_rules'>query_rules</a> | Find all rule IDs matching the query with filter |

## Firewall Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='firewall-policies#queryCombinedFirewallPolicyMembers' title='queryCombinedFirewallPolicyMembers'>queryCombinedFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='firewall-policies#queryCombinedFirewallPolicies' title='queryCombinedFirewallPolicies'>queryCombinedFirewallPolicies</a> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policies which match the filter criteria |

## Host Group
| Operation ID | Description |
| :--- | :--- |
| <a href='host-group#queryCombinedGroupMembers' title='queryCombinedGroupMembers'>queryCombinedGroupMembers</a> | Search for members of a Host Group in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='host-group#queryCombinedHostGroups' title='queryCombinedHostGroups'>queryCombinedHostGroups</a> | Search for Host Groups in your environment by providing an FQL filter and paging details. Returns a set of Host Groups which match the filter criteria |
| <a href='hosts#PerformActionV2' title='PerformActionV2'>PerformActionV2</a> | Take various actions on the hosts in your environment. Contain or lift containment on a host. Delete or restore a host. |
| <a href='hosts#UpdateDeviceTags' title='UpdateDeviceTags'>UpdateDeviceTags</a> | Append or remove one or more Falcon Grouping Tags on one or more hosts. |
| <a href='hosts#GetDeviceDetails' title='GetDeviceDetails'>GetDeviceDetails</a> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API |
| <a href='host-group#performGroupAction' title='performGroupAction'>performGroupAction</a> | Perform the specified action on the Host Groups specified in the request |
| <a href='host-group#getHostGroups' title='getHostGroups'>getHostGroups</a> | Retrieve a set of Host Groups by specifying their IDs |
| <a href='host-group#createHostGroups' title='createHostGroups'>createHostGroups</a> | Create Host Groups by specifying details about the group to create |
| <a href='host-group#deleteHostGroups' title='deleteHostGroups'>deleteHostGroups</a> | Delete a set of Host Groups by specifying their IDs |
| <a href='host-group#updateHostGroups' title='updateHostGroups'>updateHostGroups</a> | Update Host Groups by specifying the ID of the group and details to update |
| <a href='hosts#QueryHiddenDevices' title='QueryHiddenDevices'>QueryHiddenDevices</a> | Retrieve hidden hosts that match the provided filter criteria. |
| <a href='hosts#QueryDevicesByFilterScroll' title='QueryDevicesByFilterScroll'>QueryDevicesByFilterScroll</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria with continuous pagination capability (based on offset pointer which expires after 2 minutes with no maximum limit) |
| <a href='hosts#QueryDevicesByFilter' title='QueryDevicesByFilter'>QueryDevicesByFilter</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria. |
| <a href='host-group#queryGroupMembers' title='queryGroupMembers'>queryGroupMembers</a> | Search for members of a Host Group in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='host-group#queryHostGroups' title='queryHostGroups'>queryHostGroups</a> | Search for Host Groups in your environment by providing an FQL filter and paging details. Returns a set of Host Group IDs which match the filter criteria |

## Hosts
| Operation ID | Description |
| :--- | :--- |
| <a href='hosts#QueryDeviceLoginHistory' title='QueryDeviceLoginHistory'>QueryDeviceLoginHistory</a> | Retrieve details about recent login sessions for a set of devices. |
| <a href='hosts#QueryGetNetworkAddressHistoryV1' title='QueryGetNetworkAddressHistoryV1'>QueryGetNetworkAddressHistoryV1</a> | Retrieve history of IP and MAC addresses of devices. |

## Identity Protection
| Operation ID | Description |
| :--- | :--- |
| <a href='identity-protection#api_preempt_proxy_post_graphql' title='api_preempt_proxy_post_graphql'>api_preempt_proxy_post_graphql</a> | Identity Protection GraphQL API. Allows to retrieve entities, timeline activities, identity-based incidents and security assessment. Allows to perform actions on entities and identity-based incidents. |

## Incidents
| Operation ID | Description |
| :--- | :--- |
| <a href='incidents#CrowdScore' title='CrowdScore'>CrowdScore</a> | Query environment wide CrowdScore and return the entity data |
| <a href='incidents#GetBehaviors' title='GetBehaviors'>GetBehaviors</a> | Get details on behaviors by providing behavior IDs |
| <a href='incidents#PerformIncidentAction' title='PerformIncidentAction'>PerformIncidentAction</a> | Perform a set of actions on one or more incidents, such as adding tags or comments or updating the incident name or description |
| <a href='incidents#GetIncidents' title='GetIncidents'>GetIncidents</a> | Get details on incidents by providing incident IDs |
| <a href='incidents#QueryBehaviors' title='QueryBehaviors'>QueryBehaviors</a> | Search for behaviors by providing an FQL filter, sorting, and paging details |
| <a href='incidents#QueryIncidents' title='QueryIncidents'>QueryIncidents</a> | Search for incidents by providing an FQL filter, sorting, and paging details |

## Installation Tokens
| Operation ID | Description |
| :--- | :--- |
| <a href='installation-tokens#audit_events_read' title='audit_events_read'>audit_events_read</a> | Gets the details of one or more audit events by id. |
| <a href='installation-tokens#customer_settings_read' title='customer_settings_read'>customer_settings_read</a> | Check current installation token settings. |
| <a href='installation-tokens#tokens_read' title='tokens_read'>tokens_read</a> | Gets the details of one or more tokens by id. |
| <a href='installation-tokens#tokens_create' title='tokens_create'>tokens_create</a> | Creates a token. |
| <a href='installation-tokens#tokens_delete' title='tokens_delete'>tokens_delete</a> | Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead. |
| <a href='installation-tokens#tokens_update' title='tokens_update'>tokens_update</a> | Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore. |
| <a href='installation-tokens#audit_events_query' title='audit_events_query'>audit_events_query</a> | Search for audit events by providing an FQL filter and paging details. |
| <a href='installation-tokens#tokens_query' title='tokens_query'>tokens_query</a> | Search for tokens by providing an FQL filter and paging details. |

## Intel
| Operation ID | Description |
| :--- | :--- |
| <a href='intel#QueryIntelActorEntities' title='QueryIntelActorEntities'>QueryIntelActorEntities</a> | Get info about actors that match provided FQL filters. |
| <a href='intel#QueryIntelIndicatorEntities' title='QueryIntelIndicatorEntities'>QueryIntelIndicatorEntities</a> | Get info about indicators that match provided FQL filters. |
| <a href='intel#QueryIntelReportEntities' title='QueryIntelReportEntities'>QueryIntelReportEntities</a> | Get info about reports that match provided FQL filters. |
| <a href='intel#GetIntelActorEntities' title='GetIntelActorEntities'>GetIntelActorEntities</a> | Retrieve specific actors using their actor IDs. |
| <a href='intel#GetIntelIndicatorEntities' title='GetIntelIndicatorEntities'>GetIntelIndicatorEntities</a> | Retrieve specific indicators using their indicator IDs. |
| <a href='intel#GetIntelReportPDF' title='GetIntelReportPDF'>GetIntelReportPDF</a> | Return a Report PDF attachment |
| <a href='intel#GetIntelReportEntities' title='GetIntelReportEntities'>GetIntelReportEntities</a> | Retrieve specific reports using their report IDs. |
| <a href='intel#GetIntelRuleFile' title='GetIntelRuleFile'>GetIntelRuleFile</a> | Download earlier rule sets. |
| <a href='intel#GetLatestIntelRuleFile' title='GetLatestIntelRuleFile'>GetLatestIntelRuleFile</a> | Download the latest rule set. |
| <a href='intel#GetIntelRuleEntities' title='GetIntelRuleEntities'>GetIntelRuleEntities</a> | Retrieve details for rule sets for the specified ids. |
| <a href='intel#QueryIntelActorIds' title='QueryIntelActorIds'>QueryIntelActorIds</a> | Get actor IDs that match provided FQL filters. |
| <a href='intel#QueryIntelIndicatorIds' title='QueryIntelIndicatorIds'>QueryIntelIndicatorIds</a> | Get indicators IDs that match provided FQL filters. |
| <a href='intel#QueryIntelReportIds' title='QueryIntelReportIds'>QueryIntelReportIds</a> | Get report IDs that match provided FQL filters. |
| <a href='intel#QueryIntelRuleIds' title='QueryIntelRuleIds'>QueryIntelRuleIds</a> | Search for rule IDs that match provided filter criteria. |
| <a href='cspm-registration#GetIOAEvents' title='GetIOAEvents'>GetIOAEvents</a> | For CSPM IOA events, gets list of IOA events. |
| <a href='cspm-registration#GetIOAUsers' title='GetIOAUsers'>GetIOAUsers</a> | For CSPM IOA users, gets list of IOA users. |

## IOA Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='ioa-exclusions#getIOAExclusionsV1' title='getIOAExclusionsV1'>getIOAExclusionsV1</a> | Get a set of IOA Exclusions by specifying their IDs |
| <a href='ioa-exclusions#createIOAExclusionsV1' title='createIOAExclusionsV1'>createIOAExclusionsV1</a> | Create the IOA exclusions |
| <a href='ioa-exclusions#deleteIOAExclusionsV1' title='deleteIOAExclusionsV1'>deleteIOAExclusionsV1</a> | Delete the IOA exclusions by id |
| <a href='ioa-exclusions#updateIOAExclusionsV1' title='updateIOAExclusionsV1'>updateIOAExclusionsV1</a> | Update the IOA exclusions |

## IOC
| Operation ID | Description |
| :--- | :--- |
| <a href='ioc#indicator_combined_v1' title='indicator_combined_v1'>indicator_combined_v1</a> | Get Combined for Indicators. |
| <a href='ioc#indicator_get_v1' title='indicator_get_v1'>indicator_get_v1</a> | Get Indicators by ids. |
| <a href='ioc#indicator_create_v1' title='indicator_create_v1'>indicator_create_v1</a> | Create Indicators. |
| <a href='ioc#indicator_delete_v1' title='indicator_delete_v1'>indicator_delete_v1</a> | Delete Indicators by ids. |
| <a href='ioc#indicator_update_v1' title='indicator_update_v1'>indicator_update_v1</a> | Update Indicators. |
| <a href='ioc#indicator_search_v1' title='indicator_search_v1'>indicator_search_v1</a> | Search for Indicators. |
| <a href='ioc#DevicesCount' title='DevicesCount'>DevicesCount</a> | Number of hosts in your customer account that have observed a given custom IOC |
| <a href='ioc#DevicesRanOn' title='DevicesRanOn'>DevicesRanOn</a> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <a href='ioc#ProcessesRanOn' title='ProcessesRanOn'>ProcessesRanOn</a> | Search for processes associated with a custom IOC |
| <a href='ioc#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |

## IOCs
| Operation ID | Description |
| :--- | :--- |
| <a href='iocs#DevicesCount' title='DevicesCount'>DevicesCount</a> | Number of hosts in your customer account that have observed a given custom IOC |
| <a href='iocs#GetIOC' title='GetIOC'>GetIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used. |
| <a href='iocs#CreateIOC' title='CreateIOC'>CreateIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used. |
| <a href='iocs#DeleteIOC' title='DeleteIOC'>DeleteIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used. |
| <a href='iocs#UpdateIOC' title='UpdateIOC'>UpdateIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used. |
| <a href='iocs#DevicesRanOn' title='DevicesRanOn'>DevicesRanOn</a> | Find hosts that have observed a given custom IOC. For details about those hosts, use GET /devices/entities/devices/v1 |
| <a href='iocs#QueryIOCs' title='QueryIOCs'>QueryIOCs</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used. |
| <a href='iocs#ProcessesRanOn' title='ProcessesRanOn'>ProcessesRanOn</a> | Search for processes associated with a custom IOC |
| <a href='iocs#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |

## Kubernetes Protection
| Operation ID | Description |
| :--- | :--- |
| <a href='kubernetes-protection#GetAWSAccountsMixin0' title='GetAWSAccountsMixin0'>GetAWSAccountsMixin0</a> | Provides a list of AWS accounts. |
| <a href='kubernetes-protection#CreateAWSAccount' title='CreateAWSAccount'>CreateAWSAccount</a> | Creates a new AWS account in our system for a customer and generates the installation script |
| <a href='kubernetes-protection#DeleteAWSAccountsMixin0' title='DeleteAWSAccountsMixin0'>DeleteAWSAccountsMixin0</a> | Delete AWS accounts. |
| <a href='kubernetes-protection#UpdateAWSAccount' title='UpdateAWSAccount'>UpdateAWSAccount</a> | Updates the AWS account per the query parameters provided |
| <a href='kubernetes-protection#GetLocations' title='GetLocations'>GetLocations</a> | Provides the cloud locations acknowledged by the Kubernetes Protection service |
| <a href='kubernetes-protection#GetHelmValuesYaml' title='GetHelmValuesYaml'>GetHelmValuesYaml</a> | Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart |
| <a href='kubernetes-protection#RegenerateAPIKey' title='RegenerateAPIKey'>RegenerateAPIKey</a> | Regenerate API key for docker registry integrations |
| <a href='kubernetes-protection#GetClusters' title='GetClusters'>GetClusters</a> | Provides the clusters acknowledged by the Kubernetes Protection service |
| <a href='kubernetes-protection#TriggerScan' title='TriggerScan'>TriggerScan</a> | Triggers a dry run or a full scan of a customer's kubernetes footprint |

## MalQuery
| Operation ID | Description |
| :--- | :--- |
| <a href='malquery#GetMalQueryQuotasV1' title='GetMalQueryQuotasV1'>GetMalQueryQuotasV1</a> | Get information about search and download quotas in your environment |
| <a href='malquery#PostMalQueryFuzzySearchV1' title='PostMalQueryFuzzySearchV1'>PostMalQueryFuzzySearchV1</a> | Search Falcon MalQuery quickly, but with more potential for false positives. Search for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. |
| <a href='malquery#GetMalQueryDownloadV1' title='GetMalQueryDownloadV1'>GetMalQueryDownloadV1</a> | Download a file indexed by MalQuery. Specify the file using its SHA256. Only one file is supported at this time |
| <a href='malquery#GetMalQueryMetadataV1' title='GetMalQueryMetadataV1'>GetMalQueryMetadataV1</a> | Retrieve indexed files metadata by their hash |
| <a href='malquery#GetMalQueryRequestV1' title='GetMalQueryRequestV1'>GetMalQueryRequestV1</a> | Check the status and results of an asynchronous request, such as hunt or exact-search. Supports a single request id at this time. |
| <a href='malquery#GetMalQueryEntitiesSamplesFetchV1' title='GetMalQueryEntitiesSamplesFetchV1'>GetMalQueryEntitiesSamplesFetchV1</a> | Fetch a zip archive with password 'infected' containing the samples. Call this once the /entities/samples-multidownload request has finished processing |
| <a href='malquery#PostMalQueryEntitiesSamplesMultidownloadV1' title='PostMalQueryEntitiesSamplesMultidownloadV1'>PostMalQueryEntitiesSamplesMultidownloadV1</a> | Schedule samples for download. Use the result id with the /request endpoint to check if the download is ready after which you can call the /entities/samples-fetch to get the zip |
| <a href='malquery#PostMalQueryExactSearchV1' title='PostMalQueryExactSearchV1'>PostMalQueryExactSearchV1</a> | Search Falcon MalQuery for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. You can filter results on criteria such as file type, file size and first seen date. Returns a request id which can be used with the /request endpoint |
| <a href='malquery#PostMalQueryHuntV1' title='PostMalQueryHuntV1'>PostMalQueryHuntV1</a> | Schedule a YARA-based search for execution. Returns a request id which can be used with the /request endpoint |

## ML Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='ml-exclusions#getMLExclusionsV1' title='getMLExclusionsV1'>getMLExclusionsV1</a> | Get a set of ML Exclusions by specifying their IDs |
| <a href='ml-exclusions#createMLExclusionsV1' title='createMLExclusionsV1'>createMLExclusionsV1</a> | Create the ML exclusions |
| <a href='ml-exclusions#deleteMLExclusionsV1' title='deleteMLExclusionsV1'>deleteMLExclusionsV1</a> | Delete the ML exclusions by id |
| <a href='ml-exclusions#updateMLExclusionsV1' title='updateMLExclusionsV1'>updateMLExclusionsV1</a> | Update the ML exclusions |
| <a href='prevention-policies#performPreventionPoliciesAction' title='performPreventionPoliciesAction'>performPreventionPoliciesAction</a> | Perform the specified action on the Prevention Policies specified in the request |
| <a href='prevention-policies#setPreventionPoliciesPrecedence' title='setPreventionPoliciesPrecedence'>setPreventionPoliciesPrecedence</a> | Sets the precedence of Prevention Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='prevention-policies#getPreventionPolicies' title='getPreventionPolicies'>getPreventionPolicies</a> | Retrieve a set of Prevention Policies by specifying their IDs |
| <a href='prevention-policies#createPreventionPolicies' title='createPreventionPolicies'>createPreventionPolicies</a> | Create Prevention Policies by specifying details about the policy to create |
| <a href='prevention-policies#deletePreventionPolicies' title='deletePreventionPolicies'>deletePreventionPolicies</a> | Delete a set of Prevention Policies by specifying their IDs |
| <a href='prevention-policies#updatePreventionPolicies' title='updatePreventionPolicies'>updatePreventionPolicies</a> | Update Prevention Policies by specifying the ID of the policy and details to update |
| <a href='response-policies#performRTResponsePoliciesAction' title='performRTResponsePoliciesAction'>performRTResponsePoliciesAction</a> | Perform the specified action on the Response Policies specified in the request |
| <a href='response-policies#setRTResponsePoliciesPrecedence' title='setRTResponsePoliciesPrecedence'>setRTResponsePoliciesPrecedence</a> | Sets the precedence of Response Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='response-policies#getRTResponsePolicies' title='getRTResponsePolicies'>getRTResponsePolicies</a> | Retrieve a set of Response Policies by specifying their IDs |
| <a href='response-policies#createRTResponsePolicies' title='createRTResponsePolicies'>createRTResponsePolicies</a> | Create Response Policies by specifying details about the policy to create |
| <a href='response-policies#deleteRTResponsePolicies' title='deleteRTResponsePolicies'>deleteRTResponsePolicies</a> | Delete a set of Response Policies by specifying their IDs |
| <a href='response-policies#updateRTResponsePolicies' title='updateRTResponsePolicies'>updateRTResponsePolicies</a> | Update Response Policies by specifying the ID of the policy and details to update |
| <a href='sensor-update-policies#performSensorUpdatePoliciesAction' title='performSensorUpdatePoliciesAction'>performSensorUpdatePoliciesAction</a> | Perform the specified action on the Sensor Update Policies specified in the request |
| <a href='sensor-update-policies#setSensorUpdatePoliciesPrecedence' title='setSensorUpdatePoliciesPrecedence'>setSensorUpdatePoliciesPrecedence</a> | Sets the precedence of Sensor Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='sensor-update-policies#getSensorUpdatePolicies' title='getSensorUpdatePolicies'>getSensorUpdatePolicies</a> | Retrieve a set of Sensor Update Policies by specifying their IDs |
| <a href='sensor-update-policies#createSensorUpdatePolicies' title='createSensorUpdatePolicies'>createSensorUpdatePolicies</a> | Create Sensor Update Policies by specifying details about the policy to create |
| <a href='sensor-update-policies#deleteSensorUpdatePolicies' title='deleteSensorUpdatePolicies'>deleteSensorUpdatePolicies</a> | Delete a set of Sensor Update Policies by specifying their IDs |
| <a href='sensor-update-policies#updateSensorUpdatePolicies' title='updateSensorUpdatePolicies'>updateSensorUpdatePolicies</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update |
| <a href='sensor-update-policies#getSensorUpdatePoliciesV2' title='getSensorUpdatePoliciesV2'>getSensorUpdatePoliciesV2</a> | Retrieve a set of Sensor Update Policies with additional support for uninstall protection by specifying their IDs |
| <a href='sensor-update-policies#createSensorUpdatePoliciesV2' title='createSensorUpdatePoliciesV2'>createSensorUpdatePoliciesV2</a> | Create Sensor Update Policies by specifying details about the policy to create with additional support for uninstall protection |
| <a href='sensor-update-policies#updateSensorUpdatePoliciesV2' title='updateSensorUpdatePoliciesV2'>updateSensorUpdatePoliciesV2</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update with additional support for uninstall protection |

## MSSP (Flight Control)
| Operation ID | Description |
| :--- | :--- |
| <a href='mssp#getChildren' title='getChildren'>getChildren</a> | Get link to child customer by child CID(s) |
| <a href='mssp#getCIDGroupMembersBy' title='getCIDGroupMembersBy'>getCIDGroupMembersBy</a> | Get CID Group members by CID Group IDs. |
| <a href='mssp#addCIDGroupMembers' title='addCIDGroupMembers'>addCIDGroupMembers</a> | Add new CID Group member. |
| <a href='mssp#deleteCIDGroupMembers' title='deleteCIDGroupMembers'>deleteCIDGroupMembers</a> | Delete CID Group members entry. |
| <a href='mssp#getCIDGroupById' title='getCIDGroupById'>getCIDGroupById</a> | Get CID Group(s) by ID(s). |
| <a href='mssp#createCIDGroups' title='createCIDGroups'>createCIDGroups</a> | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| <a href='mssp#deleteCIDGroups' title='deleteCIDGroups'>deleteCIDGroups</a> | Delete CID Group(s) by ID(s). |
| <a href='mssp#updateCIDGroups' title='updateCIDGroups'>updateCIDGroups</a> | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| <a href='mssp#getRolesByID' title='getRolesByID'>getRolesByID</a> | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| <a href='mssp#addRole' title='addRole'>addRole</a> | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| <a href='mssp#deletedRoles' title='deletedRoles'>deletedRoles</a> | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| <a href='mssp#getUserGroupMembersByID' title='getUserGroupMembersByID'>getUserGroupMembersByID</a> | Get User Group members by User Group ID(s). |
| <a href='mssp#addUserGroupMembers' title='addUserGroupMembers'>addUserGroupMembers</a> | Add new User Group member. Maximum 500 members allowed per User Group. |
| <a href='mssp#deleteUserGroupMembers' title='deleteUserGroupMembers'>deleteUserGroupMembers</a> | Delete User Group members entry. |
| <a href='mssp#getUserGroupsByID' title='getUserGroupsByID'>getUserGroupsByID</a> | Get User Group by ID(s). |
| <a href='mssp#createUserGroups' title='createUserGroups'>createUserGroups</a> | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| <a href='mssp#deleteUserGroups' title='deleteUserGroups'>deleteUserGroups</a> | Delete User Group(s) by ID(s). |
| <a href='mssp#updateUserGroups' title='updateUserGroups'>updateUserGroups</a> | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| <a href='mssp#queryChildren' title='queryChildren'>queryChildren</a> | Query for customers linked as children |
| <a href='mssp#queryCIDGroupMembers' title='queryCIDGroupMembers'>queryCIDGroupMembers</a> | Query a CID Groups members by associated CID. |
| <a href='mssp#queryCIDGroups' title='queryCIDGroups'>queryCIDGroups</a> | Query CID Groups. |
| <a href='mssp#queryRoles' title='queryRoles'>queryRoles</a> | Query MSSP Role assignment. At least one of CID Group ID or User Group ID should also be provided. Role ID is optional. |
| <a href='mssp#queryUserGroupMembers' title='queryUserGroupMembers'>queryUserGroupMembers</a> | Query User Group member by User UUID. |
| <a href='mssp#queryUserGroups' title='queryUserGroups'>queryUserGroups</a> | Query User Groups. |

## OAuth2
| Operation ID | Description |
| :--- | :--- |
| <a href='oauth2#oauth2RevokeToken' title='oauth2RevokeToken'>oauth2RevokeToken</a> | Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan. |
| <a href='oauth2#oauth2AccessToken' title='oauth2AccessToken'>oauth2AccessToken</a> | Generate an OAuth2 access token |

## Overwatch Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='Overwatch-Dashboard#AggregatesDetectionsGlobalCounts' title='AggregatesDetectionsGlobalCounts'>AggregatesDetectionsGlobalCounts</a> | Get the total number of detections pushed across all customers |
| <a href='Overwatch-Dashboard#AggregatesEventsCollections' title='AggregatesEventsCollections'>AggregatesEventsCollections</a> | Get OverWatch detection event collection info by providing an aggregate query |
| <a href='Overwatch-Dashboard#AggregatesEvents' title='AggregatesEvents'>AggregatesEvents</a> | Get aggregate OverWatch detection event info by providing an aggregate query |
| <a href='Overwatch-Dashboard#AggregatesIncidentsGlobalCounts' title='AggregatesIncidentsGlobalCounts'>AggregatesIncidentsGlobalCounts</a> | Get the total number of incidents pushed across all customers |
| <a href='Overwatch-Dashboard#AggregatesOWEventsGlobalCounts' title='AggregatesOWEventsGlobalCounts'>AggregatesOWEventsGlobalCounts</a> | Get the total number of OverWatch events across all customers |

## Prevention Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='prevention-policies#queryCombinedPreventionPolicyMembers' title='queryCombinedPreventionPolicyMembers'>queryCombinedPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='prevention-policies#queryCombinedPreventionPolicies' title='queryCombinedPreventionPolicies'>queryCombinedPreventionPolicies</a> | Search for Prevention Policies in your environment by providing an FQL filter and paging details. Returns a set of Prevention Policies which match the filter criteria |

## Quarantine
| Operation ID | Description |
| :--- | :--- |
| <a href='quarantine#ActionUpdateCount' title='ActionUpdateCount'>ActionUpdateCount</a> | Returns count of potentially affected quarantined files for each action. |
| <a href='quarantine#GetAggregateFiles' title='GetAggregateFiles'>GetAggregateFiles</a> | Get quarantine file aggregates as specified via json in request body. |
| <a href='quarantine#GetQuarantineFiles' title='GetQuarantineFiles'>GetQuarantineFiles</a> | Get quarantine file metadata for specified ids. |
| <a href='quarantine#UpdateQuarantinedDetectsByIds' title='UpdateQuarantinedDetectsByIds'>UpdateQuarantinedDetectsByIds</a> | Apply action by quarantine file ids |
| <a href='quarantine#QueryQuarantineFiles' title='QueryQuarantineFiles'>QueryQuarantineFiles</a> | Get quarantine file ids that match the provided filter criteria. |
| <a href='quarantine#UpdateQfByQuery' title='UpdateQfByQuery'>UpdateQfByQuery</a> | Apply quarantine file actions by query. |

## Quick Scan
| Operation ID | Description |
| :--- | :--- |
| <a href='quick-scan#GetScansAggregates' title='GetScansAggregates'>GetScansAggregates</a> | Get scans aggregations as specified via json in request body. |
| <a href='quick-scan#GetScans' title='GetScans'>GetScans</a> | Check the status of a volume scan. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='quick-scan#ScanSamples' title='ScanSamples'>ScanSamples</a> | Submit a volume of files for ml scanning. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='quick-scan#QuerySubmissionsMixin0' title='QuerySubmissionsMixin0'>QuerySubmissionsMixin0</a> | Find IDs for submitted scans by providing an FQL filter and paging details. Returns a set of volume IDs that match your criteria. |

## Real Time Response
| Operation ID | Description |
| :--- | :--- |
| <a href='real-time-response#RTR_AggregateSessions' title='RTR_AggregateSessions'>RTR_AggregateSessions</a> | Get aggregates on session data. |
| <a href='real-time-response#BatchActiveResponderCmd' title='BatchActiveResponderCmd'>BatchActiveResponderCmd</a> | Batch executes a RTR active-responder command across the hosts mapped to the given batch ID. |

## Real Time Response Admin
| Operation ID | Description |
| :--- | :--- |
| <a href='real-time-response-admin#BatchAdminCmd' title='BatchAdminCmd'>BatchAdminCmd</a> | Batch executes a RTR administrator command across the hosts mapped to the given batch ID. |
| <a href='real-time-response#BatchCmd' title='BatchCmd'>BatchCmd</a> | Batch executes a RTR read-only command across the hosts mapped to the given batch ID. |
| <a href='real-time-response#BatchGetCmdStatus' title='BatchGetCmdStatus'>BatchGetCmdStatus</a> | Retrieves the status of the specified batch get command.  Will return successful files when they are finished processing. |
| <a href='real-time-response#BatchGetCmd' title='BatchGetCmd'>BatchGetCmd</a> | Batch executes `get` command across hosts to retrieve files. After this call is made `GET /real-time-response/combined/batch-get-command/v1` is used to query for the results. |
| <a href='real-time-response#BatchInitSessions' title='BatchInitSessions'>BatchInitSessions</a> | Batch initialize a RTR session on multiple hosts.  Before any RTR commands can be used, an active session is needed on the host. |
| <a href='real-time-response#BatchRefreshSessions' title='BatchRefreshSessions'>BatchRefreshSessions</a> | Batch refresh a RTR session on multiple hosts. RTR sessions will expire after 10 minutes unless refreshed. |
| <a href='real-time-response#RTR_CheckActiveResponderCommandStatus' title='RTR_CheckActiveResponderCommandStatus'>RTR_CheckActiveResponderCommandStatus</a> | Get status of an executed active-responder command on a single host. |
| <a href='real-time-response#RTR_ExecuteActiveResponderCommand' title='RTR_ExecuteActiveResponderCommand'>RTR_ExecuteActiveResponderCommand</a> | Execute an active responder command on a single host. |
| <a href='real-time-response-admin#RTR_CheckAdminCommandStatus' title='RTR_CheckAdminCommandStatus'>RTR_CheckAdminCommandStatus</a> | Get status of an executed RTR administrator command on a single host. |
| <a href='real-time-response-admin#RTR_ExecuteAdminCommand' title='RTR_ExecuteAdminCommand'>RTR_ExecuteAdminCommand</a> | Execute a RTR administrator command on a single host. |
| <a href='real-time-response#RTR_CheckCommandStatus' title='RTR_CheckCommandStatus'>RTR_CheckCommandStatus</a> | Get status of an executed command on a single host. |
| <a href='real-time-response#RTR_ExecuteCommand' title='RTR_ExecuteCommand'>RTR_ExecuteCommand</a> | Execute a command on a single host. |
| <a href='real-time-response#RTR_GetExtractedFileContents' title='RTR_GetExtractedFileContents'>RTR_GetExtractedFileContents</a> | Get RTR extracted file contents for specified session and sha256. |
| <a href='real-time-response#RTR_ListFiles' title='RTR_ListFiles'>RTR_ListFiles</a> | Get a list of files for the specified RTR session. |
| <a href='real-time-response#RTR_DeleteFile' title='RTR_DeleteFile'>RTR_DeleteFile</a> | Delete a RTR session file. |
| <a href='real-time-response-admin#RTR_GetPut_Files' title='RTR_GetPut_Files'>RTR_GetPut_Files</a> | Get put-files based on the ID's given. These are used for the RTR `put` command. |
| <a href='real-time-response-admin#RTR_CreatePut_Files' title='RTR_CreatePut_Files'>RTR_CreatePut_Files</a> | Upload a new put-file to use for the RTR `put` command. |
| <a href='real-time-response-admin#RTR_DeletePut_Files' title='RTR_DeletePut_Files'>RTR_DeletePut_Files</a> | Delete a put-file based on the ID given.  Can only delete one file at a time. |
| <a href='real-time-response#RTR_ListQueuedSessions' title='RTR_ListQueuedSessions'>RTR_ListQueuedSessions</a> | Get queued session metadata by session ID. |
| <a href='real-time-response#RTR_DeleteQueuedSession' title='RTR_DeleteQueuedSession'>RTR_DeleteQueuedSession</a> | Delete a queued session command |
| <a href='real-time-response#RTR_PulseSession' title='RTR_PulseSession'>RTR_PulseSession</a> | Refresh a session timeout on a single host. |
| <a href='real-time-response-admin#RTR_GetScripts' title='RTR_GetScripts'>RTR_GetScripts</a> | Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command. |
| <a href='real-time-response-admin#RTR_CreateScripts' title='RTR_CreateScripts'>RTR_CreateScripts</a> | Upload a new custom-script to use for the RTR `runscript` command. |
| <a href='real-time-response-admin#RTR_DeleteScripts' title='RTR_DeleteScripts'>RTR_DeleteScripts</a> | Delete a custom-script based on the ID given.  Can only delete one script at a time. |
| <a href='real-time-response-admin#RTR_UpdateScripts' title='RTR_UpdateScripts'>RTR_UpdateScripts</a> | Upload a new scripts to replace an existing one. |
| <a href='real-time-response#RTR_ListSessions' title='RTR_ListSessions'>RTR_ListSessions</a> | Get session metadata by session id. |
| <a href='real-time-response#RTR_InitSession' title='RTR_InitSession'>RTR_InitSession</a> | Initialize a new session with the RTR cloud. |
| <a href='real-time-response#RTR_DeleteSession' title='RTR_DeleteSession'>RTR_DeleteSession</a> | Delete a session. |
| <a href='real-time-response-admin#RTR_ListPut_Files' title='RTR_ListPut_Files'>RTR_ListPut_Files</a> | Get a list of put-file ID's that are available to the user for the `put` command. |
| <a href='real-time-response-admin#RTR_ListScripts' title='RTR_ListScripts'>RTR_ListScripts</a> | Get a list of custom-script ID's that are available to the user for the `runscript` command. |
| <a href='real-time-response#RTR_ListAllSessions' title='RTR_ListAllSessions'>RTR_ListAllSessions</a> | Get a list of session_ids. |

## Recon
| Operation ID | Description |
| :--- | :--- |
| <a href='recon#AggregateNotificationsV1' title='AggregateNotificationsV1'>AggregateNotificationsV1</a> | Get notification aggregates as specified via JSON in request body. |
| <a href='recon#PreviewRuleV1' title='PreviewRuleV1'>PreviewRuleV1</a> | Preview rules notification count and distribution. This will return aggregations on: channel, count, site. |
| <a href='recon#GetActionsV1' title='GetActionsV1'>GetActionsV1</a> | Get actions based on their IDs. IDs can be retrieved using the GET /queries/actions/v1 endpoint. |
| <a href='recon#CreateActionsV1' title='CreateActionsV1'>CreateActionsV1</a> | Create actions for a monitoring rule. Accepts a list of actions that will be attached to the monitoring rule. |
| <a href='recon#DeleteActionV1' title='DeleteActionV1'>DeleteActionV1</a> | Delete an action from a monitoring rule based on the action ID. |
| <a href='recon#UpdateActionV1' title='UpdateActionV1'>UpdateActionV1</a> | Update an action for a monitoring rule. |
| <a href='recon#GetNotificationsDetailedTranslatedV1' title='GetNotificationsDetailedTranslatedV1'>GetNotificationsDetailedTranslatedV1</a> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match.This endpoint will return translated notification content. The only target language available is English. A single notification can be translated per request |
| <a href='recon#GetNotificationsDetailedV1' title='GetNotificationsDetailedV1'>GetNotificationsDetailedV1</a> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match. |
| <a href='recon#GetNotificationsTranslatedV1' title='GetNotificationsTranslatedV1'>GetNotificationsTranslatedV1</a> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. This endpoint will return translated notification content. The only target language available is English. |
| <a href='recon#GetNotificationsV1' title='GetNotificationsV1'>GetNotificationsV1</a> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. |
| <a href='recon#DeleteNotificationsV1' title='DeleteNotificationsV1'>DeleteNotificationsV1</a> | Delete notifications based on IDs. Notifications cannot be recovered after they are deleted. |
| <a href='recon#UpdateNotificationsV1' title='UpdateNotificationsV1'>UpdateNotificationsV1</a> | Update notification status or assignee. Accepts bulk requests |
| <a href='recon#GetRulesV1' title='GetRulesV1'>GetRulesV1</a> | Get monitoring rules rules by provided IDs. |
| <a href='recon#CreateRulesV1' title='CreateRulesV1'>CreateRulesV1</a> | Create monitoring rules. |
| <a href='recon#DeleteRulesV1' title='DeleteRulesV1'>DeleteRulesV1</a> | Delete monitoring rules. |
| <a href='recon#UpdateRulesV1' title='UpdateRulesV1'>UpdateRulesV1</a> | Update monitoring rules. |
| <a href='recon#QueryActionsV1' title='QueryActionsV1'>QueryActionsV1</a> | Query actions based on provided criteria. Use the IDs from this response to get the action entities on GET /entities/actions/v1. |
| <a href='recon#QueryNotificationsV1' title='QueryNotificationsV1'>QueryNotificationsV1</a> | Query notifications based on provided criteria. Use the IDs from this response to get the notification entities on GET /entities/notifications/v1 or GET /entities/notifications-detailed/v1. |
| <a href='recon#QueryRulesV1' title='QueryRulesV1'>QueryRulesV1</a> | Query monitoring rules based on provided criteria. Use the IDs from this response to fetch the rules on /entities/rules/v1. |

## Report Executions
| Operation ID | Description |
| :--- | :--- |
| <a href='report-executions#report_executions_download_get' title='report_executions_download_get'>report_executions_download_get</a> | Get report entity download |
| <a href='report-executions#report_executions_get' title='report_executions_get'>report_executions_get</a> | Retrieve report details for the provided report IDs. |

## Response Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='response-policies#queryCombinedRTResponsePolicyMembers' title='queryCombinedRTResponsePolicyMembers'>queryCombinedRTResponsePolicyMembers</a> | Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='response-policies#queryCombinedRTResponsePolicies' title='queryCombinedRTResponsePolicies'>queryCombinedRTResponsePolicies</a> | Search for Response Policies in your environment by providing an FQL filter and paging details. Returns a set of Response Policies which match the filter criteria |

## Sample Uploads
| Operation ID | Description |
| :--- | :--- |
| <a href='sample-uploads#GetSampleV3' title='GetSampleV3'>GetSampleV3</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='sample-uploads#UploadSampleV3' title='UploadSampleV3'>UploadSampleV3</a> | Upload a file for further cloud analysis. After uploading, call the specific analysis API endpoint. |
| <a href='sample-uploads#DeleteSampleV3' title='DeleteSampleV3'>DeleteSampleV3</a> | Removes a sample, including file, meta and submissions from the collection |
| <a href='falconx-sandbox#QuerySampleV1' title='QuerySampleV1'>QuerySampleV1</a> | Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200 |

## Scheduled Reports
| Operation ID | Description |
| :--- | :--- |
| <a href='scheduled-reports#scheduled_reports_get' title='scheduled_reports_get'>scheduled_reports_get</a> | Retrieve scheduled reports for the provided report IDs. |
| <a href='report-executions#report_executions_query' title='report_executions_query'>report_executions_query</a> | Find all report execution IDs matching the query with filter |
| <a href='scheduled-reports#scheduled_reports_query' title='scheduled_reports_query'>scheduled_reports_query</a> | Find all report IDs matching the query with filter |
| <a href='falconx-sandbox#GetSampleV2' title='GetSampleV2'>GetSampleV2</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='falconx-sandbox#UploadSampleV2' title='UploadSampleV2'>UploadSampleV2</a> | Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file. |
| <a href='falconx-sandbox#DeleteSampleV2' title='DeleteSampleV2'>DeleteSampleV2</a> | Removes a sample, including file, meta and submissions from the collection |

## Sensor Download
| Operation ID | Description |
| :--- | :--- |
| <a href='sensor-download#GetCombinedSensorInstallersByQuery' title='GetCombinedSensorInstallersByQuery'>GetCombinedSensorInstallersByQuery</a> | Get sensor installer details by provided query |

## Sensor Update Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='sensor-update-policies#revealUninstallToken' title='revealUninstallToken'>revealUninstallToken</a> | Reveals an uninstall token for a specific device. To retrieve the bulk maintenance token pass the value 'MAINTENANCE' as the value for 'device_id' |
| <a href='sensor-update-policies#queryCombinedSensorUpdateBuilds' title='queryCombinedSensorUpdateBuilds'>queryCombinedSensorUpdateBuilds</a> | Retrieve available builds for use with Sensor Update Policies |
| <a href='sensor-update-policies#queryCombinedSensorUpdatePolicyMembers' title='queryCombinedSensorUpdatePolicyMembers'>queryCombinedSensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='sensor-update-policies#queryCombinedSensorUpdatePolicies' title='queryCombinedSensorUpdatePolicies'>queryCombinedSensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='sensor-update-policies#queryCombinedSensorUpdatePoliciesV2' title='queryCombinedSensorUpdatePoliciesV2'>queryCombinedSensorUpdatePoliciesV2</a> | Search for Sensor Update Policies with additional support for uninstall protection in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='device-control-policies#performDeviceControlPoliciesAction' title='performDeviceControlPoliciesAction'>performDeviceControlPoliciesAction</a> | Perform the specified action on the Device Control Policies specified in the request |
| <a href='device-control-policies#setDeviceControlPoliciesPrecedence' title='setDeviceControlPoliciesPrecedence'>setDeviceControlPoliciesPrecedence</a> | Sets the precedence of Device Control Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='device-control-policies#getDeviceControlPolicies' title='getDeviceControlPolicies'>getDeviceControlPolicies</a> | Retrieve a set of Device Control Policies by specifying their IDs |
| <a href='device-control-policies#createDeviceControlPolicies' title='createDeviceControlPolicies'>createDeviceControlPolicies</a> | Create Device Control Policies by specifying details about the policy to create |
| <a href='device-control-policies#deleteDeviceControlPolicies' title='deleteDeviceControlPolicies'>deleteDeviceControlPolicies</a> | Delete a set of Device Control Policies by specifying their IDs |
| <a href='device-control-policies#updateDeviceControlPolicies' title='updateDeviceControlPolicies'>updateDeviceControlPolicies</a> | Update Device Control Policies by specifying the ID of the policy and details to update |
| <a href='firewall-policies#performFirewallPoliciesAction' title='performFirewallPoliciesAction'>performFirewallPoliciesAction</a> | Perform the specified action on the Firewall Policies specified in the request |
| <a href='firewall-policies#setFirewallPoliciesPrecedence' title='setFirewallPoliciesPrecedence'>setFirewallPoliciesPrecedence</a> | Sets the precedence of Firewall Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='firewall-policies#getFirewallPolicies' title='getFirewallPolicies'>getFirewallPolicies</a> | Retrieve a set of Firewall Policies by specifying their IDs |
| <a href='firewall-policies#createFirewallPolicies' title='createFirewallPolicies'>createFirewallPolicies</a> | Create Firewall Policies by specifying details about the policy to create |
| <a href='firewall-policies#deleteFirewallPolicies' title='deleteFirewallPolicies'>deleteFirewallPolicies</a> | Delete a set of Firewall Policies by specifying their IDs |
| <a href='firewall-policies#updateFirewallPolicies' title='updateFirewallPolicies'>updateFirewallPolicies</a> | Update Firewall Policies by specifying the ID of the policy and details to update |

## Sensor Visibility Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='sensor-visibility-exclusions#getSensorVisibilityExclusionsV1' title='getSensorVisibilityExclusionsV1'>getSensorVisibilityExclusionsV1</a> | Get a set of Sensor Visibility Exclusions by specifying their IDs |
| <a href='sensor-visibility-exclusions#createSVExclusionsV1' title='createSVExclusionsV1'>createSVExclusionsV1</a> | Create the sensor visibility exclusions |
| <a href='sensor-visibility-exclusions#deleteSensorVisibilityExclusionsV1' title='deleteSensorVisibilityExclusionsV1'>deleteSensorVisibilityExclusionsV1</a> | Delete the sensor visibility exclusions by id |
| <a href='sensor-visibility-exclusions#updateSensorVisibilityExclusionsV1' title='updateSensorVisibilityExclusionsV1'>updateSensorVisibilityExclusionsV1</a> | Update the sensor visibility exclusions |
| <a href='device-control-policies#queryDeviceControlPolicyMembers' title='queryDeviceControlPolicyMembers'>queryDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='device-control-policies#queryDeviceControlPolicies' title='queryDeviceControlPolicies'>queryDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing an FQL filter and paging details. Returns a set of Device Control Policy IDs which match the filter criteria |
| <a href='firewall-policies#queryFirewallPolicyMembers' title='queryFirewallPolicyMembers'>queryFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='firewall-policies#queryFirewallPolicies' title='queryFirewallPolicies'>queryFirewallPolicies</a> | Search for Firewall Policies in your environment by providing an FQL filter and paging details. Returns a set of Firewall Policy IDs which match the filter criteria |
| <a href='ioa-exclusions#queryIOAExclusionsV1' title='queryIOAExclusionsV1'>queryIOAExclusionsV1</a> | Search for IOA exclusions. |
| <a href='ml-exclusions#queryMLExclusionsV1' title='queryMLExclusionsV1'>queryMLExclusionsV1</a> | Search for ML exclusions. |
| <a href='prevention-policies#queryPreventionPolicyMembers' title='queryPreventionPolicyMembers'>queryPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='prevention-policies#queryPreventionPolicies' title='queryPreventionPolicies'>queryPreventionPolicies</a> | Search for Prevention Policies in your environment by providing an FQL filter and paging details. Returns a set of Prevention Policy IDs which match the filter criteria |
| <a href='response-policies#queryRTResponsePolicyMembers' title='queryRTResponsePolicyMembers'>queryRTResponsePolicyMembers</a> | Search for members of a Response policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='response-policies#queryRTResponsePolicies' title='queryRTResponsePolicies'>queryRTResponsePolicies</a> | Search for Response Policies in your environment by providing an FQL filter with sort and/or paging details. This returns a set of Response Policy IDs that match the given criteria. |
| <a href='sensor-update-policies#querySensorUpdatePolicyMembers' title='querySensorUpdatePolicyMembers'>querySensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='sensor-update-policies#querySensorUpdatePolicies' title='querySensorUpdatePolicies'>querySensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Sensor Update Policy IDs which match the filter criteria |
| <a href='sensor-visibility-exclusions#querySensorVisibilityExclusionsV1' title='querySensorVisibilityExclusionsV1'>querySensorVisibilityExclusionsV1</a> | Search for sensor visibility exclusions. |
| <a href='iocs#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |

## Spotlight Vulnerabilities
| Operation ID | Description |
| :--- | :--- |
| <a href='spotlight-vulnerabilities#getRemediationsV2' title='getRemediationsV2'>getRemediationsV2</a> | Get details on remediation by providing one or more IDs |
| <a href='spotlight-vulnerabilities#getVulnerabilities' title='getVulnerabilities'>getVulnerabilities</a> | Get details on vulnerabilities by providing one or more IDs |
| <a href='spotlight-vulnerabilities#queryVulnerabilities' title='queryVulnerabilities'>queryVulnerabilities</a> | Search for Vulnerabilities in your environment by providing an FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria |

## User Management
| Operation ID | Description |
| :--- | :--- |
| <a href='user-management#GetRoles' title='GetRoles'>GetRoles</a> | Get info about a role |
| <a href='user-management#GrantUserRoleIds' title='GrantUserRoleIds'>GrantUserRoleIds</a> | Assign one or more roles to a user |
| <a href='user-management#RevokeUserRoleIds' title='RevokeUserRoleIds'>RevokeUserRoleIds</a> | Revoke one or more roles from a user |
| <a href='user-management#GetAvailableRoleIds' title='GetAvailableRoleIds'>GetAvailableRoleIds</a> | Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='user-management#GetUserRoleIds' title='GetUserRoleIds'>GetUserRoleIds</a> | Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='user-management#RetrieveUser' title='RetrieveUser'>RetrieveUser</a> | Get info about a user |
| <a href='user-management#CreateUser' title='CreateUser'>CreateUser</a> | Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1 |
| <a href='user-management#DeleteUser' title='DeleteUser'>DeleteUser</a> | Delete a user permanently |
| <a href='user-management#UpdateUser' title='UpdateUser'>UpdateUser</a> | Modify an existing user's first or last name |
| <a href='user-management#RetrieveEmailsByCID' title='RetrieveEmailsByCID'>RetrieveEmailsByCID</a> | List the usernames (usually an email address) for all users in your customer account |
| <a href='user-management#RetrieveUserUUIDsByCID' title='RetrieveUserUUIDsByCID'>RetrieveUserUUIDsByCID</a> | List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`. |
| <a href='user-management#RetrieveUserUUID' title='RetrieveUserUUID'>RetrieveUserUUID</a> | Get a user's ID by providing a username (usually an email address) |

## Zero Trust Assessment
| Operation ID | Description |
| :--- | :--- |
| <a href='zero-trust-assessment#getAssessmentV1' title='getAssessmentV1'>getAssessmentV1</a> | Get Zero Trust Assessment data for one or more hosts by providing agent IDs (AID) and a customer ID (CID). |
| <a href='zero-trust-assessment#getComplianceV1' title='getComplianceV1'>getComplianceV1</a> | Get the Zero Trust Assessment compliance report for one customer ID (CID). |

