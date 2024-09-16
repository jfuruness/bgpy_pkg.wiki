[Home](https://github.com/jfuruness/bgpy/wiki)

[Tutorial](https://github.com/jfuruness/bgpy/wiki/Tutorial)

### Metric Tracker

MetricTracker, located [here](https://github.com/jfuruness/bgpy_pkg/blob/master/bgpy/simulation_framework/metric_tracker/), takes the outcome of the traceback from the ASGraphAnalyzer, and gets statistics from it. For example, from the output of the traceback, the MetricTracker will determine - what percent of adopting ASes where hijacked, disconnected, or successfully connected? What percent of non adopting ASes for those same metrics? What about for adopting and non adopting ASes combined? What about for a specific subcategory of ASes like the stubs, or the input_clique? The MetricTracker answers all these questions and more

To be honest, the format of the MetricTracker isn't great. That being said, it was really only intended to cover the common case for metrics (attacker success, victim success, or disconnected). If you want to track other metrics, you should use your own class for that and just implement it from scratch - the MetricTracker class can easily be replaced as a parameter to the Simulation for this purpose.

[Next: Simulation](https://github.com/jfuruness/bgpy/wiki/Simulation) 