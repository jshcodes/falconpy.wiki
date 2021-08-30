# Terminology
The following definitions are utilized for terms used throughout this repository.

| Term | Definition |
| :--- | :--- |
| Base URL | The base address used for API requests.<BR/>_**Example**: https://api.crowdstrike.com_ |
| Bleeding Edge | A pre-release version of FalconPy available on the [test package index](https://test.pypi.org/project/crowdstrike-falconpy/). |
| Class | In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods). <BR/><small>_(Definition provided by [Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming)))_</small> |
| Endpoint | A URL target used to perform a specific API operation. |
| Endpoint Module | The sub-module within FalconPy that contains definitions for every endpoint within the CrowdStrike API. |
| FalconDebug | A helper-class within FalconPy that facilitates payload and module debugging. |
| HTTP Method | HTTP operation to perform against an endpoint. (GET, POST, PATCH, PUT, DELETE)<BR/><BR/>The combination of Endpoint and HTTP Method define a specific API operation. |
| IDP | Identity Protection |
| IOA | Indicator of Attack |
| IOC | Indicator of Compromise |
| Instance | _**Context**: Instance of XXX Service Class_<BR/><BR/>To construct or instantiate a single object based off of a specific class definition. | 
| Method | A _function_ defined within a library class or module that executes a discrete sequence of steps. Typically this is in reference to a method that performs a specific API operation.<BR/>_**Examples**: query_detects, query_devices_by_filter_ |
| ML | Machine Learning |
| Service Collection | Collection of API endpoints that comprise a specific CrowdStrike offering.<BR/>_**Examples**: Detects, Hosts, Real Time Response_ |
| Operation | Performing a request against a specific endpoint within the CrowdStrike API using one of the allowed HTTP methods to accomplish a specific task. |
| Operation ID | Unique string used to identify an operation from among all available operations within all CrowdStrike API service collections. |
| Package | Generic reference to the installation bundle for the FalconPy library. |
| Package Index | Generic reference to [PyPI](https://www.pypi.org/project/crowdstrike-falconpy/), the Python Package Index. |
| PEP8 | <u>_Python Enhancement Proposal **#8**_</u><BR/>A commonly referenced Python enhancement proposal that is used as the programmatic style guide for code implemented within this library. <BR/><BR/>More details about PEP8 can be found [here](https://www.python.org/dev/peps/pep-0008/). |
| Release | A formally distributed version of FalconPy, available on the [production package index](https://www.pypi.org/project/crowdstrike-falconpy/). |
| Service Class | A FalconPy class that represents a single CrowdStrike API service collection, with methods defined for every operation within that service collection. |
| Uber Class | A standalone FalconPy class that provides a singular harness to every service collection within the CrowdStrike API. |

## Updates
Is there a term referenced within this repository that you feel needs a definition?  Let us know by posting to our [discussion board](../discussions/categories/ideas)!