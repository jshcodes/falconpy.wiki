![CrowdStrike Falcon](image/cs-logo.png)

![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Downloads](https://img.shields.io/pypi/dm/crowdstrike-falconpy)
![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)

# Welcome to the FalconPy Wiki 
This wiki is focused on documenting the FalconPy SDK for the CrowdStrike Falcon OAuth2 API.

## What is FalconPy
FalconPy contains a collection of Python classes that abstract CrowdStrike Falcon OAuth2 API interaction, 
removing duplicative code and allowing developers to focus on just the logic of their solution requirements. 

## SDK Contents
This SDK provides two distinct methods for interacting with the CrowdStrike Falcon OAuth2 API.
Service classes, representing a single service collection, with methods defined for every available operation.
The Uber class, which provides a single harness for interacting with the entire API, covering all available service collections.

> Examples for interacting with service classes are shown when available. Uber class examples are shown for all operations.

### Available service classes
There are currently 19 classes defined that represent 19 of the available service collections within the CrowdStrike Falcon OAuth2 API. 

> There are 11 additional classes planned that will cover remaining available service collections. 
> Customers needing to access service collections that are not covered by one of the existing classes 
> may make use of the Uber class in order to access these service endpoints.

+ [cloud_connect_aws](cloud-connect-aws.md) - AWS Cloud Operations
+ [detects](detects.md) - Detections
+ [device_control_policies](device-control-policies.md) - Device Control
+ [event_streams](event-streams.md) - Event Streams
+ [falconx_sandbox](falconx-sandbox.md) - The Falcon Sandbox
+ [firewall_management](firewall-management.md) - Firewall administration
+ [firewall_policies](firewall-policies.md) - Firewall policy management
+ [host_group](host-group.md) - Host groups
+ [hosts](hosts.md) - Hosts
+ [incidents](incidents.md) - Incidents
+ [intel](intel.md) - Threat Intel
+ [iocs](iocs.md) - Indicators of Compromise
+ [oauth2](oauth2.md) - OAuth2 authentication
+ [prevention_policy](prevention-policy.md) - Prevention policies
+ [real_time_response_admin](real-time-response-admin.md) - Real time response administration
+ [real_time_response](real-time-response.md) - Real time response
+ [sensor_update_policy](sensor-update-policy.md) - Sensor policy management
+ [spotlight_vulnerabilities](spotlight-vulnerabilities.md) - Vulnerabilities
+ [user_management](user-management.md) - User administration

### Only available via the Uber class
+ [d4c_registration](d4c-registration.md)
+ [cspm_registration](cspm-registration.md)
+ [installation_tokens](installation-tokens.md)
+ [custom_ioa](custom-ioa.md)
+ [malquery](malquery.md)
+ [ioa_exclusions](ioa-exclusions.md)
+ [ml_exclusions](ml-exclusions.md)
+ [sensor_visibility_exclusions](sensor-visibility-exclusions.md)
+ [sample_uploads](sample-uploads.md)
+ [quick_scan](quick-scan.md)
+ [sensor_download](sensor-download.md)


## Installation
![PyPI - Implementation](https://img.shields.io/pypi/implementation/crowdstrike-falconpy)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy)

FalconPy is available on PyPI:
```bash
$ python -m pip install crowdstrike-falconpy
```

## License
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

