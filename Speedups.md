[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Speedups

Because BGPy was written in Python, and mainly built for development instead of speed, it can be slow for certain simulations. However, there are a few things that can be done to speed this up.

First and foremost, make sure that you are running with pypy3 -O (to turn the asserts off).

Whenever possible, run with the BGPSimplePolicy subclasses, NOT BGPPolicy (much slower). Generally, if a class has the word Simple in it, it's much faster.

Make sure you are running with parse_cpus=cpu_count() (you can import this from multiprocessing).

The final thing that can be modified is the Announcement class itself. Currently the Announcement class supports a plethora of policies. Copying this announcement class around the ASGraph is costly and a bottleneck for BGPy. We can actually make a much smaller version of the announcement if we don't need specific attributes for specific policies.

You can see an example of this [here](https://github.com/jfuruness/bgpy_pkg/tree/master/scripts/tutorial/speedup). Just by using a smaller announcement class, we have a 1.5x faster simulation runtime.

We've also implemented BGPy in C++ with Python bindings as well, but that work is still in progress. For normal simulations it only resulted in about a 5X speedup, so unfortunately it's not the catch-all we were hoping for.

[Conclusion and Future Work](https://github.com/jfuruness/bgpy/wiki/Conclusion-And-Future-Work))