# bgpy

This package contains multiple parts with various functionalities. From a very high level, they are:

The Simulation Engine at a high level can simulate BGP on the AS topology. It is flexible enough that a user can define their own routing policies for any given AS, and has built in functionality to be able to use real world ROV data in the simulations.

The Simulation Framework is a wrapper around the Simulation Engine. The Simulation Framework contains the ability to run various attack defense scenarios. It also contains default metrics that are used for analysis, enabling the user to easily compare different defensive and attacker strategies.

BGPy also contains a System Test Framework. This framework allows users to run various attack defense scenarios on small topologies, ensure that they are functioning properly, and generates diagrams for easy viewing of these results.

This documentation is meant to serve as an implementation guide for using and extending BGPy. Rather than copying all of the information here, see an in depth overview of BGPy in (insert link here once published). Additionally, unlike the paper, which takes a top down approach, this documentation takes a bottom up approach, from the simulation engine, to the framework, to the test suite.

* Code Extensions
    * [Simulation Engine](https://github.com/jfuruness/lib_ddos_simulator/wiki/Simulation-Setup)
    * [Simulation Framework](https://github.com/jfuruness/lib_ddos_simulator/wiki/Combination-Grapher)
    * [System Test Suite](https://github.com/jfuruness/lib_ddos_simulator/wiki/Animater)
* [Installation](https://github.com/jfuruness/lib_ddos_simulator/wiki/Installation)
* [Testing](https://github.com/jfuruness/lib_ddos_simulator/wiki/Testing)
* [Development/Contributing](https://github.com/jfuruness/lib_ddos_simulator/wiki/Development-Contributing)
* [History](https://github.com/jfuruness/lib_ddos_simulator/wiki/History)
* [Credits](https://github.com/jfuruness/lib_ddos_simulator/wiki/Credits)
* [License](https://github.com/jfuruness/lib_ddos_simulator/blob/master/LICENSE)
* [Todo and Possible Future Improvements](https://wkkbgp.atlassian.net/jira/software/projects/PYTHON/boards/15?label=DDOS)
* [FAQ](https://github.com/jfuruness/lib_ddos_simulator/wiki/FAQ)