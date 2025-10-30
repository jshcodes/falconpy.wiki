![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Looking up API Operations
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.3-19F?logo=gitbook&logoColor=white)

This helper provides developers with a simple function to search for any currently supported CrowdStrike API operation by operation ID, route, or service collection.

> The _find_operation_ function was first introduced in FalconPy v1.5.3.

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
```