![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Showing a wait indicator
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.3-19F?logo=gitbook&logoColor=white)

This helper provides developers with a simple class for adding a wait indicator to terminal output for long running code.

> The _Indicator_ class was first introduced in FalconPy v1.5.1.

+ [Indicator types](#indicator-types)
+ [Properties](#properties)
+ [Adding a wait indicator](#adding-a-wait-indicator)

### Indicator types

| Indicator | Example |
| :-- | :-- |
| __clock__ | <img src="https://raw.githubusercontent.com/wiki/CrowdStrike/falconpy/image/clock.gif" height=25> |
| __cylon__ | <img src="https://raw.githubusercontent.com/wiki/CrowdStrike/falconpy/image/cylon.gif" width=100> |
| __kitt__ | <img src="https://raw.githubusercontent.com/wiki/CrowdStrike/falconpy/image/kitt.gif" width=100> |
| __thinking__ | <img src="https://raw.githubusercontent.com/wiki/CrowdStrike/falconpy/image/thinking.gif" height=25> |
| __moon__ | <img src="https://raw.githubusercontent.com/wiki/CrowdStrike/falconpy/image/moon.gif" height=25> |

### Properties
This class provides the following properties.

| Property | Returns | Data Type | Mutable |
| :-- | :-- | :-- | :-- |
| __indicator__ | Current indicator as a list | List of strings | __No__ |
| __position__ | Current position within the indicator list | Integer | __Yes__ |


### Adding a wait indicator

The default indicator is __moon__. This can be changed by providing the `style` keyword argument to the Indicator class when you create an instance of the class.

#### Code example

This example will show the default indicator, __moon__.

```python
from time import sleep
from falconpy import Indicator

wait = Indicator()
for x in range(0, 30):
    print(f" {wait}", end="\r")
    sleep(.25)
```

This example will show the __clock__ indicator.

```python
from time import sleep
from falconpy import Indicator

wait = Indicator(style="clock")
for x in range(0, 30):
    print(f" {wait}", end="\r")
    sleep(.25)
```

An example of this functionality in use can also be found in the [source code](https://github.com/CrowdStrike/falconpy/blob/main/samples/ngsiem/what_the_hec.py#L252) of the HTTP Event Collector sample, "[What the HEC?](https://github.com/CrowdStrike/falconpy/tree/main/samples/ngsiem#what-the-hec)".


