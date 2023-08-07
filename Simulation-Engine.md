[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation Engine

The AS and Announcement classes are utilitized in the simulation engine.
The simulation engine abstracts away packet level and intra domain routing details to perform BGP simulations by propagating announcements across the entire AS topology.

![Image](https://drive.google.com/uc?export=view&id=1Ps_7WHglTGLGPehq4Gnh-m45g34TOtkf)


We abstract away this low level data again because:
* We don’t have good ground truth data for things like iBGP, MED, etc
* We want to run efficiently on normal hardware and still be able to write in a high level language such as Python
* Prior works have done this as well
* The higher level details are what interest us

The engine takes as input:
* as topology, which we get from CAIDA
* Optional real world ROV data
* Announcements from the simulation framework
* The ASes that are adopting from the simulation framework

After propagation, the engine has the local RIB at each AS, in other words the best announcements for each prefix at each AS, that can be analyzed to determine which ASes fell for a given attack, which ASes were disconnected, or which ASes successfully reached the victim.

For ground truth, we use the CAIDA serial-2 dataset for the AS topology, and a few data sources for ROV AS information:
* rov.rpki.net
* isbgpsafeyet.com
* (Paper) Revisiting RPKI Route Origin Validation on the Data Plane


For propagating announcements throughout the AS topology, we first insert the announcements at the victim(s) and attacker(s).
These announcements are then propagated throughout the AS topology

1. First announcements are propagated from customers to providers
2. Then from peers to peers
3. Then from providers to customers.

This allows us to converge in O(E) time in a single round of propagation, allowing us to remain efficient enough to both write this all in a high level language such as Python and be efficient enough to run on a basic laptop.

Of course, you can propagate for multiple rounds, this is simply a parameter to the simulator class, and indeed some of our projects use this feature to do things like propagate route leaks (which require two rounds of propagation since they violate the valley free routing rules and principles).

[Conclusion and Future Work](https://github.com/jfuruness/bgpy/wiki/Conclusion-And-Future-Work)