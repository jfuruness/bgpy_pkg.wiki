[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Supported scenarios

##### ValidPrefix

This scenario has no attackers, and simply announces a valid prefix covered by a ROA

##### AccidentalRouteLeak

This scenario requires two rounds of propagation. During the first round of propagation, the victim announces their prefix. Then the attacker gets the announcement. The graph is cleared. The victim announces their announcement, and the attacker leaks the announcement that they received from the previous round.

##### NonRoutedPrefixHijack

Attack announces a prefix that has a ROA of AS 0. Victim announces nothing

##### NonRoutedSuperprefixHijack

Attacker announces a superprefix of a non routed prefix that is not covered by a ROA. Victim announces nothing.

##### NonRoutedSuperprefixPrefixHijack

Attacker announces both the superprefix and prefix for a non routed prefix. The prefix is covered by a ROA, but the superprefix is not. The Victim announces nothing.

##### PrefixHijack

Attacker and victim both announce the same prefix. The attacker's announcement is invalid by ROA.

##### SubprefixHijack

Victim announces prefix covered by a ROA. Attacker announces a subprefix that is invalid by ROA

##### SuperprefixPrefixHijack

Attacker announces a superprefix, not covered by a ROA and a prefix, invalid by ROA. Victim announces a prefix that is valid by ROA

[Next: ScenarioConfig](https://github.com/jfuruness/bgpy/wiki/ScenarioConfig) 