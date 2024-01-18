[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Routing Policy Code Example

Then there are extensions of the BGP AS class.
You can configure the routing policy to do basically whatever you want, but often the extensions are fairly simple.
This is an example of an extension of BGP to perform ROV, where all we need to do is extend the function that checks the validity of the announcement to include a check to see if it’s invalid for ROV

You can see the code [here](https://github.com/jfuruness/bgpy/blob/master/scripts/tutorial/rov_as.py), but I've also copied it into the documentation for ease of viewing

```python
from bgpy import BGPSimpleAS
from bgpy import Announcement as Ann


class ROVAS(BGPSimpleAS):
    """An AS that deploys ROV"""

    name: str = "TutorialROV"

    # mypy doesn't understand that this func is valid
    def _valid_ann(self, ann: Ann, *args, **kwargs) -> bool:  # type: ignore
        """Returns announcement validity

        Returns false if invalid by roa,
        otherwise uses standard BGP (such as no loops, etc)
        to determine validity
        """

        # Invalid by ROA is not valid by ROV
        if ann.invalid_by_roa:
            return False
        # Use standard BGP to determine if the announcement is valid
        else:
            # Mypy doesn't map superclasses properly
            return super(ROVAS, self)._valid_ann(  # type: ignore
                ann, *args, **kwargs
            )
```

And here is the example for Peer ROV (which only filters announcements coming from peers:

```python
from bgpy import Announcement as Ann
from bgpy import BGPSimpleAS
from bgpy import Relationships


class PeerROVAS(BGPSimpleAS):
    """An AS that deploys PeerROV"""

    name: str = "TutorialPeerROV"

    # mypy doesn't understand that this func is valid
    def _valid_ann(self, ann: Ann, *args, **kwargs) -> bool:  # type: ignore
        """Returns announcement validity

        Returns false if invalid by roa and coming from a peer,
        otherwise uses standard BGP (such as no loops, etc)
        to determine validity
        """

        # Invalid by ROA is not valid by ROV
        # Since this type of real world ROV only does peer filtering, only peers here
        if ann.invalid_by_roa and ann.recv_relationship == Relationships.PEERS:
            return False
        # Use standard BGP to determine if the announcement is valid
        else:
            # Mypy doesn't map superclasses properly
            return super(PeerROVAS, self)._valid_ann(  # type: ignore
                ann, *args, **kwargs
            )
```

[Next: Announcement Code Example](https://github.com/jfuruness/bgpy/wiki/Announcement-Code-Example) 