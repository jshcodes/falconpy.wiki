![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Using the Recon service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) ![Uber class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[AggregateNotificationsV1](#aggregatenotificationsv1)__</td></tr><tr><td>PEP8</td><td>[aggregate_notifications](#aggregatenotificationsv1)</td></tr></table> | Get notification aggregates as specified via JSON in request body. |
| <table><tr><td colspan='2'>__[PreviewRuleV1](#previewrulev1)__</td></tr><tr><td>PEP8</td><td>[preview_rule](#previewrulev1)</td></tr></table> | Preview rules notification count and distribution. This will return aggregations on: channel, count, site. |
| <table><tr><td colspan='2'>__[GetActionsV1](#getactionsv1)__</td></tr><tr><td>PEP8</td><td>[get_actions](#getactionsv1)</td></tr></table> | Get actions based on their IDs. IDs can be retrieved using the GET /queries/actions/v1 endpoint. |
| <table><tr><td colspan='2'>__[CreateActionsV1](#createactionsv1)__</td></tr><tr><td>PEP8</td><td>[create_actions](#createactionsv1)</td></tr></table> | Create actions for a monitoring rule. Accepts a list of actions that will be attached to the monitoring rule. |
| <table><tr><td colspan='2'>__[DeleteActionV1](#deleteactionv1)__</td></tr><tr><td>PEP8</td><td>[delete_action](#deleteactionv1)</td></tr></table> | Delete an action from a monitoring rule based on the action ID. |
| <table><tr><td colspan='2'>__[UpdateActionV1](#updateactionv1)__</td></tr><tr><td>PEP8</td><td>[update_action](#updateactionv1)</td></tr></table> | Update an action for a monitoring rule. |
| <table><tr><td colspan='2'>__[GetNotificationsDetailedTranslatedV1](#getnotificationsdetailedtranslatedv1)__</td></tr><tr><td>PEP8</td><td>[get_notifications_detailed_translated](#getnotificationsdetailedtranslatedv1)</td></tr></table> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match.This endpoint will return translated notification content. The only target language available is English. A single notification can be translated per request |
| <table><tr><td colspan='2'>__[GetNotificationsDetailedV1](#getnotificationsdetailedv1)__</td></tr><tr><td>PEP8</td><td>[get_notifications_detailed](#getnotificationsdetailedv1)</td></tr></table> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match. |
| <table><tr><td colspan='2'>__[GetNotificationsTranslatedV1](#getnotificationstranslatedv1)__</td></tr><tr><td>PEP8</td><td>[get_notifications_translated](#getnotificationstranslatedv1)</td></tr></table> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. This endpoint will return translated notification content. The only target language available is English. |
| <table><tr><td colspan='2'>__[GetNotificationsV1](#getnotificationsv1)__</td></tr><tr><td>PEP8</td><td>[get_notifications](#getnotificationsv1)</td></tr></table> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. |
| <table><tr><td colspan='2'>__[DeleteNotificationsV1](#deletenotificationsv1)__</td></tr><tr><td>PEP8</td><td>[delete_notifications](#deletenotificationsv1)</td></tr></table> | Delete notifications based on IDs. Notifications cannot be recovered after they are deleted. |
| <table><tr><td colspan='2'>__[UpdateNotificationsV1](#updatenotificationsv1)__</td></tr><tr><td>PEP8</td><td>[update_notifications](#updatenotificationsv1)</td></tr></table> | Update notification status or assignee. Accepts bulk requests |
| <table><tr><td colspan='2'>__[GetRulesV1](#getrulesv1)__</td></tr><tr><td>PEP8</td><td>[get_rules](#getrulesv1)</td></tr></table> | Get monitoring rules rules by provided IDs. |
| <table><tr><td colspan='2'>__[CreateRulesV1](#createrulesv1)__</td></tr><tr><td>PEP8</td><td>[create_rules](#createrulesv1)</td></tr></table> | Create monitoring rules. |
| <table><tr><td colspan='2'>__[DeleteRulesV1](#deleterulesv1)__</td></tr><tr><td>PEP8</td><td>[delete_rules](#deleterulesv1)</td></tr></table> | Delete monitoring rules. |
| <table><tr><td colspan='2'>__[UpdateRulesV1](#updaterulesv1)__</td></tr><tr><td>PEP8</td><td>[update_rules](#updaterulesv1)</td></tr></table> | Update monitoring rules. |
| <table><tr><td colspan='2'>__[QueryActionsV1](#queryactionsv1)__</td></tr><tr><td>PEP8</td><td>[query_actions](#queryactionsv1)</td></tr></table> | Query actions based on provided criteria. Use the IDs from this response to get the action entities on GET /entities/actions/v1. |
| <table><tr><td colspan='2'>__[QueryNotificationsV1](#querynotificationsv1)__</td></tr><tr><td>PEP8</td><td>[query_notifications](#querynotificationsv1)</td></tr></table> | Query notifications based on provided criteria. Use the IDs from this response to get the notification entities on GET /entities/notifications/v1 or GET /entities/notifications-detailed/v1. |
| <table><tr><td colspan='2'>__[QueryRulesV1](#queryrulesv1)__</td></tr><tr><td>PEP8</td><td>[query_rules](#queryrulesv1)</td></tr></table> | Query monitoring rules based on provided criteria. Use the IDs from this response to fetch the rules on /entities/rules/v1. |


### AggregateNotificationsV1
Get notification aggregates as specified via JSON in request body.

#### PEP8 method name
*aggregate_notifications*
#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.aggregate_notifications(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.AggregateNotificationsV1(body=BODY)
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

response = falcon.command("AggregateNotificationsV1", body=BODY)
print(response)
```

### PreviewRuleV1
Preview rules notification count and distribution. This will return aggregations on: channel, count, site.

#### PEP8 method name
*preview_rule*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.preview_rule(body=BODY, headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.PreviewRuleV1(body=BODY, headers=HEADERS)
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

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.command("PreviewRuleV1", body=BODY, headers=HEADERS)
print(response)
```

### GetActionsV1
Get actions based on their IDs. IDs can be retrieved using the GET /queries/actions/v1 endpoint.

#### PEP8 method name
*get_actions*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Action IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_actions(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetActionsV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetActionsV1", ids=id_list)
print(response)
```

### CreateActionsV1
Create actions for a monitoring rule. Accepts a list of actions that will be attached to the monitoring rule.

#### PEP8 method name
*create_actions*
#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.create_actions(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.CreateActionsV1(body=BODY)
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

response = falcon.command("CreateActionsV1", body=BODY)
print(response)
```

### DeleteActionV1
Delete an action from a monitoring rule based on the action ID.

#### PEP8 method name
*delete_action*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __id__ | query | _string_ | ID of the action. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.delete_action(id="string")
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.DeleteActionV1(id="string")
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

PARAMS = {
    "id": "string"
}

response = falcon.command("DeleteActionV1", parameters=PARAMS)
print(response)
```

### UpdateActionV1
Update an action for a monitoring rule.

#### PEP8 method name
*update_action*
#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_action(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateActionV1(body=BODY)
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

response = falcon.command("UpdateActionV1", body=BODY)
print(response)
```

### GetNotificationsDetailedTranslatedV1
Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match.This endpoint will return translated notification content. The only target language available is English. A single notification can be translated per request

#### PEP8 method name
*get_notifications_detailed_translated*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Notification IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notifications_detailed_translated(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetNotificationsDetailedTranslatedV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetNotificationsDetailedTranslatedV1", ids=id_list)
print(response)
```

### GetNotificationsDetailedV1
Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match.

#### PEP8 method name
*get_notifications_detailed*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Notification IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notifications_detailed(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetNotificationsDetailedV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetNotificationsDetailedV1", ids=id_list)
print(response)
```

### GetNotificationsTranslatedV1
Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. This endpoint will return translated notification content. The only target language available is English.

#### PEP8 method name
*get_notifications_translated*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Notification IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notifications_translated(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetNotificationsTranslatedV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetNotificationsTranslatedV1", ids=id_list)
print(response)
```

### GetNotificationsV1
Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint.

#### PEP8 method name
*get_notifications*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Notification IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notifications(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetNotificationsV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetNotificationsV1", ids=id_list)
print(response)
```

### DeleteNotificationsV1
Delete notifications based on IDs. Notifications cannot be recovered after they are deleted.

#### PEP8 method name
*delete_notifications*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __ids__ | query | array (_string_) | Notifications IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_notifications(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteNotificationsV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteNotificationsV1", ids=id_list)
print(response)
```

### UpdateNotificationsV1
Update notification status or assignee. Accepts bulk requests

#### PEP8 method name
*update_notifications*
#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.update_notifications(body=BODY)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

response = falcon.UpdateNotificationsV1(body=BODY)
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

response = falcon.command("UpdateNotificationsV1", body=BODY)
print(response)
```

### GetRulesV1
Get monitoring rules rules by provided IDs.

#### PEP8 method name
*get_rules*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of rules. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_rules(headers=HEADERS, ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetRulesV1(headers=HEADERS, ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("GetRulesV1", headers=HEADERS, ids=id_list)
print(response)
```

### CreateRulesV1
Create monitoring rules.

#### PEP8 method name
*create_rules*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.create_rules(body=BODY, headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.CreateRulesV1(body=BODY, headers=HEADERS)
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

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.command("CreateRulesV1", body=BODY, headers=HEADERS)
print(response)
```

### DeleteRulesV1
Delete monitoring rules.

#### PEP8 method name
*delete_rules*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| :white_check_mark: | __ids__ | query | array (_string_) | IDs of rules. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_rules(headers=HEADERS, ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteRulesV1(headers=HEADERS, ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy.api_complete import APIHarness

falcon = APIHarness(client_id="API_CLIENT_ID_HERE",
                    client_secret="API_CLIENT_SECRET_HERE"
                    )

HEADERS = {
    "X-CS-USERUUID": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("DeleteRulesV1", headers=HEADERS, ids=id_list)
print(response)
```

### UpdateRulesV1
Update monitoring rules.

#### PEP8 method name
*update_rules*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| :white_check_mark: | __body__ | body | _string_ 

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.update_rules(body=BODY, headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

BODY = {
    "Body Payload": "See body description above"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.UpdateRulesV1(body=BODY, headers=HEADERS)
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

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.command("UpdateRulesV1", body=BODY, headers=HEADERS)
print(response)
```

### QueryActionsV1
Query actions based on provided criteria. Use the IDs from this response to get the action entities on GET /entities/actions/v1.

#### PEP8 method name
*query_actions*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return IDs. |
| | __limit__ | query | _integer_ | Number of IDs to return. |
| | __sort__ | query | _string_ | Possible order by fields: created_timestamp, updated_timestamp. Ex: 'updated_timestamp|desc'. |
| | __filter__ | query | _string_ | FQL query to filter actions by. Possible filter properties are: [id cid user_uuid rule_id type frequency recipients status created_timestamp updated_timestamp] |
| | __q__ | query | _string_ | Free text search across all indexed fields |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_actions(offset="string",
                                limit=integer,
                                sort="string",
                                filter="string",
                                q="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryActionsV1(offset="string",
                                 limit=integer,
                                 sort="string",
                                 filter="string",
                                 q="string"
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
    "filter": "string",
    "q": "string"
}

response = falcon.command("QueryActionsV1", parameters=PARAMS)
print(response)
```

### QueryNotificationsV1
Query notifications based on provided criteria. Use the IDs from this response to get the notification entities on GET /entities/notifications/v1 or GET /entities/notifications-detailed/v1.

#### PEP8 method name
*query_notifications*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __offset__ | query | _integer_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Possible order by fields: created_date, updated_date. Ex: 'updated_date|desc'. |
| | __filter__ | query | _string_ | FQL query to filter notifications by. Possible filter properties are: [id cid user_uuid status rule_id rule_name rule_topic rule_priority item_type created_date updated_date] |
| | __q__ | query | _string_ | Free text search across all indexed fields. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.query_notifications(offset=integer,
                                      limit=integer,
                                      sort="string",
                                      filter="string",
                                      q="string"
                                      )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

response = falcon.QueryNotificationsV1(offset=integer,
                                       limit=integer,
                                       sort="string",
                                       filter="string",
                                       q="string"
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
    "offset": integer,
    "limit": integer,
    "sort": "string",
    "filter": "string",
    "q": "string"
}

response = falcon.command("QueryNotificationsV1", parameters=PARAMS)
print(response)
```

### QueryRulesV1
Query monitoring rules based on provided criteria. Use the IDs from this response to fetch the rules on /entities/rules/v1.

#### PEP8 method name
*query_rules*
#### Content-Type
- Produces: _application/json_

#### Parameters
| Required | Name  | Type  | Datatype | Description |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X_CS_USERUUID__ | header | _string_ | User UUID |
| | __offset__ | query | _string_ | Starting index of overall result set from which to return ids. |
| | __limit__ | query | _integer_ | Number of ids to return. |
| | __sort__ | query | _string_ | Possible order by fields: created_timestamp, last_updated_timestamp. Ex: 'last_updated_timestamp|desc'. |
| | __filter__ | query | _string_ | FQL query to filter rules by. Possible filter properties are: [id cid user_uuid topic priority permissions filter status created_timestamp last_updated_timestamp] |
| | __q__ | query | _string_ | Free text search across all indexed fields. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.query_rules(offset="string",
                              limit=integer,
                              sort="string",
                              filter="string",
                              q="string"
                              , headers=HEADERS)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy.recon import Recon

falcon = Recon(client_id="API_CLIENT_ID_HERE",
               client_secret="API_CLIENT_SECRET_HERE"
               )

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.QueryRulesV1(offset="string",
                               limit=integer,
                               sort="string",
                               filter="string",
                               q="string"
                               , headers=HEADERS)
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
    "filter": "string",
    "q": "string"
}

HEADERS = {
    "X-CS-USERUUID": "string"
}

response = falcon.command("QueryRulesV1", parameters=PARAMS, headers=HEADERS)
print(response)
```

