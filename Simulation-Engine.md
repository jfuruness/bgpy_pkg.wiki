[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### SimulationEngine

A SimulationEngine in BGPy takes as input an AS graph as an attribute, and controls the propagation of announcements. You can see the Base class for this [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/simulation_engines/base_simulation_engine.py). There are two main functions that must be defined, the setup and run functions. You can see the default implementation of the SimulationEngine [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/simulation_engines/simulation_engine.py).

##### setup

##### set_as_classes

##### seed_announcements

##### run
[Next: Scenario](https://github.com/jfuruness/bgpy/wiki/Scenario) 