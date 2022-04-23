![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)
# Installation, Upgrades & Removal
![PyPI - Status](https://img.shields.io/pypi/status/crowdstrike-falconpy)
![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy) 
![PyPI - Downloads](https://img.shields.io/pypi/dm/crowdstrike-falconpy)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) ![Page Updated](https://img.shields.io/badge/Page_Updated-1.0.9-19F?logo=gitbook&logoColor=white)

FalconPy leverages the Python Package Index for distribution, making installation and maintenance easy. There are two packages for FalconPy, the production package `crowdstrike-falconpy` (also referred to as the 'stable release'), and the development package `crowdstrike-falconpy-dev`.

- [Production Package (`crowdstrike-falconpy`)](#production-package)
- [Development Package (`crowdstrike-falconpy-dev`)](#development-package)

## Production Package
For most developer scenarios, the production package will be the preferred solution.

- [Stable release](#installing-the-stable-release)
- [Stable release upgrades](#upgrading)
- [Bleeding Edge release](#installing-the-bleeding-edge-release)
- [Bleeding Edge upgrades](#upgrading-to-the-bleeding-edge-release)
- [Uninstallation](#uninstalling-and-removing-the-package)

### Installing the stable release
Stable releases of FalconPy are available on the Python Package Index and are the default installation option:

```shell
python3 -m pip install crowdstrike-falconpy
```

You may also call `pip3` directly to perform an installation:

```shell
pip3 install crowdstrike-falconpy
```

### Upgrading
Upgrading the package to the latest stable release follows a similar pattern:

```shell
python3 -m pip install crowdstrike-falconpy --upgrade
```

or:

```shell
pip3 install crowdstrike-falconpy --upgrade
```


### Installing the Bleeding Edge release
The Bleeding Edge release is the latest release of the production package after new changes but prior to the release of
this package to the production index. The period of time between the Bleeding Edge release and the production release is
referred to as [soak time](https://github.com/CrowdStrike/falconpy/blob/main/docs/PACKAGING.md#process-overview) and 
typically lasts for a few days to a week. If you'd like to try the Bleeding Edge version of the stable release, you will 
need to use the _PyPI test index_:

```shell
python3 -m pip install -i https://test.pypi.org/simple crowdstrike-falconpy
```

or:

```shell
pip3 install -i https://test.pypi.org/simple crowdstrike-falconpy
```

### Upgrading to the Bleeding Edge release
To upgrade to the Bleeding Edge version you can use the following command:

```shell
python3 -m pip install -i https://test.pypi.org/simple crowdstrike-falconpy --upgrade
```

or:

```shell
pip3 install -i https://test.pypi.org/simple crowdstrike-falconpy --upgrade
```

### Uninstalling and removing the package
To uninstall and remove the FalconPy package entirely:

```shell
python3 -m pip uninstall crowdstrike-falconpy
```

or:

```shell
pip3 uninstall crowdstrike-falconpy
```

> Please note: This will uninstall whichever version of FalconPy you have installed, bleeding edge or stable.

---

## Development package
The FalconPy development package (crowdstrike-falconpy-dev) is released from the `dev` branch as part of the [code review](https://github.com/CrowdStrike/falconpy/blob/main/CONTRIBUTING.md#code-quality-and-style-linting) and [testing](https://github.com/CrowdStrike/falconpy/blob/main/CONTRIBUTING.md#unit-testing-and-code-coverage) process. New library functionality and changes will be released to the development package prior to the production package and are available for pre-release testing.

- [Development release](#installing-the-development-release)
- [Development release upgrades](#upgrading-to-the-most-recent-development-release)
- [Uninstallation](#uninstalling-and-removing-the-development-package)

### Installing the development release

```shell
python3 -m pip install crowdstrike-falconpy-dev
```

You may also call `pip3` directly to perform an installation:

```shell
pip3 install crowdstrike-falconpy-dev
```

### Upgrading to the most recent development release
You can upgrade to the latest release by installing updates via the Python Package Index.

```shell
python3 -m pip install crowdstrike-falconpy-dev --upgrade
```

or

```shell
pip3 install crowdstrike-falconpy-dev --upgrade
```

### Uninstalling and removing the development package
To uninstall and remove the FalconPy development package entirely:

```shell
python3 -m pip uninstall crowdstrike-falconpy-dev
```

or:

```shell
pip3 uninstall crowdstrike-falconpy-dev
```

