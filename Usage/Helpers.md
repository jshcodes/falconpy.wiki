![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Helpers
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.3-19F?logo=gitbook&logoColor=white)

FalconPy provides several helpers to assist developers with implementing frequently used functionality without having to code their own solutions, or integrate with additional third party libraries.

+ [Colorizing text output](Colorize-Text)
+ [HTTP Event Collector](HTTP-Event-Collector)
+ [Lookup API operation](Find-Operation)
+ [Randomly generate a string](Random-String)
+ [Wait indicator](Wait-Indicator)

<!-- ## Lookup API operation
> The _find_operation_ function was first introduced in FalconPy v1.5.3.

This helper provides developers with a simple function to search for any currently supported CrowdStrike API operation by operation ID, route, or service collection.

+ [Result examples](#result-examples)
+ [Keyword arguments](#keyword-arguments)
+ [Lookup by API operation ID](#looking-up-operations-by-operation-id)
+ [Lookup by route](#looking-up-operations-by-operation-route)
+ [Lookup by service collection](#looking-up-operations-by-api-service-collection)
+ [Errors](#search-errors)

### Result examples
Results are returned as a dictionary containing the API operation ID, HTTP method, route, operation description, and associated service collection. 

```python
{
    "operation": "GetDeviceDetails",
    "method": "POST",
    "route": "/devices/entities/devices/v2",
    "description": "Get details on one or more hosts by providing host IDs in a POST body.  Supports up to a maximum 5000 IDs.",
    "collection": "hosts"
}
```

For multiple results, the method will return a list of dictionaries.

```python
[
    {
        "operation": "getDeviceControlPolicies",
        "method": "GET",
        "route": "/policy/entities/device-control/v1",
        "description": "Retrieve a set of Device Control Policies by specifying their IDs",
        "collection": "device_control_policies"
    },
    {
        "operation": "getDeviceControlPoliciesV2",
        "method": "GET",
        "route": "/policy/entities/device-control/v2",
        "description": "Get device control policies for the given filter criteria. (USB and Bluetooth)",
        "collection": "device_control_policies"
    },
    {
        "operation": "GetDeviceCountCollectionQueriesByFilter",
        "method": "GET",
        "route": "/falcon-complete-dashboards/queries/devicecount-collections/v1",
        "description": "Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled",
        "collection": "falcon_complete_dashboard"
    },
    {
        "operation": "GetDeviceDetails",
        "method": "POST",
        "route": "/devices/entities/devices/v2",
        "description": "Get details on one or more hosts by providing host IDs in a POST body.  Supports up to a maximum 5000 IDs.",
        "collection": "hosts"
    },
    {
        "operation": "GetDeviceDetailsV1",
        "method": "GET",
        "route": "/devices/entities/devices/v1",
        "description": "Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API",
        "collection": "hosts"
    },
    {
        "operation": "GetDeviceDetailsV2",
        "method": "GET",
        "route": "/devices/entities/devices/v2",
        "description": "Get details on one or more hosts by providing host IDs as a query parameter.  Supports up to a maximum 100 IDs.",
        "collection": "hosts"
    }
]
```


### Keyword arguments
This method supports three keywords.

| Keyword | Data type | Default | Allowed values |
| :-- | :-- | :-- | :-- |
| `search_for` | String | None | __Any__ |
| `search_by` | String | __`id`__ | __`id`__, __`route`__, or __`collection`__ |
| `exact` | Boolean | __True__ | __True__ or __False__ |

### Looking up operations by operation ID
Since the first argument is assumed to be `search_for`, and the default `search_by` is __`id`__, you may search for an operation by ID by specifying the ID as the first argument without providing additional keywords. This assumes you are looking for an _exact match_ to the string provided to the method.

#### Code example
```python
from falconpy import find_operation
result = find_operation("GetDeviceDetails")
print(result)
```

#### Output example
```python
{
    "operation": "GetDeviceDetails",
    "method": "POST",
    "route": "/devices/entities/devices/v2",
    "description": "Get details on one or more hosts by providing host IDs in a POST body.  Supports up to a maximum 5000 IDs.",
    "collection": "hosts"
}
```

The following two examples will produce the same result:

```python
from falconpy import find_operation
result = find_operation("GetDeviceDetails", "id", True)
print(result)
```

```python
from falconpy import find_operation
result = find_operation(search_for="GetDeviceDetails", search_by="id", exact=True)
print(result)
```

> Exact match searches are _case sensitive_.

To return every API operation that contains the string specified for the `search_by` argument, set `exact` to __False__.

```python
from falconpy import find_operation
result = find_operation(search_for="Device", search_by="id", exact=False)
print(result)
```

You do not need to specify every keyword argument to accomplish this.

```python
from falconpy import find_operation
result = find_operation("Device", exact=False)
print(result)
```

When searching with `exact` set to __False__, _case insensitive_ matches are returned.

```python
from falconpy import find_operation
result = find_operation("device", exact=False)
print(result)
```

### Looking up operations by operation route
You may search by API operation route by changing the value of `search_by` to __`route`__.

> By default, searching by route is an exact match, which will result in a _case sensitive_ search.

```python
from falconpy import find_operation
result = find_operation(search_for="/devices/entities/devices/v1", search_by="route")
print(result)
```

As before, you do not need to use keyword argument syntax, and may specify arguments positionally as necessary.

```python
from falconpy import find_operation
result = find_operation("/devices/entities/devices/v1", "route")
print(result)
```

```python
from falconpy import find_operation
result = find_operation("/devices/entities/devices/v1", search_by="route")
print(result)
```

You may disable exact matching when searching by route, which will provide you with all _case insensitive_ matches.

```python
from falconpy import find_operation
result = find_operation("/DEVICES/", search_by="route", exact=False)
print(result)
```

### Looking up operations by API service collection
You may search by API service collection by changing the value of `search_by` to __`collection`__.

> By default, searching by service collection is an exact match, which will result in a _case sensitive_ search.

```python
from falconpy import find_operation
result = find_operation(search_for="hosts", search_by="collection")
print(result)
```

Arguments may be specified positionally, or mixed with keyword arguments.

```python
from falconpy import find_operation
result = find_operation("hosts", "collection")
print(result)
```

```python
from falconpy import find_operation
result = find_operation("hosts", search_by="collection")
print(result)
```

You may disable exact matching when searching by collection, which will provide you with all _case insensitive_ matches.

```python
from falconpy import find_operation
result = find_operation("HOST", search_by="collection", exact=False)
```

### Search errors
There are several error types that may be produced when this method receives invalid input.

#### InvalidOperationSearch
Returned when an invalid value is specified for the `search_by` keyword argument.

```python
from falconpy import find_operation
result = find_operation("some_value", search_by="invalid_option")
```

```shell
falconpy._error._exceptions.InvalidOperationSearch: Invalid operation search specified
```

#### InvalidOperation
Returned when searching for an operation by ID and there is no result.

```python
from falconpy import find_operation
result = find_operation("bad_route", exact=False)
```

```shell
falconpy._error._exceptions.InvalidOperation: Invalid API operation specified.
```

#### InvalidRoute
Returned when searching for an operation by route and there is no result.

```python
from falconpy import find_operation
result = find_operation("bad_route", exact=False)
```

```shell
falconpy._error._exceptions.InvalidRoute: This API route does not exist
```

#### InvalidServiceCollection
Returned when searching for an operation by service collection and there is no result.

```python
from falconpy import find_operation
result = find_operation("bad_service_collection", exact=False)
```

```shell
falconpy._error._exceptions.InvalidServiceCollection: Invalid API Service Collection specified
``` -->

<!-- ## Randomly generate a string
> The _random_string_ method was first introduced in FalconPy v1.5.1.

This helper provides developers with a simple function to randomly generate a string of letters, numbers, or characters.

+ [Result examples](#result-examples)
+ [Keyword arguments](#keyword-arguments)
+ [Generating a random string](#generating-a-random-string)

### Result example
Results are returned as a string, regardless of keyword arguments supplied. 

```shell
lqp7iGsob0
```

### Keyword arguments
This method supports four keywords.

| Keyword | Data type | Default | Allowed values |
| :-- | :-- | :-- | :-- |
| `length` | Integer | __10__ | __Any__ <BR/><BR/><small>Performance will be impacted by generating extremely long strings</small> |
| `include_letters` | Boolean | __True__ | __True__ or __False__ |
| `include_digits` | Boolean | __True__ | __True__ or __False__ |
| `include_specials` | Boolean | __False__ | __True__ or __False__ |

### Generating a random string

Calling the function without arguments will produce a 10 character long string of numbers and mixed-case letters similar to the result example above. 

Keywords may be provided in any order and combination.

#### Code example
```python
from falconpy import random_string
result = random_string()
print(result)
```

#### Output example
```shell
lqp7iGsob0
```

The length of the returned string can be specified using the `length` keyword argument.

#### Code example
```python
from falconpy import random_string
result = random_string(length=25)
print(result)
```

#### Output example
```shell
LOtxDgHV9z0OblG1wOykSFgLm
```

Letters, numerical digits and special characters can be enabled and disabled using the `include_letters`, `include_digits` and `include_specials` keywords.

The following example will generate a string of 10 numbers.

#### Code example
```python
from falconpy import random_string
result = random_string(include_letters=False)
```

#### Output example

[!IMPORTANT]
> The generated value is returned as a string.

```shell
6759739861
```

This example will generate a 25 character string, containing numbers, numerical digits and special characters.
#### Code example
```python
from falconpy import random_string
result = random_string(length=25, include_specials=True)
```

#### Output example
```shell
0h&OLSUofllhtUwbZdwu@BymF
```

## Simple text colorization

## Waiting indicator

-->