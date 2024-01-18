[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation

Next is the simulation object. This controls all aspects of the simulation, such as the number of trials, CPUs, etc. The default implementation can be seen [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_framework/simulation.py).

When the Simulation class runs, it first generates the ASGraph object. Then for each percent adoption, and for each ScenarioConfig, we set up the engine according to the Scenario defined within the ScenarioConfig. Then we run the engine. Then we collect the engine data using the ASGraphAnalyzer classes and the MetricTracker classes. And then we graph the results using the GraphFactory class. Later in this tutorial we'll show code for how to build one of these simulations yourself.

[Next: Simulation Framework](https://github.com/jfuruness/bgpy/wiki/Simulation-Framework) 