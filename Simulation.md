[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation

Next is the simulation object. This controls all aspects of the simulation, such as the number of trials, CPUs, etc. The default implementation can be seen [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_framework/simulation.py).

When the Simulation class runs, it first generates the ASGraph object. Then for each percent adoption, and for each ScenarioConfig, we set up the engine according to the Scenario defined within the ScenarioConfig. Then we run the engine. Then we collect the engine data using the ASGraphAnalyzer classes and the MetricTracker classes. And then we graph the results using the GraphFactory class. Later in this tutorial we'll show code for how to build one of these simulations yourself.

One thing to note here, as can be seen on the [default implementation](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_framework/simulation.py), in the as_graph_constructor_kwargs, there are a few switches for storing customer and provider cones. These are off by default since they drastically increase the RAM used in the simulations. However - certain policies, such as BGP-iSec, actually need store_provider_cone_asns to be turned on. And for your specific simulations, they are sometimes useful. When these flags are turned on, the resulting cones are stored in the AS class, under customer_cone_asns, customer_cone_size, provider_cone_asns, and provider_cone_size.

[Next: Simulation Framework](https://github.com/jfuruness/bgpy/wiki/Simulation-Framework) 