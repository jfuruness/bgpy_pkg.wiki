[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Announcement Code Example

Beyond the other examples, a common class that often warrants extension is the announcement class. We just use a dataclass for this, and you can see an example here for ROV++, another project we did, where we’ve added a few attributes to the announcement class that we also wanted to track.
You can see the base class [here](https://github.com/jfuruness/bgpy/blob/master/bgpy/simulation_engine/announcement.py)

```python
from dataclasses import dataclass

from yamlable import yaml_info

from bgpy import Announcement

@yaml_info(yaml_tag="ROVPPAnn")
@dataclass(frozen=true, slots=true)
class ROVPPAnn(Announcement):
  holes: tuple[str] = ()
  blackhole: bool = False
  # V3 attributes
  preventive: bool = False
  attacker_on_route: bool = False
```

[Next: Simulation Engine](https://github.com/jfuruness/bgpy/wiki/Simulation-Engine) 