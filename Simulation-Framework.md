[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation Framework

The Simulation Framework makes the graphs on the previous tutorial section possible.
The Simulation Framework contains the simulation class, which controls all overarching aspects of the simulation. This includes the number of trials, the percent adoptions (the X axis on the graph on the previous tutorial section), the number of rounds of propagation, etc.
Scenario classes are also included, which control the attacker strategy and the defensive routing policy.
There are also classes that control the metrics that output the graphs on the previous tutorial section.

![Image](https://drive.google.com/uc?export=view&id=1Ps_7WHglTGLGPehq4Gnh-m45g34TOtkf)

Above is an image of the Simulation Framework and how it interacts with the Simulation Engine, which can simulate BGP (we will discuss the Simulation Engine later).

### How the Simulation Framework Works