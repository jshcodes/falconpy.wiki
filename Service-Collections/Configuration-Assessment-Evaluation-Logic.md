![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Configuration Assessment Evaluation Logic service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg) 
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) 
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.4.2-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[getEvaluationLogicMixin0](#getevaluationlogicmixin0)__</td></tr><tr><td>PEP8</td><td>[get_evaluation_logic](#getevaluationlogicmixin0)</td></tr></table> | Get details on evaluation logic items by providing one or more finding IDs. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.

### getEvaluationLogicMixin0
Get details on evaluation logic items by providing one or more finding IDs.

#### PEP8 method name
*get_evaluation_logic*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/configuration-assessment/entities/evaluation-logic/v1`|

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more evaluation logic finding IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ConfigurationAssessmentEvaluationLogic

# Do not hardcode API credentials!
falcon = ConfigurationAssessmentEvaluationLogic(client_id=CLIENT_ID,
                                                client_secret=CLIENT_SECRET
                                                )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_evaluation_logic(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ConfigurationAssessmentEvaluationLogic

# Do not hardcode API credentials!
falcon = ConfigurationAssessmentEvaluationLogic(client_id=CLIENT_ID,
                                                client_secret=CLIENT_SECRET
                                                )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getEvaluationLogicMixin0(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getEvaluationLogicMixin0", ids=id_list)

print(response)
```

