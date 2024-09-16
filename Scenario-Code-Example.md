[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Scenario Code Example

For the remainder of this walkthrough we will refer to code examples located within [this folder](https://github.com/jfuruness/bgpy/tree/master/scripts/tutorial/main_tutorial).

To start with, let's review a scenario subclass for a subprefix hijack.
Remember that the scenario controls the attacker and defender strategy. This includes:

* Which ASes can be selected to be the attacker/victim (by default this is selected from stubs and multihomed ASes)
* What announcements those ASes will send
* What routing policies are deployed at adopting ASes
* Along with various other aspects of the simulation

While pretty much all of these are extendable through subclassing, typically you only need to choose which announcements and ROAs that the attacker and victim get seeded with.
Here the attacker has an invalid subprefix, 1.2.3.0/24, while the victim has 1.2.0.0/16, a prefix that is valid by ROV.

You can see a slightly different version of this code [here](https://github.com/jfuruness/bgpy/blob/master/scripts/tutorial/main_tutorial/subprefix_hijack.py), but I've also copied it into the documentation for ease of viewing

```python
from ipaddress import ip_network
from typing import TYPE_CHECKING, Optional

from roa_checker import ROA

from bgpy.shared.enums import Prefixes, Timestamps
from bgpy.simulation_framework.scenarios.scenario import Scenario

if TYPE_CHECKING:
    from bgpy.simulation_engine import Announcement as Ann
    from bgpy.simulation_engine import BaseSimulationEngine


class SubprefixHijack(Scenario):
    """Subprefix Hijack Engine input

    Subprefix hijack consists of a valid prefix by the victim with a roa
    then a subprefix from an attacker
    invalid by roa by length and origin
    """

    def _get_announcements(self, *args, **kwargs) -> tuple["Ann", ...]:
        """Returns victim and attacker anns for subprefix hijack

        for subclasses of this EngineInput, you can set AnnCls equal to
        something other than Announcement
        """

        anns = list()
        for victim_asn in self.victim_asns:
            anns.append(
                self.scenario_config.AnnCls(
                    prefix=Prefixes.PREFIX.value,
                    as_path=(victim_asn,),
                    timestamp=Timestamps.VICTIM.value,
                )
            )

        for attacker_asn in self.attacker_asns:
            anns.append(
                self.scenario_config.AnnCls(
                    prefix=Prefixes.SUBPREFIX.value,
                    as_path=(attacker_asn,),
                    timestamp=Timestamps.ATTACKER.value,
                )
            )
        return tuple(anns)

    def _get_roas(
        self,
        *,
        announcements: tuple["Ann", ...] = (),
        engine: Optional["BaseSimulationEngine"] = None,
    ) -> tuple[ROA, ...]:
        """Returns a tuple of ROAs"""

        return tuple(
            [ROA(ip_network(Prefixes.PREFIX.value), x) for x in self.victim_asns]
        )
```

[Next: Simulation Code Example](https://github.com/jfuruness/bgpy/wiki/Simulation-Code-Example) 