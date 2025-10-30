![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the HTTP Event Collector (HEC)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.3-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/ngsiem#what-the-hec)

This helper provides developers with a simple solution for ingesting data into Falcon NG-SIEM. A [code sample](https://github.com/CrowdStrike/falconpy/tree/main/samples/ngsiem#what-the-hec) that uses this helper has been posted to the FalconPy [sample library](https://github.com/CrowdStrike/falconpy/tree/main/samples).

> The _HEC_ class was first introduced in FalconPy v1.5.1.

> __PLEASE NOTE__: This helper only provides a solution for ingesting data, and does not address parsing requirements. For more detail regarding parser development and configuration refer to the [Falcon NG-SIEM documentation](https://falcon.crowdstrike.com/documentation/category/mv4e4o8e/parsers) within the Falcon console.

+ [Keyword arguments](#keyword-arguments)
+ [Properties](#properties)
+ [Methods](#methods)
+ [Usage examples](#usage-examples)

## Keyword arguments

The __HEC__ helper class leverages simple keywords to specify NG-SIEM ingestion and logging options.
The following keywords are supported when creating an instance of the __HEC__ helper class.

| Argument | Data type | Default | Description |
| :-- | :-- | :-- | :-- |
| `api_key` | _string_ | __None__ | Falcon NG-SIEM API key. |
| `api_url_key` | _string_ | __None__ | Falcon NG-SIEM URL key. Used to craft the target URL. |
| `debug` | _boolean_ | __False__ | Enable debugging. |
| `ingest_format` | _string_ | __json__ | Ingest data format.<BR/><BR/>Allowed Values<UL><LI>`json`</LI><LI>`yaml`</LI><LI>`xml`</LI><LI>`csv`</LI></UL> |
| `ingest_region` | _string_ | __us1__ | NG-SIEM ingest region. <BR/><BR/>Allowed Values<UL><LI>`us1`</LI><LI>`us2`</LI><LI>`eu1`</LI><LI>`usgov1`</LI><LI>`usgov2`</LI></UL> |
| `ingest_timeout` | _string_ | __5__ | Ingest submission request timeout (in seconds). |
| `raw_ingest` | _boolean_ | __False__ | Use the NG-SIEM raw ingestion endpoint. |
| `retry_count` | _integer_ | __3__ | Number of request retries before erroring on a thread. |
| `sanitize_log` | _boolean_ | __True__ | Sanitize bearer tokens from debug logs. |
| `thread_count` | _integer_ | CPU count times 2, or __50__<BR/>(whichever is smaller) | Number of threads to use for asynchronous processing. |

## Properties

Once created, the following properties are available within an instance of the __HEC__ helper class.

| Property | Data type | Mutable | Category | Description |
| :-- | :-- | :-- | :-- | :-- |
| `file_log` | _integer_ | __Yes__ | _**Logging**_ | Integer used to indicate if log data is being written to a file. |
| `hec_headers` | _dictionary_ | __No__ | _**Ingest Config**_ | The authorization headers provided as part of a ingestion HTTP request. Calculated from the `ingest_key` and `ingest_format`. |
| `ingest_base_url` | _string_ | __Yes__ | _**Ingest Config**_ | Base URL used during NG-SIEM endpoint creation. |
| `ingest_config` | _IngestConfig_ | __Yes__ | _**Ingest Config**_ | The object used for storing ingestion configuration settings. |
| `ingest_format` | _string_ | __Yes__ | _**Ingest Config**_ | Format for ingested data. |
| `ingest_format_name` | _string_ | __No__ | _**Ingest Config**_ | The string used to identify the ingestion data format type. |
| `ingest_key` | _string_ | __Yes__ | _**Ingest Config**_ | NG-SIEM API key. |
| `ingest_timeout` | _integer_ | __Yes__ | _**Ingest Config**_ | URL request timeout. |
| `ingest_timeunit` | _string_ | __Yes__ | _**Ingest Config**_ | Timeunits used for data ingested. |
| `ingest_url` | _string_ | __No__ | _**Ingest Config**_ | The destination URL used for data import, calculated from the `ingest_url_key` and `ingest_base_url`. |
| `ingest_url_key` | _string_ | __Yes__ | _**Ingest Config**_ | NG-SIEM URL key. |
| `last_message` | _string_ | __Yes__ | _**Collector**_ | The last received HTTP status message. |
| `last_status` | _integer_ | __Yes__ | _**Collector**_ | The last received HTTP status code. |
| `log` | _Logger_ | __No__ | _**Logging**_ | Log object provided by the log facility. |
| `log_facility` | _LogFacility_ | __Yes__ | _**Logging**_ | Logging facility used for API debug output. |
| `raw_ingest` | _boolean_ | __Yes__ | _**Ingest Config**_ | Flag indicating if the raw ingestion endpoint should be used. |
| `raw_ingest_url` | _string_ | __No__ | _**Ingest Config**_ | The destination URL used for raw data import, calculated from the `ingest_url`. |
| `retry_count` | _integer_ | __Yes__ | _**Session Management**_ | HTTP request retry count. |
| `sanitize_log` | _boolean_ | __Yes__ | _**Logging**_ | Flag indicating if log sanitization is enabled. |
| `session_manager` | _SessionManager_ | __Yes__ | _**Session Management**_ | Manager object used to handle sessions during asynchronous processing. |
| `sessions` | list of _Session_ | __Yes__ | _**Session Management**_ | Returns the list of sessions currently in use. |
| `thread_count` | _integer_ | __Yes__ | _**Session Management**_ | Threads used in asynchronous session management. |


## Methods
The __HEC__ helper class provides several methods for ingesting data and testing connectivity.

### send_event
Sends a single event to Falcon NG-SIEM.

##### Keyword arguments

| Argument | Data type | Description |
| :-- | :-- | :-- |
| `evt` | _dictionary_ or _string_ | Event data to be consumed. |

### send_event_file
Processes and sends a file to Falcon NG-SIEM.

##### Keyword arguments

| Argument | Data type | Description |
| :-- | :-- | :-- |
| `event_file` | _string_ | File location containing the event data to be consumed. |

### send_event_list
Sends a list of events to Falcon NG-SIEM.

##### Keyword arguments

| Argument | Data type | Description |
| :-- | :-- | :-- |
| `event_list` | _list of dictionaries_ or a list of _IngestPayload_ | List of data events to be consumed. |
| `show_progress` | _boolean_ | Flag indicating if a progress indicator should be shown. |

### test_connection
Tests connectivity to the Falcon NG-SIEM endpoint.

##### Keyword arguments

__None__ 


## Usage examples

#### Single event import
This example imports a single JSON formatted event.

```python
from falconpy import HEC

payload = {
    "host": "sample-host",
    "message": "Sample message",
    "fields": {
        "#falconpy": "Sample payload"
    }
}    
hec = HEC(api_key=NGSIEM_API_KEY,
          api_url_key=NGSIEM_URL_KEY
          )
hec.send_event(payload)
```

This example imports a single JSON formatted event using the HEC context manager.

```python
from falconpy import HEC

payload = {
    "host": "sample-host",
    "message": "Sample message",
    "fields": {
        "#falconpy": "Sample payload"
    }
}    
with HEC(api_key=NGSIEM_API_KEY,
         api_url_key=NGSIEM_URL_KEY
         ) as hec:
    hec.send_event(payload)
```

#### List import
This example imports a list of JSON formatted events.

```python
from falconpy import HEC

payload = [{
    "host": "sample-host",
    "message": "Sample message",
    "fields": {
        "#falconpy": "Sample payload"
    }
},
{
    "host": "sample-host",
    "message": "Sample message",
    "fields": {
        "#falconpy": "Sample payload"
    }
}]    
hec = HEC(api_key=NGSIEM_API_KEY,
          api_url_key=NGSIEM_URL_KEY
          )
hec.send_event_list(payload)
```

#### Raw import
This example imports a raw file of JSON events.

```python
from falconpy import HEC

hec = HEC(api_key=NGSIEM_API_KEY,
          api_url_key=NGSIEM_URL_KEY,
          raw_ingest=True
          )
hec.send_event_file("sample_import_file.json")
```

###### Contents of sample_import_file.json
```json
{"event": {"category": ["host"], "host": "IV1IDSBP", "kind": "event", "module": "crowdstrike-falconpy-hec", "timestamp": 1747771778324434944, "type": ["info"], "timeunit": "nanoseconds", "message": "VP35ya83siwOC9bThq0U"}}
{"event": {"category": ["host"], "host": "XIHQBIOV", "kind": "event", "module": "crowdstrike-falconpy-hec", "timestamp": 1747771778324711936, "type": ["info"], "timeunit": "nanoseconds", "message": "ngZbqZroR8763eMODCWN"}}
{"event": {"category": ["host"], "host": "6MNTM8B8", "kind": "event", "module": "crowdstrike-falconpy-hec", "timestamp": 1747771778324791808, "type": ["info"], "timeunit": "nanoseconds", "message": "S4TCr7nY6u8fALOKHAQt"}}
```