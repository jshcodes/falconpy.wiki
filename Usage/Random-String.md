![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Randomly generating a string
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.4-19F?logo=gitbook&logoColor=white)

This helper provides developers with a simple function to randomly generate a string of letters, numbers, or characters.

> The _random_string_ function was first introduced in FalconPy v1.5.1.

+ [Result examples](#result-examples)
+ [Keyword arguments](#keyword-arguments)
+ [Generating a random string](#generating-a-random-string)

### Result example
Results are returned as a string, regardless of keyword arguments supplied. 

```shell
lqp7iGsob0
```

### Keyword arguments
This function supports four keyword arguments.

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