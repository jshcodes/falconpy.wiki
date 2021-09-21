![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Real Time Response service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[RTR_AggregateSessions](#rtr_aggregatesessions)__</td></tr><tr><td>PEP 8</td><td>[aggregate_sessions](#rtr_aggregatesessions)</td></tr></table> | Get aggregates on session data. |
| <table><tr><td colspan='2'>__[BatchActiveResponderCmd](#batchactiverespondercmd)__</td></tr><tr><td>PEP 8</td><td>[batch_active_responder_command](#batchactiverespondercmd)</td></tr></table> | Batch executes a RTR active-responder command across the hosts mapped to the given batch ID. |
| <table><tr><td colspan='2'>__[BatchCmd](#batchcmd)__</td></tr><tr><td>PEP 8</td><td>[batch_command](#batchcmd)</td></tr></table> | Batch executes a RTR read-only command across the hosts mapped to the given batch ID. |
| <table><tr><td colspan='2'>__[BatchGetCmdStatus](#batchgetcmdstatus)__</td></tr><tr><td>PEP 8</td><td>[batch_get_command_status](#batchgetcmdstatus)</td></tr></table> | Retrieves the status of the specified batch get command.  Will return successful files when they are finished processing. |
| <table><tr><td colspan='2'>__[BatchGetCmd](#batchgetcmd)__</td></tr><tr><td>PEP 8</td><td>[batch_get_command](#batchgetcmd)</td></tr></table> | Batch executes `get` command across hosts to retrieve files. After this call is made `GET /real-time-response/combined/batch-get-command/v1` is used to query for the results. |
| <table><tr><td colspan='2'>__[BatchInitSessions](#batchinitsessions)__</td></tr><tr><td>PEP 8</td><td>[batch_init_sessions](#batchinitsessions)</td></tr></table> | Batch initialize a RTR session on multiple hosts.  Before any RTR commands can be used, an active session is needed on the host. |
| <table><tr><td colspan='2'>__[BatchRefreshSessions](#batchrefreshsessions)__</td></tr><tr><td>PEP 8</td><td>[batch_refresh_sessions](#batchrefreshsessions)</td></tr></table> | Batch refresh a RTR session on multiple hosts. RTR sessions will expire after 10 minutes unless refreshed. |
| <table><tr><td colspan='2'>__[RTR_CheckActiveResponderCommandStatus](#rtr_checkactiverespondercommandstatus)__</td></tr><tr><td>PEP 8</td><td>[check_active_responder_command_status](#rtr_checkactiverespondercommandstatus)</td></tr></table> | Get status of an executed active-responder command on a single host. |
| <table><tr><td colspan='2'>__[RTR_ExecuteActiveResponderCommand](#rtr_executeactiverespondercommand)__</td></tr><tr><td>PEP 8</td><td>[execute_active_responder_command](#rtr_executeactiverespondercommand)</td></tr></table> | Execute an active responder command on a single host. |
| <table><tr><td colspan='2'>__[RTR_CheckCommandStatus](#rtr_checkcommandstatus)__</td></tr><tr><td>PEP 8</td><td>[check_command_status](#rtr_checkcommandstatus)</td></tr></table> | Get status of an executed command on a single host. |
| <table><tr><td colspan='2'>__[RTR_ExecuteCommand](#rtr_executecommand)__</td></tr><tr><td>PEP 8</td><td>[execute_command](#rtr_executecommand)</td></tr></table> | Execute a command on a single host. |
| <table><tr><td colspan='2'>__[RTR_GetExtractedFileContents](#rtr_getextractedfilecontents)__</td></tr><tr><td>PEP 8</td><td>[get_extracted_file_contents](#rtr_getextractedfilecontents)</td></tr></table> | Get RTR extracted file contents for specified session and sha256. |
| <table><tr><td colspan='2'>__[RTR_ListFiles](#rtr_listfiles)__</td></tr><tr><td>PEP 8</td><td>[list_files](#rtr_listfiles)</td></tr></table> | Get a list of files for the specified RTR session. |
| <table><tr><td colspan='2'>__[RTR_DeleteFile](#rtr_deletefile)__</td></tr><tr><td>PEP 8</td><td>[delete_file](#rtr_deletefile)</td></tr></table> | Delete a RTR session file. |
| <table><tr><td colspan='2'>__[RTR_ListQueuedSessions](#rtr_listqueuedsessions)__</td></tr><tr><td>PEP 8</td><td>[list_queued_sessions](#rtr_listqueuedsessions)</td></tr></table> | Get queued session metadata by session ID. |
| <table><tr><td colspan='2'>__[RTR_DeleteQueuedSession](#rtr_deletequeuedsession)__</td></tr><tr><td>PEP 8</td><td>[delete_queued_session](#rtr_deletequeuedsession)</td></tr></table> | Delete a queued session command |
| <table><tr><td colspan='2'>__[RTR_PulseSession](#rtr_pulsesession)__</td></tr><tr><td>PEP 8</td><td>[pulse_session](#rtr_pulsesession)</td></tr></table> | Refresh a session timeout on a single host. |
| <table><tr><td colspan='2'>__[RTR_ListSessions](#rtr_listsessions)__</td></tr><tr><td>PEP 8</td><td>[list_sessions](#rtr_listsessions)</td></tr></table> | Get session metadata by session id. |
| <table><tr><td colspan='2'>__[RTR_InitSession](#rtr_initsession)__</td></tr><tr><td>PEP 8</td><td>[init_session](#rtr_initsession)</td></tr></table> | Initialize a new session with the RTR cloud. |
| <table><tr><td colspan='2'>__[RTR_DeleteSession](#rtr_deletesession)__</td></tr><tr><td>PEP 8</td><td>[delete_session](#rtr_deletesession)</td></tr></table> | Delete a session. |
| <table><tr><td colspan='2'>__[RTR_ListAllSessions](#rtr_listallsessions)__</td></tr><tr><td>PEP 8</td><td>[list_all_sessions](#rtr_listallsessions)</td></tr></table> | Get a list of session_ids. |


### RTR_AggregateSessions
Get aggregates on session data.

#### PEP8 method name
*aggregate_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Supported aggregations:  - `term` - `date_range`  Supported aggregation members:  **`date_ranges`** If peforming a date range query specify the **`from`** and **`to`** date ranges.  These can be in common date formats like `2019-07-18` or `now` **`field`** Term you want to aggregate on.  If doing a `date_range` query, this is the date field you want to apply the date ranges to **`filter`** Optional filter criteria in the form of an FQL query. For more information about FQL queries, see our [FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). **`name`** Name of the aggregation **`size`** Size limit to apply to the queries. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_sessions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_AggregateSessions(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_AggregateSessions", body=BODY)
print(response)

```

### BatchActiveResponderCmd
Batch executes a RTR active-responder command across the hosts mapped to the given batch ID.

#### PEP8 method name
*batch_active_responder_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `cp` - `encrypt` - `env` - `eventlog` - `filehash` - `get` - `getsid` - `help` - `history` - `ipconfig` - `kill` - `ls` - `map` - `memdump` - `mkdir` - `mount` - `mv` - `netstat` - `ps` - `reg query` - `reg set` - `reg delete` - `reg load` - `reg unload` - `restart` - `rm` - `runscript` - `shutdown` - `unmap` - `update history` - `update install` - `update list` - `update query` - `xmemdump` - `zip`  **`base_command`** Active-Responder command type we are going to execute, for example: `get` or `cp`.  Refer to the RTR documentation for the full list of commands. **`batch_id`** Batch ID to execute the command on.  Received from `/real-time-response/combined/init-sessions/v1`. **`command_string`** Full command string for the command. For example  `get some_file.txt` **`optional_hosts`** List of a subset of hosts we want to run the command on.  If this list is supplied, only these hosts will receive the command. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_active_responder_command(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchActiveResponderCmd(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("BatchActiveResponderCmd", parameters=PARAMS, body=BODY)
print(response)

```

### BatchCmd
Batch executes a RTR read-only command across the hosts mapped to the given batch ID.

#### PEP8 method name
*batch_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `env` - `eventlog` - `filehash` - `getsid` - `help` - `history` - `ipconfig` - `ls` - `mount` - `netstat` - `ps` - `reg query`  **`base_command`** read-only command type we are going to execute, for example: `ls` or `cd`.  Refer to the RTR documentation for the full list of commands. **`batch_id`** Batch ID to execute the command on.  Received from `/real-time-response/combined/init-sessions/v1`. **`command_string`** Full command string for the command. For example  `cd C:some_directory` **`optional_hosts`** List of a subset of hosts we want to run the command on.  If this list is supplied, only these hosts will receive the command. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_command(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchCmd(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("BatchCmd", parameters=PARAMS, body=BODY)
print(response)

```

### BatchGetCmdStatus
Retrieves the status of the specified batch get command.  Will return successful files when they are finished processing.

#### PEP8 method name
*batch_get_command_status*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __batch_get_cmd_req_id__ | query | _string_ | Batch Get Command Request ID received from `/real-time-response/combined/get-command/v1` |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.batch_get_command_status(timeout=integer,
                                           timeout_duration="string",
                                           batch_get_cmd_req_id="string"
                                           )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.BatchGetCmdStatus(timeout=integer,
                                    timeout_duration="string",
                                    batch_get_cmd_req_id="string"
                                    )
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string",
    "batch_get_cmd_req_id": "string"
}

response = falcon.command("BatchGetCmdStatus", parameters=PARAMS)
print(response)

```

### BatchGetCmd
Batch executes `get` command across hosts to retrieve files. After this call is made `GET /real-time-response/combined/batch-get-command/v1` is used to query for the results.

#### PEP8 method name
*batch_get_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | **`batch_id`** Batch ID to execute the command on.  Received from `/real-time-response/combined/init-sessions/v1`. **`file_path`** Full path to the file that is to be retrieved from each host in the batch. **`optional_hosts`** List of a subset of hosts we want to run the command on.  If this list is supplied, only these hosts will receive the command. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_get_command(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchGetCmd(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("BatchGetCmd", parameters=PARAMS, body=BODY)
print(response)

```

### BatchInitSessions
Batch initialize a RTR session on multiple hosts.  Before any RTR commands can be used, an active session is needed on the host.

#### PEP8 method name
*batch_init_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | **`host_ids`** List of host agent ID's to initialize a RTR session on **`existing_batch_id`** Optional batch ID. Use an existing batch ID if you want to initialize new hosts and add them to the existing batch |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_init_sessions(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchInitSessions(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("BatchInitSessions", parameters=PARAMS, body=BODY)
print(response)

```

### BatchRefreshSessions
Batch refresh a RTR session on multiple hosts. RTR sessions will expire after 10 minutes unless refreshed.

#### PEP8 method name
*batch_refresh_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | **`batch_id`** Batch ID to execute the command on.  Received from `/real-time-response/combined/init-sessions/v1`. **`hosts_to_remove`** Hosts to remove from the batch session.  Heartbeats will no longer happen on these hosts and the sessions will expire. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_refresh_sessions(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchRefreshSessions(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "timeout": integer,
    "timeout_duration": "string"
}

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("BatchRefreshSessions", parameters=PARAMS, body=BODY)
print(response)

```

### RTR_CheckActiveResponderCommandStatus
Get status of an executed active-responder command on a single host.

#### PEP8 method name
*check_active_responder_command_status*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cloud_request_id__ | query | _string_ | Cloud Request ID of the executed command to query |
| :white_check_mark: | __sequence_id__ | query | _integer_ | Sequence ID that we want to retrieve. Command responses are chunked across sequences |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.check_active_responder_command_status(cloud_request_id="string", sequence_id=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_CheckActiveResponderCommandStatus(cloud_request_id="string", sequence_id=integer)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cloud_request_id": "string",
    "sequence_id": integer
}

response = falcon.command("RTR_CheckActiveResponderCommandStatus", parameters=PARAMS)
print(response)

```

### RTR_ExecuteActiveResponderCommand
Execute an active responder command on a single host.

#### PEP8 method name
*execute_active_responder_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `cp` - `encrypt` - `env` - `eventlog` - `filehash` - `get` - `getsid` - `help` - `history` - `ipconfig` - `kill` - `ls` - `map` - `memdump` - `mkdir` - `mount` - `mv` - `netstat` - `ps` - `reg query` - `reg set` - `reg delete` - `reg load` - `reg unload` - `restart` - `rm` - `runscript` - `shutdown` - `unmap` - `update history` - `update install` - `update list` - `update query` - `xmemdump` - `zip`  Required values.  The rest of the fields are unused. **`base_command`** Active-Responder command type we are going to execute, for example: `get` or `cp`.  Refer to the RTR documentation for the full list of commands. **`command_string`** Full command string for the command. For example  `get some_file.txt` **`session_id`** RTR session ID to run the command on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.execute_active_responder_command(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_ExecuteActiveResponderCommand(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_ExecuteActiveResponderCommand", body=BODY)
print(response)

```

### RTR_CheckCommandStatus
Get status of an executed command on a single host.

#### PEP8 method name
*check_command_status*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __cloud_request_id__ | query | _string_ | Cloud Request ID of the executed command to query |
| :white_check_mark: | __sequence_id__ | query | _integer_ | Sequence ID that we want to retrieve. Command responses are chunked across sequences |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.check_command_status(cloud_request_id="string", sequence_id=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_CheckCommandStatus(cloud_request_id="string", sequence_id=integer)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "cloud_request_id": "string",
    "sequence_id": integer
}

response = falcon.command("RTR_CheckCommandStatus", parameters=PARAMS)
print(response)

```

### RTR_ExecuteCommand
Execute a command on a single host.

#### PEP8 method name
*execute_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `env` - `eventlog` - `filehash` - `getsid` - `help` - `history` - `ipconfig` - `ls` - `mount` - `netstat` - `ps` - `reg query`  Required values.  The rest of the fields are unused. **`base_command`** read-only command type we are going to execute, for example: `ls` or `cd`.  Refer to the RTR documentation for the full list of commands. **`command_string`** Full command string for the command. For example  `cd C:some_directory` **`session_id`** RTR session ID to run the command on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.execute_command(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_ExecuteCommand(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_ExecuteCommand", body=BODY)
print(response)

```

### RTR_GetExtractedFileContents
Get RTR extracted file contents for specified session and sha256.

#### PEP8 method name
*get_extracted_file_contents*

#### Content-Type
- Produces: _application/x-7z-compressed_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __session_id__ | query | _string_ | RTR Session id |
| :white_check_mark: | __sha256__ | query | _string_ | Extracted SHA256 (e.g. 'efa256a96af3b556cd3fc9d8b1cf587d72807d7805ced441e8149fc279db422b') |
| | __filename__ | query | _string_ | Filename to use for the archive name and the file within the archive. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

save_file = "some_file.7z"

response = falcon.get_extracted_file_contents(session_id="string",
                                              sha256="string",
                                              filename="string"
                                              )
open(save_file, 'wb').write(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

save_file = "some_file.7z"

response = falcon.RTR_GetExtractedFileContents(session_id="string",
                                               sha256="string",
                                               filename="string"
                                               )
open(save_file, 'wb').write(response)
```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "session_id": "string",
    "sha256": "string",
    "filename": "string"
}

save_file = "some_file.7z"

response = falcon.command("RTR_GetExtractedFileContents", parameters=PARAMS)
open(save_file, 'wb').write(response)
```

### RTR_ListFiles
Get a list of files for the specified RTR session.

#### PEP8 method name
*list_files*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __session_id__ | query | _string_ | RTR Session id |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.list_files(session_id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_ListFiles(session_id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "session_id": "string"
}

response = falcon.command("RTR_ListFiles", parameters=PARAMS)
print(response)

```

### RTR_DeleteFile
Delete a RTR session file.

#### PEP8 method name
*delete_file*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | RTR Session file id |
| :white_check_mark: | __session_id__ | query | _string_ | RTR Session id |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_file(session_id="string", ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RTR_DeleteFile(session_id="string", ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "session_id": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RTR_DeleteFile", parameters=PARAMS, ids=id_list)
print(response)

```

### RTR_ListQueuedSessions
Get queued session metadata by session ID.

#### PEP8 method name
*list_queued_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | **`ids`** List of RTR sessions to retrieve.  RTR will only return the sessions that were created by the calling user |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.list_queued_sessions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_ListQueuedSessions(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_ListQueuedSessions", body=BODY)
print(response)

```

### RTR_DeleteQueuedSession
Delete a queued session command

#### PEP8 method name
*delete_queued_session*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __session_id__ | query | _string_ | RTR Session id |
| :white_check_mark: | __cloud_request_id__ | query | _string_ | Cloud Request ID of the executed command to query |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.delete_queued_session(session_id="string", cloud_request_id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_DeleteQueuedSession(session_id="string", cloud_request_id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "session_id": "string",
    "cloud_request_id": "string"
}

response = falcon.command("RTR_DeleteQueuedSession", parameters=PARAMS)
print(response)

```

### RTR_PulseSession
Refresh a session timeout on a single host.

#### PEP8 method name
*pulse_session*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | **`device_id`** The host agent ID to refresh the RTR session on.  RTR will retrieve an existing session for the calling user on this host |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.pulse_session(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_PulseSession(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_PulseSession", body=BODY)
print(response)

```

### RTR_ListSessions
Get session metadata by session id.

#### PEP8 method name
*list_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | **`ids`** List of RTR sessions to retrieve.  RTR will only return the sessions that were created by the calling user |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.list_sessions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_ListSessions(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_ListSessions", body=BODY)
print(response)

```

### RTR_InitSession
Initialize a new session with the RTR cloud.

#### PEP8 method name
*init_session*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | **`device_id`** The host agent ID to initialize the RTR session on.  RTR will retrieve an existing session for the calling user on this host |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.init_session(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_InitSession(body=BODY)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.command("RTR_InitSession", body=BODY)
print(response)

```

### RTR_DeleteSession
Delete a session.

#### PEP8 method name
*delete_session*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __session_id__ | query | _string_ | RTR Session id |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.delete_session(session_id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_DeleteSession(session_id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "session_id": "string"
}

response = falcon.command("RTR_DeleteSession", parameters=PARAMS)
print(response)

```

### RTR_ListAllSessions
Get a list of session_ids.

#### PEP8 method name
*list_all_sessions*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Sort by spec. Ex: 'date_created|asc'. |
| | __filter__ | query | _string_ | Optional filter criteria in the form of an FQL query. For more information about FQL queries, see our [FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). “user_id” can accept a special value ‘@me’ which will restrict results to records with current user’s ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.list_all_sessions(offset="string",
                                    limit=integer,
                                    sort="string",
                                    filter="string"
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response import RealTimeResponse

falcon = RealTimeResponse(client_id="API_CLIENT_ID_HERE",
                          client_secret="API_CLIENT_SECRET_HERE"
                          )

response = falcon.RTR_ListAllSessions(offset="string",
                                      limit=integer,
                                      sort="string",
                                      filter="string"
                                      )
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "offset": "string",
    "limit": integer,
    "sort": "string",
    "filter": "string"
}

response = falcon.command("RTR_ListAllSessions", parameters=PARAMS)
print(response)

```

