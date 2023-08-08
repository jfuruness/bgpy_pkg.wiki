[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/release/python-3100/)
![Tests](https://github.com/jfuruness/bgpy/actions/workflows/tests.yml/badge.svg)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Checked with mypy](https://img.shields.io/badge/mypy-checked-2A6DBA.svg)](http://mypy-lang.org/)
[![PyPI Version](https://img.shields.io/pypi/v/hy.svg)](https://pypi.python.org/pypi/hy)

# bgpy

This documentation is meant to serve as an implementation guide for using and extending BGPy. Rather than copying all of the information here, see an in depth overview of BGPy in (insert link here once published). Additionally, unlike the paper, which takes a top down approach, this documentation takes a bottom up approach, from the simulation engine, to the framework, to the test suite.

The Simulation Engine at a high level can simulate BGP on the AS topology. It is flexible enough that a user can define their own routing policies for any given AS, and has built in functionality to be able to use real world ROV data in the simulations.

The Simulation Framework is a wrapper around the Simulation Engine. The Simulation Framework contains the ability to run various attack defense scenarios. It also contains default metrics that are used for analysis, enabling the user to easily compare different defensive and attacker strategies.

BGPy also contains a System Test Suite. This test suite allows users to run various attack defense scenarios on small topologies, ensure that they are functioning properly, and generates diagrams for easy viewing of these results.

* [Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)
* [Installation](https://github.com/jfuruness/bgpy/wiki/Installation)
* [Testing](https://github.com/jfuruness/bgpy/wiki/Testing)
* [Development/Contributing](https://github.com/jfuruness/bgpy/wiki/Development-Contributing)
* [History](https://github.com/jfuruness/bgpy/wiki/History)
* [Credits](https://github.com/jfuruness/bgpy/wiki/Credits)
* [License](https://github.com/jfuruness/bgpy/blob/master/LICENSE)
* [Todo and Possible Future Improvements](https://github.com/jfuruness/bgpy/wiki/TODO-and-Possible-Future-Improvements)
* [FAQ](https://github.com/jfuruness/bgpy/wiki/FAQ)