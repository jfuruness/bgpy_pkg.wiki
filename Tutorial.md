This tutorial is meant to be a walk through for how to use and extend BGPy for your own projects. For the high level overview of BGPy, I highly recommend reading our publication. I won't repeat the details here. Once we have posted it online I will add the link here, but for now you can probably download it from CSET2023, the conference we have published it in, or you can just ask for it in an email to jfuruness@gmail.com and I would be happy to provide.

* [Background]()

# Background

Beyond the background in the paper, there are two areas you should be aware of. Programming skills and a background in BGP

### Programming Skills

The first is general programming skills. I've included a list of skills below that are highly useful for this repo, along with some resources for them. This is mainly for new hires who come to work for us, if you're on another team these are more recommendations than requirements:

1. Linux/bash (basic terminal commands, since Windows is not supported)
2. git/github
3. Python packaging
4. ruff, black, tox, github actions, git precommit: https://www.youtube.com/watch?v=DhUpxWjOhME
5. pytest https://www.udemy.com/course/elegant-automation-frameworks-with-python-and-pytest/
6. Mypy
7. dunder/magic methods (I recommend the first chapter from an O'Reilly book called Fluent Python if you need a good resource for this)
8. dataclasses (mcoding on youtube has some good videos on this)
9. Python Environments (best not to be installing globally, especially since you may want to switch back and forth between Python and PyPy)
10. PyPy https://www.pypy.org/download.html
11. Inheritance, Generators, and other general advanced Python topics
12. Basic docs from matplotlib, collections (specifically defaultdict), pathlib. You can find courses for this stuff but the docs are probably good enough.
13. Basic understanding of YAML, and check out YAMLable https://smarie.github.io/python-yamlable/
14. Multiprocessing in Python (the GIL, basic understanding of multiprocessing).


### BGP, ROV, Hijacking Background

Then there is a background in BGP, ROV, BGP Hijacking, etc. These papers will probably add some insight/understanding, I recommend reading them along with any other online resources on BGP and how it works:

1. Starting with Stable Internet Routing Without Global Coordination
2. Investigating Interdomain Routing Policies in the Wild
3. Profiling BGP Serial Hijackers: Capturing Persistent Misbehavior in the Global Routing Table
4. Mind Your Blocks: On the Stealthiness of Malicious BGP Hijacks
5. RPKI is Coming of Age: A Longitudinal Study of RPKI Deployment and Invalid Route Origins

