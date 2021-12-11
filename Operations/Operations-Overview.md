![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# API Operations Overview

![Total Service Collections](https://img.shields.io/badge/collections-45-yellowgreen?logo=falcon)
![Total Operations](https://img.shields.io/badge/operations-395-yellowgreen?logo=falcon)
![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.8.10-blue?logo=gitbook&logoColor=white)

Throughout this repository, we frequently make references to _Operations_ or _Operation IDs_. The usage of these terms is specific with regards to FalconPy and originates from the contents of the CrowdStrike API swagger, which the library is based on.

## Operation
An operation is the act of performing a request against a specific endpoint within the CrowdStrike API. This is done by providing payloads using an allowed HTTP method to a specific API endpoint. Operations may use the same endpoint, or the same HTTP method as other operations, but no two combinations are ever duplicated. Although every operation will have it's own unique payload requirements, many operations will have matching payload formats or require no payload whatsoever.

> For ease of use purposes, FalconPy intentionally abstracts the API endpoint and HTTP method for all API operations. Developers only need the ID of the operation they wish to perform in order to find documentation or use the operation.

## Operation IDs
All operations within all API service collections have a unique string identifier that is specific to the one operation only. This ID is present within the CrowdStrike API swagger and is leveraged in several places within the FalconPy library.

+ Operation IDs are used to define the operation within this wiki, and to detail how it can be properly used.
+ Operation IDs can be used as methods within Service Classes. This is referred to as [_Operation ID Syntax_](#Operation-ID-Syntax).
+ Operation IDs are used to tell the Uber Class's `command` method which operation to perform. This can be provided as the first argument to the method, or as the keyword _action_.<BR/>
    __Example:__
    These two statements are functionally the same.
    ```python
    from falconpy import APIHarness

    falcon = APIHarness(client_id="CLIENT_ID_HERE",
                        client_secret="CLIENT_SECRET_HERE"
                        )

    # This example passes the operation ID as an positional argument
    result = falcon.command("QueryDetects")
    ```

    ```python
    from falconpy import APIHarness

    falcon = APIHarness(client_id="CLIENT_ID_HERE",
                        client_secret="CLIENT_SECRET_HERE"
                        )

    # This example passes the operation ID as a keyword argument
    result = falcon.command(action="QueryDetects")
    ```
> This is the __only__ accepted positional argument when using the Uber class. Check individual service collection documentation for details regarding accepted arguments and keywords for each available method.

## Operation ID Syntax
The FalconPy library, documentation and samples follow PEP8 syntax wherever possible, but depending on individual developer requirements, PEP8 syntax may not be necessary (or desired). An additional option within Service Classes, `Operation ID Syntax`, allows developers to use operation IDs to specify API operations similar to the Uber class. 

> This is handled by creating a method alias within the Service Class for every method that aligns to an operation ID that does not match PEP8 syntax. When the operation ID uses Python reserved characters (ex: `-` or `.`), the operation ID is updated to use `_`. (Operation IDs deprecated in this fashion are still available within the Uber class.)

### Examples
While the syntax differs slightly, there is no functional difference between PEP8 and Operation ID syntax with regards to API results or performance.

#### PEP8 Syntax
```python
from falconpy import Hosts

falcon = Hosts(client_id="CLIENT_ID_HERE",
               client_secret="CLIENT_SECRET_HERE"
               )

result = falcon.query_devices_by_filter(limit=100)
print(result)
```

#### Operation ID Syntax
```python
from falconpy import Hosts

falcon = Hosts(client_id="CLIENT_ID_HERE",
               client_secret="CLIENT_SECRET_HERE"
               )

result = falcon.QueryDevicesByFilter(limit=100)
print(result)
```