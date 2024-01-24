[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation Code Example

Next is the simulation object. This controls all aspects of the simulation, such as the number of trials, CPUs, etc.
You can see here that we've chosen to see what happens when 10% of ASes adopt the defensive policy, 20% of ASes, etc.
The scenarios listed here are testing what happens when a subprefix hijack is set up against ROV, and a second scenario is a subprefix hijack against PeerROV.
This is the actual code that was used to generate those graphs earlier.

You can see the code [here](https://github.com/jfuruness/bgpy/blob/master/scripts/tutorial/simulation.py), but I've also copied it into the documentation for ease of viewing

```python
from multiprocessing import cpu_count
from pathlib import Path

from subprefix_hijack import SubprefixHijack
from peer_rov_policy import PeerROVPolicy
from rov_policy import ROVPolicy

from bgpy.enums import SpecialPercentAdoptions
from bgpy.simulation_framework import Simulation, ScenarioConfig


def main():
    """Runs the defaults"""

    # Simulation for the paper
    sim = Simulation(
        percent_adoptions=(
            SpecialPercentAdoptions.ONLY_ONE,
            0.1,
            0.2,
            0.4,
            0.8,
            # Running with only 1 AS not adopting results in some very large variance
            # .99 works a lot nicer
            0.99 # SpecialPercentAdoptions.ALL_BUT_ONE,
        ),
        scenario_configs=(
            ScenarioConfig(ScenarioCls=SubprefixHijack, AdoptPolicyCls=ROVPolicy),
            ScenarioConfig(ScenarioCls=SubprefixHijack, AdoptPolicyCls=PeerROVPolicy),
        ),
        output_dir=Path("~/Desktop/tutorial_ex").expanduser(),
        num_trials=100,
        parse_cpus=cpu_count(),
    )
    sim.run()


if __name__ == "__main__":
    main()
```

[Next: Routing Policy Code Example](https://github.com/jfuruness/bgpy/wiki/AS-Class-Code-Example) 