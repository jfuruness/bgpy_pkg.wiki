[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### ScenarioConfig Examples

I've added a plausible example of how some of the bells and whistles in the ScenarioConfig can be used. You can see and run the example in bgpy_pkg/scripts/tutorial/examples/scenario_config_examples.py, but I've added the script here as well for convenience.

In this simulation, we are trying to determine the impact of all the tier-1 ASes adopting ROV (with the rest of the internet randomly adopting ROV), compared to the internet randomly adopting ROV. Additionally, let's make the attacker a transit AS that is not a tier-1 AS. Teir-1 ASes are also known as the input-clique by CAIDA, and if you're looking at the BGPy code it's often referred to as that.

To do this, we first need to generate the AS graph. We do this using the CAIDAASGraphConstructor. We can then get the ASNs using the asn_groups attribute. If you wanted to access the AS objects, you could use the as_groups attribute instead.

Then we need to make the the hardcoded_asn_cls_dict. This is a frozendict of asn as the key, with the Policy class as the value. These ASNs will __always__ adopt the policies in this dictionary no matter what, and will be taken out of the pool of random adopters. We want to add the input clique (aka tier-1 ASes) to this dictionary.

For the values of this dictionary, it's critical that this be some unique policy not included in your simulations. This is because when we are tracking the metrics for the AdoptPolicyCls, we don't want them to also be tracking the hardcoded ASNs, because we want to be reviewing specifically the impact at the remaining ASes. If you did want the "ROV" line to actually be the tier-1 ASes, as well as the rest of the ASes deploying ROV, you could just leave this value as ROV and it would be fine.

Lastly, we want to make the attacker a transit AS, but not a tier-1 AS. To do this, we can use the attacker_subcategory_attr and set it to ASGroups.ETC.value (etc being neither edge nor tier-1 ASes nor IXPs).

Since tier-1 ASes are now always adopting from the hardcoded_asn_cls_dict, we need to remove them from the adoption subcategories. The adoption_subcategory_attrs are the categories to which randomly adopt. So if the percent adoption was 10% for example, by default we would have edge ASes adopting with 10% probability, tier-1 ASes adopting with 10% probability, and the rest of the internet (etc ASes) adopting with 10% probability. Some simulations may want only edge ASes adopting, or some other settings.

Lastly, we need to set the scenario labels. These labels are what is used when plotting the graphs and aggregating results. By default, they are the AdoptPolicyCls's name attribute, but since this is the same for both configs, this won't work. We can write whatever string we want here.

```python
"""Example showing:

* hardcoded_asn_cls_dict - how to force some ASes to always adopt
* scenario_label - how to customize your labels
* CAIDAASGraphConstructor - How to build the BGP dag independent of the simulations

Runs a simulation comparing a subprefix hijack with ROV adopted randomly
vs ROV always adopted at the top, and elsewhere adopted randomly.

Additionally, just for the purposes of this example, make the attacker a transit
AS that is not a tier-1 AS
"""

from pathlib import Path

from frozendict import frozendict

from bgpy.as_graphs import CAIDAASGraphConstructor
from bgpy.enums import ASGroups
from bgpy.simulation_engine import ROV
from bgpy.enums import SpecialPercentAdoptions
from bgpy.simulation_framework import (
    Simulation,
    SubprefixHijack,
    ScenarioConfig,
)


# When using the hardcoded_asn_cls_dict, it's important to use a class
# that is different from the Policy classes in the simulation, or else they'll
# all get aggregated together in the metrics
class Tier1ROV(ROV):
    name = "tier-1 ROV"


def main():
    # Get the tier-1 ASes
    bgp_dag = CAIDAASGraphConstructor(tsv_path=None).run()
    # NOTE: if you wanted to get the ASes instead of ASNs, use as_groups
    input_clique_asns = bgp_dag.asn_groups[ASGroups.INPUT_CLIQUE.value]
    hardcoded_asn_cls_dict = frozendict({asn: Tier1ROV for asn in input_clique_asns})

    # Simulation for the paper
    sim = Simulation(
        percent_adoptions=(
            SpecialPercentAdoptions.ONLY_ONE,
            0.1,
            0.2,
            0.5,
            0.8,
            0.99,
            # Using only 1 AS not adopting causes extreme variance
            # SpecialPercentAdoptions.ALL_BUT_ONE,
        ),
        scenario_configs=(
            ScenarioConfig(
                ScenarioCls=SubprefixHijack,
                AdoptPolicyCls=ROV,
                scenario_label="ROV w/random adoption",
                # Make the attacker a transit AS that is not a tier-1 AS for ex purposes
                attacker_subcategory_attr=ASGroups.ETC.value,
            ),
            ScenarioConfig(
                ScenarioCls=SubprefixHijack,
                AdoptPolicyCls=ROV,
                hardcoded_asn_cls_dict=hardcoded_asn_cls_dict,
                scenario_label="ROV w/tier1 always adopting",
                # Each of these categories adopt randomly using percent_adoptions
                adoption_subcategory_attrs=(
                    ASGroups.STUBS_OR_MH.value,
                    ASGroups.ETC.value,
                    # This is normally included in the default, but since
                    # in this example tier-1 ASes always adopt, omit this
                    # ASGroups.INPUT_CLIQUE.value,
                ),
                # Make the attacker a transit AS that is not a tier-1 AS for ex purposes
                attacker_subcategory_attr=ASGroups.ETC.value,
            ),
        ),
        output_dir=Path("~/Desktop/scenario_config_examples").expanduser(),
        num_trials=1,
        parse_cpus=1,
    )
    sim.run()


if __name__ == "__main__":
    main()
```

[Conclusion and Future Work](https://github.com/jfuruness/bgpy/wiki/Conclusion-And-Future-Work)