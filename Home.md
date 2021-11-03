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
| [CloudConnectAWS](https://github.com/CrowdStrike/falconpy/wiki/Service-Collections/Cloud-Connect-Aws) | Falcon Discover for Cloud and Containers - Amazon Web Services |
| [CSPMRegistration](Service-Collections/CSPM-Registration) | CrowdStrike Falcon Horizon API |
| [CustomIOA](Service-Collections/Custom-IOA) | CrowdStrike Custom Indicators of Attack API |
| [D4CRegistration](Service-Collections/D4C-Registration) | Falcon Discover for Cloud and Containers - Azure / GCP |
| [Detects](Service-Collections/Detects) | CrowdStrike Detections API |
| [DeviceControlPolicies](Service-Collections/device-control-policies) | CrowdStrike Device Control API |
| [EventStreams](Service-Collections/Event-Streams) | CrowdStrike Event Streams API |
| [FalconCompleteDashboard](Service-Collections/Falcon-Complete-Dashboard) | CrowdStrike Falcon Complete Dashboard API |
| [FalconContainer](Service-Collections/Falcon-Container) | CrowdStrike Falcon Container API |
| [FalconxSandbox](Service-Collections/Falconx-Sandbox) | CrowdStrike Falcon Sandbox API |
| [FirewallManagement](Service-Collections/Firewall-Management) | CrowdStrike Firewall Management API |
| [FirewallPolicies](Service-Collections/Firewall-Policies) | CrowdStrike Firewall Policy Management API |
| [HostGroup](Service-Collections/Host-Group) | CrowdStrike Host Groups API |
| [Hosts](Service-Collections/Hosts) | CrowdStrike Hosts API |
| [IdentityProtection](Service-Collections/Identity-Protection) | CrowdStrike Identity Protection API |
| [Incidents](Service-Collections/Incidents) | CrowdStrike Incidents and Detection Monitoring API |
| [InstallationTokens](Service-Collections/Installation-Tokens) | CrowdStrike Installation Token API |
| [Intel](Service-Collections/Intel) | CrowdStrike Threat Intel API |
| [IOAExclusions](Service-Collections/IOA-Exclusions) | CrowdStrike Indicators of Attack Exclusions API |
| [IOC](Service-Collections/IOC) | CrowdStrike Custom Indicators of Compromise API |
| [IOCs](Service-Collections/IOCs) &nbsp;&nbsp;![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Custom Indicators of Compromise API |
| [KubernetesProtection](Service-Collections/Kubernetes-Protection) | CrowdStrike Kubernetes Protection API |
| [MalQuery](Service-Collections/MalQuery) | CrowdStrike Malquery API |
| [MLExclusions](Service-Collections/Ml-Exclusions) | CrowdStrike ML Exclusions API |
| [MSSP](Service-Collections/MSSP) | CrowdStrike Falcon Flight Control API |
| [OAuth2](Service-Collections/OAuth2) | CrowdStrike OAuth2 Token API |
| [OverwatchDashboard](Service-Collections/Overwatch-Dashboard) | CrowdStrike Falcon Overwatch Dashboard API |
| [PreventionPolicy](Service-Collections/Prevention-Policy) | CrowdStrike Prevention Policy API |
| [Quarantine](Service-Collections/Quarantine) | CrowdStrike Quarantine API |
| [QuickScan](Service-Collections/Quick-Scan) | CrowdStrike Quick Scan API |
| [RealTimeResponseAdmin](Service-Collections/Real-Time-Response-Admin) | CrowdStrike Real Time Response (RTR) Administration API |
| [RealTimeResponse](Service-Collections/Real-Time-Response) | CrowdStrike Real Time Response (RTR) API |
| [Recon](Service-Collections/Recon) | CrowdStrike Recon API |
| [ReportExecutions](Service-Collections/Report-Executions) | CrowdStrike Report Executions API |
| [ResponsePolicies](Service-Collections/Response-Policies) | CrowdStrike Real Time Response Policies API |
| [SampleUploads](Service-Collections/Sample-Uploads) | CrowdStrike Sample Uploads API |
| [ScheduledReports](Service-Collections/Scheduled-Reports) | CrowdStrike Scheduled Reports API |
| [SensorDownload](Service-Collections/Sensor-Download) | CrowdStrike Sensor Download API |
| [SensorUpdatePolicy](Service-Collections/Sensor-Update-Policy) | CrowdStrike Sensor Policy Management API |
| [SensorVisibilityExclusions](Service-Collections/Sensor-Visibility-Exclusions) | CrowdStrike Sensor Visibility Exclusions API |
| [SpotlightVulnerabilities](Service-Collections/Spotlight-Vulnerabilities) | CrowdStrike Spotlight API |
| [UserManagement](Service-Collections/User-Management) | CrowdStrike User and Roles API |
| [ZeroTrustAssessment](Service-Collections/Zero-Trust-Assessment) | CrowdStrike Zero Trust Assessment API |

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

