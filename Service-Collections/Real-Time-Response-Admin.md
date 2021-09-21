![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Real Time Response Admin service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) ![Documentation Version](https://img.shields.io/badge/Documentation_Version-0.7.0-blue)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[BatchAdminCmd](#batchadmincmd)__</td></tr><tr><td>PEP 8</td><td>[batch_admin_command](#batchadmincmd)</td></tr></table> | Batch executes a RTR administrator command across the hosts mapped to the given batch ID. |
| <table><tr><td colspan='2'>__[RTR_CheckAdminCommandStatus](#rtr_checkadmincommandstatus)__</td></tr><tr><td>PEP 8</td><td>[check_admin_command_status](#rtr_checkadmincommandstatus)</td></tr></table> | Get status of an executed RTR administrator command on a single host. |
| <table><tr><td colspan='2'>__[RTR_ExecuteAdminCommand](#rtr_executeadmincommand)__</td></tr><tr><td>PEP 8</td><td>[execute_admin_command](#rtr_executeadmincommand)</td></tr></table> | Execute a RTR administrator command on a single host. |
| <table><tr><td colspan='2'>__[RTR_GetPut_Files](#rtr_getput_files)__</td></tr><tr><td>PEP 8</td><td>[get_put_files](#rtr_getput_files)</td></tr></table> | Get put-files based on the ID's given. These are used for the RTR `put` command. |
| <table><tr><td colspan='2'>__[RTR_CreatePut_Files](#rtr_createput_files)__</td></tr><tr><td>PEP 8</td><td>[create_put_files](#rtr_createput_files)</td></tr></table> | Upload a new put-file to use for the RTR `put` command. |
| <table><tr><td colspan='2'>__[RTR_DeletePut_Files](#rtr_deleteput_files)__</td></tr><tr><td>PEP 8</td><td>[delete_put_files](#rtr_deleteput_files)</td></tr></table> | Delete a put-file based on the ID given.  Can only delete one file at a time. |
| <table><tr><td colspan='2'>__[RTR_GetScripts](#rtr_getscripts)__</td></tr><tr><td>PEP 8</td><td>[get_scripts](#rtr_getscripts)</td></tr></table> | Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command. |
| <table><tr><td colspan='2'>__[RTR_CreateScripts](#rtr_createscripts)__</td></tr><tr><td>PEP 8</td><td>[create_scripts](#rtr_createscripts)</td></tr></table> | Upload a new custom-script to use for the RTR `runscript` command. |
| <table><tr><td colspan='2'>__[RTR_DeleteScripts](#rtr_deletescripts)__</td></tr><tr><td>PEP 8</td><td>[delete_scripts](#rtr_deletescripts)</td></tr></table> | Delete a custom-script based on the ID given.  Can only delete one script at a time. |
| <table><tr><td colspan='2'>__[RTR_UpdateScripts](#rtr_updatescripts)__</td></tr><tr><td>PEP 8</td><td>[update_scripts](#rtr_updatescripts)</td></tr></table> | Upload a new scripts to replace an existing one. |
| <table><tr><td colspan='2'>__[RTR_ListPut_Files](#rtr_listput_files)__</td></tr><tr><td>PEP 8</td><td>[list_put_files](#rtr_listput_files)</td></tr></table> | Get a list of put-file ID's that are available to the user for the `put` command. |
| <table><tr><td colspan='2'>__[RTR_ListScripts](#rtr_listscripts)__</td></tr><tr><td>PEP 8</td><td>[list_scripts](#rtr_listscripts)</td></tr></table> | Get a list of custom-script ID's that are available to the user for the `runscript` command. |


### BatchAdminCmd
Batch executes a RTR administrator command across the hosts mapped to the given batch ID.

#### PEP8 method name
*batch_admin_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __timeout__ | query | _integer_ | Timeout for how long to wait for the request in seconds, default timeout is 30 seconds. Maximum is 10 minutes. |
| | __timeout_duration__ | query | _string_ | Timeout duration for for how long to wait for the request in duration syntax. Example, `10s`. Valid units: `ns, us, ms, s, m, h`. Maximum is 10 minutes. |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `cp` - `encrypt` - `env` - `eventlog` - `filehash` - `get` - `getsid` - `help` - `history` - `ipconfig` - `kill` - `ls` - `map` - `memdump` - `mkdir` - `mount` - `mv` - `netstat` - `ps` - `put` - `reg query` - `reg set` - `reg delete` - `reg load` - `reg unload` - `restart` - `rm` - `run` - `runscript` - `shutdown` - `unmap` - `update history` - `update install` - `update list` - `update query` - `xmemdump` - `zip`  **`base_command`** Active-Responder command type we are going to execute, for example: `get` or `cp`.  Refer to the RTR documentation for the full list of commands. **`batch_id`** Batch ID to execute the command on.  Received from `/real-time-response/combined/init-sessions/v1`. **`command_string`** Full command string for the command. For example  `get some_file.txt` **`optional_hosts`** List of a subset of hosts we want to run the command on.  If this list is supplied, only these hosts will receive the command. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.batch_admin_command(timeout=integer, timeout_duration="string", body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.BatchAdminCmd(timeout=integer, timeout_duration="string", body=BODY)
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

response = falcon.command("BatchAdminCmd", parameters=PARAMS, body=BODY)
print(response)

```

### RTR_CheckAdminCommandStatus
Get status of an executed RTR administrator command on a single host.

#### PEP8 method name
*check_admin_command_status*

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
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.check_admin_command_status(cloud_request_id="string", sequence_id=integer)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.RTR_CheckAdminCommandStatus(cloud_request_id="string", sequence_id=integer)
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

response = falcon.command("RTR_CheckAdminCommandStatus", parameters=PARAMS)
print(response)

```

### RTR_ExecuteAdminCommand
Execute a RTR administrator command on a single host.

#### PEP8 method name
*execute_admin_command*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ | Use this endpoint to run these [real time response commands](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#rtr_commands): - `cat` - `cd` - `clear` - `cp` - `encrypt` - `env` - `eventlog` - `filehash` - `get` - `getsid` - `help` - `history` - `ipconfig` - `kill` - `ls` - `map` - `memdump` - `mkdir` - `mount` - `mv` - `netstat` - `ps` - `put` - `reg query` - `reg set` - `reg delete` - `reg load` - `reg unload` - `restart` - `rm` - `run` - `runscript` - `shutdown` - `unmap` - `update history` - `update install` - `update list` - `update query` - `xmemdump` - `zip`  Required values.  The rest of the fields are unused. **`base_command`** Active-Responder command type we are going to execute, for example: `get` or `cp`.  Refer to the RTR documentation for the full list of commands. **`command_string`** Full command string for the command. For example  `get some_file.txt` **`session_id`** RTR session ID to run the command on |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.execute_admin_command(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.RTR_ExecuteAdminCommand(body=BODY)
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

response = falcon.command("RTR_ExecuteAdminCommand", body=BODY)
print(response)

```

### RTR_GetPut_Files
Get put-files based on the ID's given. These are used for the RTR `put` command.

#### PEP8 method name
*get_put_files*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | File IDs |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_put_files(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RTR_GetPut_Files(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RTR_GetPut_Files", ids=id_list)
print(response)

```

### RTR_CreatePut_Files
Upload a new put-file to use for the RTR `put` command.

#### PEP8 method name
*create_put_files*

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __file__ | formData | _file_ | put-file to upload |
| :white_check_mark: | __description__ | formData | _string_ | File description |
| | __name__ | formData | _string_ | File name (if different than actual file name) |
| | __comments_for_audit_log__ | formData | _string_ | The audit log comment |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string"
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.create_put_files(data=PAYLOAD, files=file_upload)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string"
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.RTR_CreatePut_Files(data=PAYLOAD, files=file_upload)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string"
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.command("RTR_CreatePut_Files", data=PAYLOAD, files=file_upload)
print(response)

```

### RTR_DeletePut_Files
Delete a put-file based on the ID given.  Can only delete one file at a time.

#### PEP8 method name
*delete_put_files*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | File id |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_put_files(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RTR_DeletePut_Files(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RTR_DeletePut_Files", ids=id_list)
print(response)

```

### RTR_GetScripts
Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command.

#### PEP8 method name
*get_scripts*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | File IDs |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_scripts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RTR_GetScripts(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RTR_GetScripts", ids=id_list)
print(response)

```

### RTR_CreateScripts
Upload a new custom-script to use for the RTR `runscript` command.

#### PEP8 method name
*create_scripts*

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __file__ | formData | _file_ | custom-script file to upload.  These should be powershell scripts. |
| :white_check_mark: | __description__ | formData | _string_ | File description |
| | __name__ | formData | _string_ | File name (if different than actual file name) |
| | __comments_for_audit_log__ | formData | _string_ | The audit log comment |
| :white_check_mark: | __permission_type__ | formData | _string_ | Permission for the custom-script. Valid permission values:   - `private`, usable by only the user who uploaded it   - `group`, usable by all RTR Admins   - `public`, usable by all active-responders and RTR admins |
| | __content__ | formData | _string_ | The script text that you want to use to upload |
| | __platform__ | formData | array (_string_) | Platforms for the file. Currently supports: windows, mac, linux, . If no platform is provided, it will default to 'windows' |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.create_scripts(data=PAYLOAD, files=file_upload)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.RTR_CreateScripts(data=PAYLOAD, files=file_upload)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.command("RTR_CreateScripts", data=PAYLOAD, files=file_upload)
print(response)

```

### RTR_DeleteScripts
Delete a custom-script based on the ID given.  Can only delete one script at a time.

#### PEP8 method name
*delete_scripts*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | _string_ | File id |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_scripts(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.RTR_DeleteScripts(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("RTR_DeleteScripts", ids=id_list)
print(response)

```

### RTR_UpdateScripts
Upload a new scripts to replace an existing one.

#### PEP8 method name
*update_scripts*

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | formData | _string_ | ID to update |
| | __file__ | formData | _file_ | custom-script file to upload.  These should be powershell scripts. |
| | __description__ | formData | _string_ | File description |
| | __name__ | formData | _string_ | File name (if different than actual file name) |
| | __comments_for_audit_log__ | formData | _string_ | The audit log comment |
| | __permission_type__ | formData | _string_ | Permission for the custom-script. Valid permission values:   - `private`, usable by only the user who uploaded it   - `group`, usable by all RTR Admins   - `public`, usable by all active-responders and RTR admins |
| | __content__ | formData | _string_ | The script text that you want to use to upload |
| | __platform__ | formData | array (_string_) | Platforms for the file. Currently supports: windows, mac,  |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "id": "string",
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.update_scripts(data=PAYLOAD, files=file_upload)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

PAYLOAD = {
    "id": "string",
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.RTR_UpdateScripts(data=PAYLOAD, files=file_upload)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PAYLOAD = {
    "id": "string",
    "description": "string",
    "name": "string",
    "comments_for_audit_log": "string",
    "permission_type": "string",
    "content": "string",
    "platform": [
       "string",
       "string"
    ]
}

file_upload = [('file', ('file.ext', open('file.ext','rb').read(), 'application/script'))]

response = falcon.command("RTR_UpdateScripts", data=PAYLOAD, files=file_upload)
print(response)

```

### RTR_ListPut_Files
Get a list of put-file ID's that are available to the user for the `put` command.

#### PEP8 method name
*list_put_files*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | Optional filter criteria in the form of an FQL query. For more information about FQL queries, see our [FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Sort by spec. Ex: 'created_at|asc'. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.list_put_files(filter="string",
                                 offset="string",
                                 limit=integer,
                                 sort="string"
                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.RTR_ListPut_Files(filter="string",
                                    offset="string",
                                    limit=integer,
                                    sort="string"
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
    "filter": "string",
    "offset": "string",
    "limit": integer,
    "sort": "string"
}

response = falcon.command("RTR_ListPut_Files", parameters=PARAMS)
print(response)

```

### RTR_ListScripts
Get a list of custom-script ID's that are available to the user for the `runscript` command.

#### PEP8 method name
*list_scripts*

#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __filter__ | query | _string_ | Optional filter criteria in the form of an FQL query. For more information about FQL queries, see our [FQL documentation in Falcon](https://falcon.crowdstrike.com/support/documentation/45/falcon-query-language-feature-guide). |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Sort by spec. Ex: 'created_at|asc'. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.list_scripts(filter="string",
                               offset="string",
                               limit=integer,
                               sort="string"
                               )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.real_time_response_admin import RealTimeResponseAdmin

falcon = RealTimeResponseAdmin(client_id="API_CLIENT_ID_HERE",
                               client_secret="API_CLIENT_SECRET_HERE"
                               )

response = falcon.RTR_ListScripts(filter="string",
                                  offset="string",
                                  limit=integer,
                                  sort="string"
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
    "filter": "string",
    "offset": "string",
    "limit": integer,
    "sort": "string"
}

response = falcon.command("RTR_ListScripts", parameters=PARAMS)
print(response)

```

