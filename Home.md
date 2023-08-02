[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/release/python-3100/)
![Tests](https://github.com/jfuruness/bgpy/actions/workflows/tests.yml/badge.svg)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# bgpy

# NOTE: These docs are in the process of being updated and will be completed August 3rd

This documentation is meant to serve as an implementation guide for using and extending BGPy. Rather than copying all of the information here, see an in depth overview of BGPy in (insert link here once published). Additionally, unlike the paper, which takes a top down approach, this documentation takes a bottom up approach, from the simulation engine, to the framework, to the test suite.

The [Simulation Engine](https://github.com/jfuruness/bgpy/wiki/Simulation-Engine) at a high level can simulate BGP on the AS topology. It is flexible enough that a user can define their own routing policies for any given AS, and has built in functionality to be able to use real world ROV data in the simulations.

The [Simulation Framework](https://github.com/jfuruness/bgpy/wiki/Simulation-Framework) is a wrapper around the Simulation Engine. The Simulation Framework contains the ability to run various attack defense scenarios. It also contains default metrics that are used for analysis, enabling the user to easily compare different defensive and attacker strategies.

BGPy also contains a [System Test Suite](https://github.com/jfuruness/bgpy/wiki/System-Test-Suite). This test suite allows users to run various attack defense scenarios on small topologies, ensure that they are functioning properly, and generates diagrams for easy viewing of these results.

* Code Extensions
    * [Simulation Engine](https://github.com/jfuruness/bgpy/wiki/Simulation-Engine)
    * [Simulation Framework](https://github.com/jfuruness/bgpy/wiki/Simulation-Framework)
    * [System Test Suite](https://github.com/jfuruness/bgpy/wiki/System-Test-Suite)
    * Usage Examples
* [Installation](https://github.com/jfuruness/bgpy/wiki/Installation)
* [Testing](https://github.com/jfuruness/bgpy/wiki/Testing)
* [Development/Contributing](https://github.com/jfuruness/bgpy/wiki/Development-Contributing)
* [History](https://github.com/jfuruness/bgpy/wiki/History)
* [Credits](https://github.com/jfuruness/bgpy/wiki/Credits)
* [License](https://github.com/jfuruness/bgpy/blob/master/LICENSE)
* [Todo and Possible Future Improvements](https://github.com/jfuruness/bgpy/wiki/TODO-and-Possible-Future-Improvements)
* [FAQ](https://github.com/jfuruness/bgpy/wiki/FAQ)