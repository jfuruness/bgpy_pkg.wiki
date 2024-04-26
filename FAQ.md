[Home](https://github.com/jfuruness/bgpy/wiki)

#### Q: Why don't you store customer cones and provider cones as an attribute in the AS class?

A: I tried this. Unfortunately, while timing tests were basically unchanged, the RAM usage literally doubled to around 2GB/core. Too much for most machines and VMs. Just not worth it unfortunately, had to scrap it. Going to have to just calculate them on the fly.

#### Q: Why use weak references for the AS relationships instead of using dunder del to simply remove the references upon deletion?

dunder del can't be relied upon to be called when garbage collecting in all python interpreters. This may work in Python, but for PyPy, there is no guarantee that objects will be garbage collected the same way or that dunder del will be called at all. At least, that's my interpretation of what the Fluent Python book says.

#### Q: Why not, as an optimization, just include the results of the policies in the Announcement like you do with the ROA information?

A: There are various places we could do this. If the attacker controls the seeding of announcements, they could in theory just set a boolean value on an announcement, like for pathend. This would certainly be much faster than using an algorithm to determine announcement validity. 

However, the problem is that then the user must essentially run the algorithm in their head when they are creating the announcements for the hijack, which is not great. Additionally, then we must modify all of our existing hijacks to include this new information that otherwise would not be included anywhere (if the policy did the algorithm internally).

With ROAs, this is a bit of an exception, because we are not actually adding whether or not an announcement is valid or invalid by ROA - we are putting the same information that would need to be included for a ROA just on the Announcement class instead, so there's no additional burden to the user. The actual validity of the ROA is calculated using an algorithm internal to the announcement class.

That being said - if you'd like to do this for your specific simulation, go for it! That's the approach some papers have taken, such as BGP-iSec (see sections and use cases). It's an easy way to get results quickly, we just can't support it in BGPy since then it would need to work in all cases, rather than for a specific simulation in a paper.

#### Q: Why no Rust bindings?

A: I actually attempted this. Unfortunately, it does not play well with pypy, and was 3x slower. There's open issues about it on the PyO3 threads where the maintainer says that PyPy is more optimized and is the gold standard in that regard. I also tried just doing Rust with no python, but due to all the cyclical, circular, mutable, references, Rust's type system enforced a lot of safety checks that made the code slower than pypy once again. Since these things are inherently circular and unsafe, we decided to use C++ which has all the performance benefits, and is frankly to me at least much easier for development. Also more members of our team know C++ than Rust, same with the rest of the world.

#### Q: When I run multiple Simulation classes, one after the other, the memory gets larger after each run. Why is that?

A: We've noticed on machines with a large amount of cores, I'm talking >100 CPUs, when running with over 1000 trials with 8 percent adoptions and 4+ AS classes, that there does appear to be some memory leakage going on. I've done my best to debug these problems. I've found that matplotlib doesn't close graphs properly (https://matplotlib.org/stable/users/prev_whats_new/whats_new_3.6.0.html#garbage-collection-is-no-longer-run-on-figure-close), but that didn't solve the issue. I basically tracked the large memory usage down to the MetricTracker class that is used to aggregate results from all of the trials. The Python memory management system works based on reference counting, so every time an object is referenced, Python will add 1 to the reference count. When the reference count equals zero, the memory is automatically freed. However, for cyclical references (and I guess some must exist within the MetricTracker class), the garbage collector must detect this cycle and free this object. It appears that sometimes this detection fails. I've implemented __del__ methods and attempted to manually run garbage collection, which seemed to fix the issue - but only in Python. For PyPy, which is what most people use to run this, they have a different garbage collection and memory management system. Manual garbage collection in PyPy is different, and no matter how I try, the MetricTracker instance is not garbage collected or removed from memory. This means that after the first Simulation, if you're running tons of trials, the MetricTracker class might be 1-3 gigabytes. Then, for the next simulation, each process will end up with 1-3 gigabytes worth of memory already consumed. Since this works __ completely fine __ in Python, it's possible that this is some bug in PyPy, or I'm just failing to understand something about their garbage collector (not that there's much documentation on it). For now, I've removed all the manual memory management which didn't fix the issue and only complicate the code, and if you want to make multiple simulations run one after the other, just spawn a subprocess for each one. In the long run, this will be fixed by Rust bindings, and I've spent countless hours debugging this on a server that is expensive to run, with release 1.17.0 -> 1.17.25 debugging this ridiculous edge case that should have just been taken care of automatically by the language.

#### Q: Why don't you ouput CSVs for each trial and then aggregate all the information later?

A: This is because we would be outputting a ton of data into CSVs (30+ gigabytes for the RPV++ configuration for example) and this would be way too slow for Python.
Instead, we average the trials as we go, keeping it in RAM, and only writing the aggregate data onto disk at the end.



#### Q: Why was the Caida Collector moved into this repo:

A: We ended up moving the caida collector into this repo for a few reasons.
There is less dependency madness. If you are installing for development, pypy will overwrite your local install of the caida collector witht he caida collector within git.
This will allow for much better typing
Previously this was separate because it was used in many other places, however, now it is only used within this simulator
This is really coupled with the simulator now, since the base of the caida collector serves as the base for the simulator itself
We will be able to dynamically make the subgraphs part of the caida collector, with an enum that someone can inherit and use, veasy easily if it's part of the simulator.
We still really need to do a better job of integrating this into BGPy but it's fine for now.

#### Q: Why were __slots__ removed?

A: __slots__ was initially used for a speedup, however this caused problems with extendability because we are swapping out the __class__ attribute for ASes that may have routing policies that require the use of new instance attributes. This is specifically noted as a use case against __slots__ in the documentation. Also, when we ran the testing with pypy to determine the time difference, it was less than 1 second with everything having slots or nothing have slots for 100 trials. In other words, the difference was negligable, so for easier development, __slots__ were removed from everything other than the announcements. Additionally, a lot of the benefit of these is likely negated by using the YamlAble base class, which, afaik, doesn't use slots.



#### Q: Why was pytest-cov removed from the defaults:

A: pytest-cov brings the testing time up to 10 minutes (when normally it is less than 30 seconds). This does not play well with pypy, and also does not work with multiprocessing after their 4.0.0 release, so thus it is no longer a default. Developers can add it as they wish, just be aware it is quite slow.
