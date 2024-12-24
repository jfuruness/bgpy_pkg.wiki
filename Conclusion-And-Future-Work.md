[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Conclusion

This concludes our tutorial. Don't forget, after installing BGPy, you can now run the examples we've been discussing by running the simulation.py file located [here](https://github.com/jfuruness/bgpy/blob/master/scripts/tutorial/simulation.py).

Below is some future work if you'd like to contribute, and some citations/use cases if you're interested.

Thank you for taking this tutorial! This documentation is fairly new, and we will continue to add to it. We'll also continue to iterate on BGPy. All this to say that any feedback is more than appreciated :) And any questions you may have, you can feel free to reach out directly to me at jfuruness@gmail.com, or other members of the team (below). Additionally, if you reach out with your specific use case, we can try to add documentation around whatever features you may need and potentially help walk you through how to get started, and we would just love to hear about how others are using BGPy!

* Justin Furuness: jfuruness@gmail.com
* Cameron Morris: cameron.morris@uconn.edu
* Reynaldo Morillo: reynaldo.morillo@uconn.edu
* Dr. Amir Herzberg: amir.herzberg@gmail.com
* Dr. Bing Wang: bing@uconn.edu

### Future Work

* More unit tests
* It would appear that there is a lot of function overhead being incurred by the recv_q. Remove this wherever possible - it's not needed to run.
* Change the route leaks to cut relationships in round 0 that aren't relevant to the attacker
* Allowing the setting of a default AS Class per AS instead of BGP (for routing policies that by default do down only attributes, etc)
* Attempt speedups using matrix multiplication, cuda
* etc

### Citations and Use Cases

If you want to hear more about some citations and/or use cases, please check them out here: https://github.com/jfuruness/bgpy_pkg/wiki/Citations-and-Use-Cases

A good framework for papers can be seen here, as used in the paper evaluating ASPA: https://github.com/jfuruness/aspa_eval/

Here is another example of a github for a paper that used BGPy to evaluate RoST: https://github.com/jfuruness/rost_eval/


You can find a great example for how to customize the graphs here: https://github.com/jfuruness/aspa_eval/blob/master/scripts/format_graphs.py

As far as some interesting things to note for your own project. Many of these projects use the same simulation_engine, but their own simulation_framework. That's because the engine is the tricky part, the simulation_framework is merely the tool used to seed attacks/defenses, and then after the engine propagates, record metrics afterwards. The seeding of attacks can be done with Scenario classes, which are commonly used across all simulation_frameworks, and then the Simulation class and whatever metrics you want to track are typically custom for each simulation (although if the default set of Hijacked, Connected, Disconnected is good enough for you, then you don't need to write a custom framework).
