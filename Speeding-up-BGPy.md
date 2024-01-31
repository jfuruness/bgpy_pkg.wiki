[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Speeding Up BGPy

In BGPy, we use announcements that are maximally compatible with all policies. This leads to some drawbacks, as copying of announcements is the main bottleneck for the runtime with BGPy. If you aren't using all of the policies, you can omit a lot of the attributes for an announcement, making it quite a bit smaller. Below is an example of this.



[Conclusion and Future Work](https://github.com/jfuruness/bgpy/wiki/Conclusion-And-Future-Work)