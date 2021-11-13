![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Glossary of Terms
![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.8.3-blue)


## Table of contents
The following terms have specific definitions for usage within this repository.

| | | | |
| :---: | :---: | :---: | :---: |
| [Action](#action) | [Base URL](#base-url) | [Body Payload Abstraction](#body-payload-abstraction) | [Bleeding Edge](#bleeding-edge) |
| [Class](#class) | [Endpoint](#endpoint) | [Endpoint Module](#endpoint-module) | [FalconDebug](#falcondebug) |
| [FQL / FQL Syntax](#fql--fql-syntax) | [HTTP Method](#http-method) | [IDP](#idp) | [IOA](#ioa) |
| [IOC](#ioc) | [Instance](#instance) | [Issue](#issue) | [Method](#method) |
| [ML](#ml) | [Operation](#operation) | [Operation ID](#operation-id) | [Operation ID syntax](#operation-id-syntax) |
| [Package](#package) | [Package Index](#package-index) | [Parameter Abstraction](#parameter-abstraction) | [Payload](#payload) |
| [Payload Module](#payload-module) | [PEP 8](#pep-8) | [PEP 257](#pep-257) | [PR](#pr) |
| [Release](#release) | [RTR](#rtr) | [Service Class](#service-class) | [Service Collection](#service-collection) |
| [Swagger](#swagger) | [Uber Class](#uber-class) | [Unit test](#unit-test) | [Unit testing / Unit test series](#unit-testing--unit-test-series) |
| [ZTA](#zta) | &nbsp; | &nbsp; | &nbsp; |


## Definitions
The following definitions are utilized for the terms listed above.

### Action 
GitHub-powered [workflow](https://github.com/CrowdStrike/falconpy/tree/main/.github/workflows) that performs specific repository operations.<BR/><BR/>_**Example**: Package deployment, Unit testing_<BR/><BR/>Not to be confused with the `action` keyword used in the Uber Class, or keys potentially found in body and parameter [payloads](Payload-Handling).

[Back to top](#table-of-contents)

### Base URL 
The base address used for API requests.<BR/><BR/>_**Examples**: US1 or https://api.crowdstrike.com_<BR/><BR/>FalconPy supports the following CrowdStrike Base URLs:<ul><li>US1 - api.crowdstrike.com</li><li>US2 - api.us-2.crowdstrike.com</li><li>EU1 - api.eu-1.crowdstrike.com</li><li>USGOV1 - api.laggar.gcw.crowdstrike.com</li></ul>

[Back to top](#table-of-contents)

### Body Payload Abstraction 
Programmatic logic used to _abstract_ body payload parameters into keywords for use within FalconPy library methods.<BR/><BR/>More detail about body payload abstraction can be found in the [Payload Handling](Payload-Handling#body-payload-abstraction) documentation.

[Back to top](#table-of-contents)

### Bleeding Edge 
A pre-release version of FalconPy available on the [test package index](https://test.pypi.org/project/crowdstrike-falconpy/).

[Back to top](#table-of-contents)

### Class 
In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods). <BR/><BR/><small>_(Definition provided by [Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming)))_</small>

[Back to top](#table-of-contents)

### Endpoint 
A URL target used to perform a specific API operation.

[Back to top](#table-of-contents)

### Endpoint Module 
The [sub-module](https://github.com/CrowdStrike/falconpy/tree/main/src/falconpy/_endpoint) within FalconPy that contains definitions for every endpoint within the CrowdStrike API.

[Back to top](#table-of-contents)

### FalconDebug 
A [helper-class](https://github.com/CrowdStrike/falconpy/blob/main/src/falconpy/debug.py) within FalconPy that facilitates payload and module debugging.

[Back to top](#table-of-contents)

### FQL / FQL syntax 
<strong>F</strong>alcon <strong>Q</strong>uery <strong>L</strong>anguage - The syntax used to provide filters and sort specifications to API requests.<BR/><BR/>More information about FQL can be found [here](Falcon-Query-Language).

[Back to top](#table-of-contents)

### HTTP Method 
HTTP operation to perform against an endpoint. (GET, POST, PATCH, PUT, DELETE, UPDATE)<BR/><BR/>The combination of Endpoint and HTTP Method define a specific API operation.

[Back to top](#table-of-contents)

### IDP 
Shorthand abbreviation for _Identity Protection_.

[Back to top](#table-of-contents)

### IOA 
Shorthand abbreviation for _Indicator of Attack_.

[Back to top](#table-of-contents)

### IOC 
Shorthand abbreviation for _Indicator of Compromise_.

[Back to top](#table-of-contents)

### Instance 
_**Context**: Instance of XYZ Service Class_<BR/><BR/>A single object, constructed or instantiated using a specific class definition.

[Back to top](#table-of-contents)

### Issue 
A question, bug or enhancement request for the FalconPy library.<BR/><BR/>User submitted issues that do not result in a bug finding or enhancement request are converted into discussions and posted to the [q & a section](https://github.com/CrowdStrike/falconpy/discussions/categories/q-a) of our discussion board.<BR/><BR/>We want to hear from you! Please let us know of any [issues](https://github.com/CrowdStrike/falconpy/issues/new/choose) you encounter.

[Back to top](#table-of-contents)

### Method 
A _function_ defined within a library class or module that executes a discrete sequence of steps. Typically this is in reference to a method that performs a specific API operation.<BR/><BR/>_**Examples**: query_detects, query_devices_by_filter_

[Back to top](#table-of-contents)

### ML 
Shorthand abbreviation for _Machine Learning_.

[Back to top](#table-of-contents)

### Operation 
Performing a request against a specific endpoint within the CrowdStrike API using one of the allowed HTTP methods to accomplish a specific task. <BR/><BR/>More detail regarding Operations can be found [here](Operations-Overview).

[Back to top](#table-of-contents)

### Operation ID 
Unique string used to identify an operation from among all available operations within all CrowdStrike API service collections. <BR/><BR/>More detail regarding Operation IDs can be found [here](Operations#Operation-Ids).

[Back to top](#table-of-contents)

### Operation ID syntax 
FalconPy-specific term for using Operation IDs as the method names within Service Classes for calls that interact with the CrowdStrike API.

[Back to top](#table-of-contents)

### Package 
Generic reference to the installation bundle for the FalconPy library.

[Back to top](#table-of-contents)

### Package Index 
Generic reference to [PyPI](https://www.pypi.org/project/crowdstrike-falconpy/), the Python Package Index.

[Back to top](#table-of-contents)

### Parameter Abstraction 
Programmatic logic used to _abstract_ query string payload parameters into keywords for use within FalconPy library methods.<BR/><BR/>More detail about parameter abstraction can be found in the [Payload Handling](Payload-Handling#parameter-abstraction) documentation.

[Back to top](#table-of-contents)

### Payload 
In computing and telecommunications, the payload is the part of transmitted data that is the actual intended message. Headers and metadata are sent only to enable payload delivery. <BR/><BR/><small>_(Definition provided by [Wikipedia](https://en.wikipedia.org/wiki/Payload_(computing)))_</small> <BR/><BR/>More detail regarding payload types and how they are handled can be found [here](Payload-Handling).

[Back to top](#table-of-contents)

### Payload Module 
The [sub-module](https://github.com/CrowdStrike/falconpy/tree/main/src/falconpy/_payload) within FalconPy that contains helpers for creating and managing `body` payloads used for API requests.

[Back to top](#table-of-contents)

### PEP 8 
<u>_Python Enhancement Proposal **#8**_</u><BR/>A commonly referenced Python enhancement proposal that is used as the programmatic style guide for code implemented within this library. <BR/><BR/>More details about PEP 8 can be found [here](https://www.python.org/dev/peps/pep-0008/).

[Back to top](#table-of-contents)

### PEP 257 
<u>_Python Enhancement Proposal **#257**_</u><BR/>A commonly referenced Python enhancement proposal that governs the semantics and conventions associated with Python docstrings used within this library. <BR/><BR/>More details about PEP 257 can be found [here](https://www.python.org/dev/peps/pep-0257/).

[Back to top](#table-of-contents)

### PR 
Shorthand abbreviation for _Pull Request_.

[Back to top](#table-of-contents)

### Release 
A formally distributed version of FalconPy, available on the [production package index](https://www.pypi.org/project/crowdstrike-falconpy/).

[Back to top](#table-of-contents)

### RTR 
Shorthand abbreviation for _Real Time Response_.

[Back to top](#table-of-contents)

### Service Class 
A FalconPy class that represents a single CrowdStrike API service collection, with methods defined for every operation within that service collection. <BR/><BR/>More detail regarding basic Service Class usage can be found [here](Basic-Service-Class-usage).

[Back to top](#table-of-contents)

### Service Collection 
Collection of API endpoints that comprise a specific CrowdStrike offering.<BR/><BR/>_**Examples**: Detects, Hosts, Real Time Response_

[Back to top](#table-of-contents)

### Swagger 
Swagger is a set of open-source tools built around the OpenAPI Specification that can help you design, build, document and consume REST APIs.<BR/><BR/> More detail regarding Swagger / OpenAPI Specification can be found [here](https://swagger.io/docs/specification/about/).

[Back to top](#table-of-contents)

### Uber Class 
A standalone FalconPy class that provides a singular harness to every operation within every service collection of the CrowdStrike API. <BR/><BR/>More detail regarding basic Uber Class usage can be found [here](Basic-Uber-Class-usage).

[Back to top](#table-of-contents)

### Unit test 
A single [test](https://github.com/CrowdStrike/falconpy/tree/main/tests) performed using the FalconPy library to confirm library functionality. One unit test may be compromised of multiple API operations.

[Back to top](#table-of-contents)

### Unit testing / Unit test series 
A series of unit tests performed using the FalconPy library to confirm functionality. Typically performed after a push or merge to the repository.

[Back to top](#table-of-contents)

### ZTA 
Shorthand abbreviation for _Zero Trust Assessment_.

[Back to top](#table-of-contents)

## Updates
Is there a term referenced within this repository that you feel needs a definition?  Let us know by posting to our [discussion board](https://github.com/CrowdStrike/falconpy/discussions/categories/ideas)!
