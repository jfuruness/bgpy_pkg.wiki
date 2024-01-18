[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### BGPSimplePolicy

To start with, we'll go over the BGPSimplePolicy. Almost all routing policies inherit from [this](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/bgp_simple_policy.py) class.

This policy (and most policies) have a few data structures.

The first is a weak reference to the AS class that contains it, which can be useful for information regarding the AS information (like the ASN). For some policies, the AS information is necessary for the defenses against attacks.

The second is the localRIB at the AS. The LocalRIB class stores the best announcement (i.e. the path) to each prefix. It is a subclass of [AnnContainer](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/ann_containers/ann_container.py) along with the other announcement containers, and can be seen [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/ann_containers/local_rib.py).

The third main data structure is the recv_queue, which can be seen [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/ann_containers/recv_queue.py). This is how the AS stores the announcements it is receiving from a particular relationship. After storing all of the announcements for a particular relationship, the AS will then process these announcements, and add the best ones (potentially) to their localRIB.

Beyond the data structures, BGP's import and export policies are split up into three main files:
* [propagate_funcs.py](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/propagate_funcs.py)
* [process_incoming_funcs.py](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/process_incoming_funcs.py)
* [gao_rexford.py](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/gao_rexford.py)

The propagation functions are in line with business economic incentives. In other words, announcements that have been received from peers or providers are only sent to customers, and customer announcements are sent to every relationship. Every time an announcement is propagated, it first attempts to propagate it using the [_policy_propagate function](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/propagate_funcs.py#L85), a hook for policies to define their own export policy based on specific conditions. If the hook does nothing, then it falls back on the [_process_outgoing_ann](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/propagate_funcs.py#L85) function, which by default just calls the neighbor's receive_ann function.

The process incoming anns functions are a bit tricker. The main function here is the [process_incoming_anns](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/process_incoming_funcs.py#L19) function. This function does the following:

1. For each announcement in the recv_queue
2. Check if the announcement is valid using [_valid_ann](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_engine/policies/bgp/bgp_simple_policy/process_incoming_funcs.py#L57), which is by default just checking if the ASN is in the AS Path to prevent loops (for but policies like ROV, it also checks if the announcement is invalid by ROA)
3. Compare this announcement to the current best announcement in the local RIB using GaoRexford (to follow)
4. If the new announcement is better, add it to the local RIB

The gao rexford functions define valley free routing behavior. Normally in a graph if you want to go from one node to another, you want to find the shortest path. However, in BGP, you want to find the path that makes you the most money. This algorithm is Gao Rexford. It's quite simple:

1. Prefer announcements from customers (paying) over peers (free) over providers (costs money)
2. Prefer announcements with the shorter AS path
3. Tiebreak by lowest ASN

It's important to note that in normal BGP in the real world, tiebreaking strategies can be quite different, but since ground truth data for these tiebreaking strategies is scarce, we default to just tiebreaking by the lowest ASN.

[Next: BGPPolicy](https://github.com/jfuruness/bgpy/wiki/BGPPolicy) 