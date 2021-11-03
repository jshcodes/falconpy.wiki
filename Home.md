![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Welcome to the FalconPy SDK Wiki 
This wiki provides documentation for FalconPy, the CrowdStrike Falcon API Software Development Kit.

## What is the FalconPy SDK for?
The FalconPy SDK contains a collection of Python classes that abstract CrowdStrike Falcon OAuth2 API interaction, 
removing duplicative code and allowing developers to focus on just the logic of their solution requirements. 

## SDK Contents
This SDK provides two distinct methods for interacting with the CrowdStrike Falcon OAuth2 API.

+ [Service classes](Basic-Service-Class-usage), representing a single service collection, with methods defined for every available operation within that specific service collection.
+ The [Uber class](Basic-Uber-Class-usage), which provides a single harness for interacting with the entire API, covering [every available operation](All-Operations) within every [service collection](Operations-by-Collection).

### Service Collections
There are currently 43 service classes defined that provide an interface to individual service collections within the CrowdStrike Falcon OAuth2 API. 

| Service Collection | Purpose |
| :--- | :--- |
| [cloud_connect_aws](cloud-connect-aws) | Falcon Discover for Cloud and Containers - Amazon Web Services |
| [cspm_registration](cspm-registration) | CrowdStrike Falcon Horizon API |
| [custom_ioa](custom-ioa) | CrowdStrike Custom Indicators of Attack API |
| [d4c_registration](d4c-registration) | Falcon Discover for Cloud and Containers - Azure / GCP |
| [detects](detects) | CrowdStrike Detections API |
| [device_control_policies](device-control-policies) | CrowdStrike Device Control API |
| [event_streams](event-streams) | CrowdStrike Event Streams API |
| [falcon_complete_dashboard](falcon-complete-dashboard) | CrowdStrike Falcon Complete Dashboard API |
| [falcon_container](falcon-container) | CrowdStrike Falcon Container API |
| [falconx_sandbox](falconx-sandbox) | CrowdStrike Falcon Sandbox API |
| [firewall_management](firewall-management) | CrowdStrike Firewall Management API |
| [firewall_policies](firewall-policies) | CrowdStrike Firewall Policy Management API |
| [host_group](host-group) | CrowdStrike Host Groups API |
| [hosts](hosts) | CrowdStrike Hosts API |
| [identity_protection](identity-protection) | CrowdStrike Identity Protection API |
| [incidents](incidents) | CrowdStrike Incidents and Detection Monitoring API |
| [installation_tokens](installation-tokens) | CrowdStrike Installation Token API |
| [intel](intel) | CrowdStrike Threat Intel API |
| [ioa_exclusions](ioa-exclusions) | CrowdStrike Indicators of Attack Exclusions API |
| [ioc](ioc) | CrowdStrike Custom Indicators of Compromise API |
| [iocs](iocs) &nbsp;&nbsp;![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Custom Indicators of Compromise API |
| [kubernetes_protection](kubernetes-protection) | CrowdStrike Kubernetes Protection API |
| [malquery](malquery) | CrowdStrike Malquery API |
| [ml_exclusions](ml-exclusions) | CrowdStrike ML Exclusions API |
| [mssp](mssp) | CrowdStrike Falcon Flight Control API |
| [oauth2](oauth2) | CrowdStrike OAuth2 Token API |
| [overwatch_dashboard](overwatch-dashboard) | CrowdStrike Falcon Overwatch Dashboard API |
| [prevention_policy](prevention-policy) | CrowdStrike Prevention Policy API |
| [quarantine](quarantine) | CrowdStrike Quarantine API |
| [quick_scan](quick-scan) | CrowdStrike Quick Scan API |
| [real_time_response_admin](real-time-response-admin) | CrowdStrike Real Time Response (RTR) Administration API |
| [real_time_response](real-time-response) | CrowdStrike Real Time Response (RTR) API |
| [recon](recon) | CrowdStrike Recon API |
| [report_executions](report-executions) | CrowdStrike Report Executions API |
| [response_policies](response-policies) | CrowdStrike Real Time Response Policies API |
| [sample_uploads](sample-uploads) | CrowdStrike Sample Uploads API |
| [scheduled_reports](scheduled-reports) | CrowdStrike Scheduled Reports API |
| [sensor_download](sensor-download) | CrowdStrike Sensor Download API |
| [sensor_update_policy](sensor-update-policy) | CrowdStrike Sensor Policy Management API |
| [sensor_visibility_exclusions](sensor-visibility-exclusions) | CrowdStrike Sensor Visibility Exclusions API |
| [spotlight_vulnerabilities](spotlight-vulnerabilities) | CrowdStrike Spotlight API |
| [user_management](user-management) | CrowdStrike User and Roles API |
| [zero_trust_assessment](zero-trust-assessment) | CrowdStrike Zero Trust Assessment API |

## Installation
![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)
![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Implementation](https://img.shields.io/pypi/implementation/crowdstrike-falconpy)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy)

More details regarding installation can be found at [Installation, Upgrades and Removal](Installation-Upgrades-and-Removal).

## Basic usage
The following two examples show interaction with the Cloud Connect AWS service collection using the service class and the uber class.
For more detailed examples, please review the service collection wiki pages and the [Samples Collection](../tree/main/samples).
If you still have questions, feel free to reach out to us on the [discussion board](../discussions).

+ [Basic Service Class usage](Basic-Service-Class-Usage)
+ [Basic Uber Class usage](Basic-Uber-Class-usage)
- [Samples Collection](../tree/main/samples)

## Configuration
FalconPy supports multiple [configuration options](Environment-Configuration) to customize functionality to meet your specific requirements.

## Advanced topics
More advanced details regarding FalconPy usage and functionality can be found in the following pages.

+ [API Operations Overview](Operations)
+ [Authentication](Authenticating-to-the-API)
+ [Glossary of Terms](Terminology)
+ [Payload Handling](Payload-Handling)

## CrowdStrike FalconPy is completely _free_
![PyPI - License](https://img.shields.io/pypi/l/crowdstrike-falconpy)

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <https://unlicense.org>

