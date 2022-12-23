![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Glossary of Terms
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.2.8-19F?logo=gitbook&logoColor=white)


## Table of contents
The following terms have specific definitions for usage within this documentation.

| | | | |
| :--- | :--- | :--- | :--- |
| [Action](#action) | [FQL / FQL Syntax](#fql--fql-syntax) | [Operation ID](#operation-id) | [Release](#release) |
| [Base URL](#base-url) | [HTTP Method](#http-method) | [Operation ID syntax](#operation-id-syntax) | [Route](#route)|
| [Body Payload Abstraction](#body-payload-abstraction) | [IDP](#idp) | [Package](#package) | [RTR](#rtr) |
| [Bleeding Edge](#bleeding-edge) | [IOA](#ioa) | [Package Index](#package-index) | [Service Class](#service-class) |
| [Class](#class) | [IOC](#ioc) | [Parameter Abstraction](#parameter-abstraction) | [Service Collection](#service-collection) |
| [Cloud Region Autodiscovery](#cloud-region-autodiscovery) | [Instance](#instance) | [Payload](#payload) | [Swagger](#swagger) |
| [Code Coverage](#code-coverage) | [Issue](#issue) | [Payload Module](#payload-module) | [Uber Class](#uber-class) |
| [Endpoint](#endpoint) | [Method](#method) | [PEP 8](#pep-8) | [Unit test](#unit-test) |
| [Endpoint Module](#endpoint-module) | [ML](#ml) | [PEP 257](#pep-257) | [Unit testing / Unit test series](#unit-testing--unit-test-series) |
| [FalconDebug](#falcondebug) | [Operation](#operation) | [PR](#pr) | [ZTA](#zta) |


## Definitions
The following definitions are utilized for the terms listed above.

### Action 
GitHub-powered [workflow](https://github.com/CrowdStrike/falconpy/tree/main/.github/workflows) that performs specific repository operations.

_**Example**: Package deployment, Unit testing_

Not to be confused with the `action` keyword used in the Uber Class, or keys potentially found in body and parameter [payloads](Payload-Handling).

[Back to top](#glossary-of-terms)

---

### Base URL 
The base address used for API requests.

_**Examples**: US1 or https://api.crowdstrike.com_

FalconPy supports the following CrowdStrike Base URLs:

| Short name | Base URL |
| :--- | :--- |
| US1 | api.crowdstrike.com |
| US2 | api.us-2.crowdstrike.com |
| EU1 | api.eu-1.crowdstrike.com | 
| USGOV1 | api.laggar.gcw.crowdstrike.com |

You may specify the short name or the base URL (with or without `https://`) when using the `base_url` keyword.

[Back to top](#glossary-of-terms)

---

### Body Payload Abstraction 
Programmatic logic used to _abstract_ body [payload](#payload) parameters into keywords for use within FalconPy library methods.

More detail about body payload abstraction can be found in the [Payload Handling](Payload-Handling#body-payload-abstraction) documentation.

[Back to top](#glossary-of-terms)

---

### Bleeding Edge 
A pre-release version of FalconPy available on the [test package index](https://test.pypi.org/project/crowdstrike-falconpy/).

[Back to top](#glossary-of-terms)

---

### Class 
In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods). 

<small>_(Definition provided by [Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming)))_</small>

[Back to top](#glossary-of-terms)

---

### Cloud Region Autodiscovery
Starting in [version 0.8.6](https://github.com/CrowdStrike/falconpy/releases/tag/v0.8.6), developers using the `US1`, `US2` or `EU1` regions no
longer need to specify their [`base_url`](#base-url) as this value is auto-discovered as part of the authentication process. 

> Please note: _`USGOV1` users will still need to provide this value_.

| Short name | Base URL | Auto discovery support? |
| :--- | :--- | :--: |
| US1 | https://api.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| US2 | https://api.us-2.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| EU1 | https://api.eu-1.crowdstrike.com | ![Yes](https://img.shields.io/badge/Yes-green?logo=cachet&logoColor=black&style=for-the-badge) |
| USGOV1 | https://api.laggar.gcw.crowdstrike.com | ![No](https://img.shields.io/badge/No-red?logo=nutanix&logoColor=black&style=for-the-badge) |

[Back to top](#glossary-of-terms)

---

### Code Coverage
The percentage of code which is covered by automated [unit testing](#unit-testing--unit-test-series). The FalconPy library maintains 100% code coverage for all released versions.

[Back to top](#glossary-of-terms)

---

### Endpoint 
A combination of [HTTP method](#http-method) and [route](#route) that is used to perform a specific API [operation](#operation).

[Back to top](#glossary-of-terms)

---

### Endpoint Module 
The [sub-module](https://github.com/CrowdStrike/falconpy/tree/main/src/falconpy/_endpoint) within FalconPy that contains definitions for every [endpoint](#endpoint) within the CrowdStrike API.

[Back to top](#glossary-of-terms)

---

### FalconDebug 
A [helper-class](https://github.com/CrowdStrike/falconpy/blob/main/src/falconpy/debug.py) within FalconPy that facilitates [payload](#payload) and module debugging.

[Back to top](#glossary-of-terms)

---

### FQL / FQL syntax 
**F**alcon **Q**uery **L**anguage - The syntax used to provide filters and sort specifications to API requests.

More information about FQL can be found [here](Falcon-Query-Language).

[Back to top](#glossary-of-terms)

---

### HTTP Method 
HTTP operation (GET, POST, PATCH, PUT, DELETE, UPDATE) to use when sending a request to a specific [endpoint](#endpoint) [route](#route).

The combination of [Route](#route) and HTTP Method define a specific API [operation](#operation).

[Back to top](#glossary-of-terms)

---

### IDP 
Shorthand abbreviation for _Identity Protection_.

[Back to top](#glossary-of-terms)

---

### IOA 
Shorthand abbreviation for _Indicator of Attack_.

[Back to top](#glossary-of-terms)

---

### IOC 
Shorthand abbreviation for _Indicator of Compromise_.

[Back to top](#glossary-of-terms)

---

### Instance 
_**Context**: Instance of XYZ Service Class_

A single object, constructed or instantiated using a specific class definition.

[Back to top](#glossary-of-terms)

---

### Issue 
A question, bug or enhancement request for the FalconPy library.

User submitted issues that do not result in a bug finding or enhancement request are converted into discussions and posted to the [q & a section](https://github.com/CrowdStrike/falconpy/discussions/categories/q-a) of our discussion board.

We want to hear from you! Please let us know of any [issues](https://github.com/CrowdStrike/falconpy/issues/new/choose) you encounter.

[Back to top](#glossary-of-terms)

---

### Method 
A _function_ defined within a library class or module that executes a discrete sequence of steps. Typically this is in reference to a method that performs a specific API [operation](#operation).

_**Examples**: query_detects, query_devices_by_filter_

The term `method` is also used to refer to the [_HTTP method_](#http-method) used to communicate with a specific [endpoint](#endpoint) [route](#route).

[Back to top](#glossary-of-terms)

---

### ML 
Shorthand abbreviation for _Machine Learning_.

[Back to top](#glossary-of-terms)

---

### Operation 
Performing a request against a specific [endpoint](#endpoint) [route](#route) within the CrowdStrike API using one of the allowed [HTTP methods](#http-method) to accomplish a specific task. 

More detail regarding Operations can be found [here](Operations-Overview).

[Back to top](#glossary-of-terms)

---

### Operation ID 
Unique string used to identify an [operation](#operation) from among all available operations within all CrowdStrike API service collections. 

More detail regarding Operation IDs can be found [here](Operations#Operation-Ids).

[Back to top](#glossary-of-terms)

---

### Operation ID syntax 
FalconPy-specific term for using [Operation IDs](#operation-id) as the [method](#method) names within [Service Classes](#service-class) for calls that interact with the CrowdStrike API.

[Back to top](#glossary-of-terms)

---

### Package 
Generic reference to the installation bundle for the FalconPy library.

[Back to top](#glossary-of-terms)

---

### Package Index 
Generic reference to [PyPI](https://www.pypi.org/project/crowdstrike-falconpy/), the Python Package Index.

[Back to top](#glossary-of-terms)

---

### Parameter Abstraction 
Programmatic logic used to _abstract_ query string payload parameters into keywords for use within FalconPy library [methods](#method).

More detail about parameter abstraction can be found in the [Payload Handling](Payload-Handling#parameter-abstraction) documentation.

[Back to top](#glossary-of-terms)

---

### Payload 
In computing and telecommunications, the payload is the part of transmitted data that is the actual intended message. Headers and metadata are sent only to enable payload delivery. 

<small>_(Definition provided by [Wikipedia](https://en.wikipedia.org/wiki/Payload_(computing)))_</small> 

More detail regarding payload types and how they are handled can be found [here](Payload-Handling).

[Back to top](#glossary-of-terms)

---

### Payload Module 
The [sub-module](https://github.com/CrowdStrike/falconpy/tree/main/src/falconpy/_payload) within FalconPy that contains helpers for creating and managing `body` [payloads](#payload) used for API requests.

[Back to top](#glossary-of-terms)

---

### PEP 8 
<u>_Python Enhancement Proposal **#8**_</u> - A commonly referenced Python enhancement proposal that is used as the programmatic style guide for code implemented within this library. 

More details about PEP 8 can be found [here](https://www.python.org/dev/peps/pep-0008/).

[Back to top](#glossary-of-terms)

---

### PEP 257 
<u>_Python Enhancement Proposal **#257**_</u> - A commonly referenced Python enhancement proposal that governs the semantics and conventions associated with Python docstrings used within this library. 

More details about PEP 257 can be found [here](https://www.python.org/dev/peps/pep-0257/).

[Back to top](#glossary-of-terms)

---

### PR 
Shorthand abbreviation for _Pull Request_.

[Back to top](#glossary-of-terms)

---

### Release 
A formally distributed version of FalconPy, available on the [production package index](https://www.pypi.org/project/crowdstrike-falconpy/).

[Back to top](#glossary-of-terms)

---

### Route
The URL address of an endpoint, without the [Base URL](#base-url), that identifies the location of a specific [Operation](#operation).

[Back to top](#glossary-of-terms)

---

### RTR 
Shorthand abbreviation for _Real Time Response_.

[Back to top](#glossary-of-terms)

---

### Service Class 
A FalconPy class that represents a single CrowdStrike API service collection, with [methods](#method) defined for every [operation](#operation) within that [service collection](#service-collection). 

More detail regarding basic Service Class usage can be found [here](Basic-Service-Class-usage).

[Back to top](#glossary-of-terms)

---

### Service Collection 
Collection of API [endpoints](#endpoint) that comprise a specific CrowdStrike offering.

_**Examples**: Detects, Hosts, Real Time Response_

[Back to top](#glossary-of-terms)

---

### Swagger 
Swagger is a set of open-source tools built around the OpenAPI Specification that can help you design, build, document and consume REST APIs.

More detail regarding Swagger / OpenAPI Specification can be found [here](https://swagger.io/docs/specification/about/).

[Back to top](#glossary-of-terms)

---

### Uber Class 
A standalone FalconPy class that provides a singular harness to every [operation](#operation) within every [service collection](#service-collection) of the CrowdStrike API. 

More detail regarding basic Uber Class usage can be found [here](Basic-Uber-Class-usage).

[Back to top](#glossary-of-terms)

---

### Unit test 
A single [test](https://github.com/CrowdStrike/falconpy/tree/main/tests) performed using the FalconPy library to confirm programmatic logic executes as intended. One unit test may be comprised of multiple real or simulated API [operations](#operation).

[Back to top](#glossary-of-terms)

---

### Unit testing / Unit test series 
A series of unit tests performed using the FalconPy library to confirm functionality. Typically performed after a push or merge to the repository, these can also be executed by developers locally. Unit testing is designed to test every available [code path](#code-coverage) within the FalconPy library, not necessarily every element of CrowdStrike API functionality.

[Back to top](#glossary-of-terms)

---

### ZTA 
Shorthand abbreviation for _Zero Trust Assessment_.

[Back to top](#glossary-of-terms)

---

## Updates
Is there a term referenced within this repository that you feel needs a definition?  Let us know by posting to our [discussion board](https://github.com/CrowdStrike/falconpy/discussions/categories/ideas)!
