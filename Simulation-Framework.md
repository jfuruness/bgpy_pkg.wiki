[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Simulation Framework

The Simulation Framework makes the graphs on the previous tutorial section possible.
The Simulation Framework contains the simulation class, which controls all overarching aspects of the simulation. This includes the number of trials, the percent adoptions (the X axis on the graph on the previous tutorial section), the number of rounds of propagation, etc.
Scenario classes are also included, which control the attacker strategy and the defensive routing policy.
There are also classes that control the metrics that output the graphs on the previous tutorial section.

![Image](https://drive.google.com/uc?export=view&id=1Ps_7WHglTGLGPehq4Gnh-m45g34TOtkf)

Above is an image of the Simulation Framework and how it interacts with the Simulation Engine, which can simulate BGP (we will discuss the Simulation Engine later).

### How the Simulation Framework Works

For step by step instructions of how the simulation framework works, the steps are pretty much as follows:

1. Configure the simulation object
2. For each trial, for each scenario, we must first select the attacker and victim
    a. These are randomly selected, and by default are chosen from stub and/or multihomed ASes
    b. Attacker(s) and victim(s) are kept consistent across trials
3. Then the adopting ASes are chosen. These are the ASes that adopt the defensive routing policy and are kept consisten across scenarios to ensure accurate measurements. This step also sets the adopting AS policy in the AS graph within the simulation engine, which varies from scenario to scenario.
4. The attacker and victim's announcements are then seeded into the AS topology
5. The Simulation Engine (described later) then propagates these announcements throughout the AS topology
6. The MetricTracker then analyzes the resulting AS graph, which contains the local RIBs we saw earlier, and records these statistics for later summarization into the graphs previously shown
7. Then the engine is cleared of all announcements and the next scenario/trial is run

Of course this is just a high level overview. You can see an example of the pseudo code below. And soon we will get into actual coding examples that make this run.

```python
engine = SimulationEngine()
metric_tracker = MetricTracker()
for percent_adopt in percent_adoptions:
    for trial in range(num_trials):
        for scenario in scenarios:
            # Select attacker(s) and victim(s), kept consistent across scenarios
            scenario.select_attacker_and_victim(engine)
            # Select Adopting ASes, kept consistent across scenarios
            # Also sets Adopting ASes, which varies from scenario to scenario
            scenario.set_adopting_ases(engine)
            # Seeds the attacker(s) and victim(s) announcement in the engine
            scenario.seed_attacker_victim_announcements(engine)
            # Propagates announcements throughout the AS topology
            engine.run()
            # Records metrics for graphing later
            metric_tracker.analyze(engine)
            # Remove announcements from the graph
            engine.clear()
```

[Next: Scenario Code Example](https://github.com/jfuruness/bgpy/wiki/Scenario-Code-Example) 