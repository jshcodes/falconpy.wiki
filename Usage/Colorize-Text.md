![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Colorize text output
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.4-19F?logo=gitbook&logoColor=white)

This helper provides developers with a simple class that can be leveraged to add color to terminal text output by providing standard ANSI escape sequences as attributes.

> The _Color_ class was first introduced in FalconPy v1.5.1.

+ [Supported colors](#supported-colors)
+ [Attributes](#attributes)
+ [Adding color to text output](#adding-color-to-text-output)

### Supported colors
This function provides support for the following ANSI colors.

![Text Color List](https://raw.githubusercontent.com/wiki/jshcodes/falconpy/image/text-output-colors.png)

Support for __BOLD__ and <u>UNDERLINE</u> is also provided.

### Attributes
This class provides the following attributes.

| Attribute | Returns |
| :-- | :-- |
| __PURPLE__ | `\033[95m` |
| __CYAN__ | `\033[96m` |
| __DARKCYAN__ | `\033[36m` |
| __MAGENTA__ | `\033[35m` |
| __BLUE__ | `\033[34m` |
| __LIGHTBLUE__ | `\033[94m` |
| __GREEN__ | `\033[32m` |
| __LIGHTGREEN__ | `\033[92m` |
| __LIGHTYELLOW__ | `\033[93m` |
| __YELLOW__ | `\033[33m` |
| __RED__ | `\033[31m` |
| __LIGHTRED__ | `\033[91m` |
| __BOLD__ | `\033[1m` |
| __UNDERLINE__ | `\033[4m` |
| __END__ | `\033[0m` |

> __END__ is used to close the colorized text block and should be used with all other attributes to prevent bleed.

### Adding color to text output

Class attributes are returned as strings, meaning they can be interpolated directly into strings intended for terminal output.

#### Code example

```python
from falconpy import Color
result = f"This string contains {Color.RED}red {Color.BOLD}bold{Color.END} text"
print(result)
```

#### Output example

![Red Bold text example](https://raw.githubusercontent.com/wiki/jshcodes/falconpy/image/red-bold-text-example.png)

