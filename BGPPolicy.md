[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### BGPPolicy

BGPPolicy, located [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_policy/bgp_policy.py), is the more complicated version of BGPSimplePolicy that we just discussed. Most simulations require only 1 round of propagation, since the AS graph converges after only 1 round of propagation. Typically a victim announces a prefix, an attacker attacks the prefix, and metrics are used to determine how successful the attacker is.

However, some simulations require more in depth, complex attacks and require multiple rounds of propagation. Multiple rounds of propagation are required whenever the AS Graph does not converge after a single round of propagation. This mainly occurs for attacks such as route leaks (which break valley free/gao rexford routing), or attacks where the attacker only makes their move after the victim's prefix has propagated to the entire internet. Usually for these attacks, 2 rounds of propagation are required.

NOTE: if this doesn't pertain to you, just skip to the next section!

Additionally, since the graph has not convereged, some ASes may want to __ withdraw __ their previous announcements from earlier propagation rounds. To do this, withdrawals are implemented, and more data structures, such as the RIBsIn, RIBsOut, are also implemented.

Honestly, adding these data structures drastically increases the complexity of this class. If you're not familiar with a RIBsIn and RIBout, or what a withdrawal is, I won't describe it here, because those are also fairly complex topics and just require a background in BGP. Don't fret though - most of the time, your custom routing policy will never touch this code, and can simply override basic hook functions used such as _valid_ann.

You can see examples of this class in the BGPSec, BGP-iSec, and ASPA policies. These policies defend against route leaks, so they must use two rounds of propagation since the route leaks do not follow valley free rules, requiring two rounds of propagation to achieve convergence.

It's also important to note that adding these extra data structures and accommodating the extra logic of withdrawals drastically increases the runtime of the simulator. If you can frame your problem in a way that only requires one round of propagation, and can use the BGPSimplePolicy class instead, that will make your life a lot simpler.

[Next: Simulation Framework](https://github.com/jfuruness/bgpy/wiki/Simulation-Framework) 