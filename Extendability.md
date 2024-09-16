[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Extendability

I didn't want to continuously reiterate how extendable BGPy is throughout all of these examples, so I figured I would just have a dedicated section here. Every single function, every single class that we have gone over is highly extendable. Almost every class is easily subclass, with most of the functionality being reusable without ever having to touch the source code.

The one exception to this is the GraphDataAggregator. While it is extendable, we found it not to be feasible to accommodate all potential metrics. It's definitely easiest to just use the defaults. If you wish to spin your own, you can write your own GraphDataAggregator class and pass it in as a parameter, or just essentially create your own simulator framework. The simulator framework is after all, just a wrapper around the engine to set up trials, collect metrics, and graph results.

This is the power of BGPy that separates it from the other BGP simulators. Not only is it extremely well tested due to the plethora of system tests, but if users want to simulate a routing policy or a new attack- they will __ only __ need to code the new routing policy and/or attack. All of the rest of the classes from BGPy are resuable! For most other BGP simulators that I've seen, you'd need to fork their repo and modify the source code to be able to do pretty much anything.

Indeed, this covers almost all use cases that our team at UConn has come across, and a few others that have published works using this tool. Take a look for example at the ROV++ use case, now supported within this repository. To get results for ROV++, only the ROV++ routed policies needed to be implemented. Everything else was reusable from BGPy. This is an old version of the ROV++ repository (it has now been moved into BGPy and is currently supported) [ROV++](https://github.com/jfuruness/rovpp/tree/master).

[Speedups](https://github.com/jfuruness/bgpy/wiki/Speedups)