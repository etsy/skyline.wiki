The Analyzer service is responsible for analyzing collected data. It has a very simple divide-and-conquer strategy. It first checks Redis to get the total number of metrics stored, and then it fires up a number of processes equal to settings.ANALYZER_PROCESSES, assigning each processes a number of metrics. Analyzing a metric is a very CPU-intensive process, because each timeseries must be decoded from Messagepack and then run through the algorithms. As such, it is advisable to set settings.ANALYZER_PROCESSES to about the number of cores you have - leaving a few for the Horizon service and for Redis.

Skyline was designed to handle a very large number of metrics, for which picking models by hand would prove infeasible. As such, Skyline's algorithm relies upon the consensus of an ensemble of a few different algorithms. If the majority of algorithms agree that any given metric is anomalous, the metric will be classified as anomalous, and will be surfaced to the webapp.

The algorithms were designed to be very easy to extend or modify. They are located in algorithms.py. To add an algorithm to the ensemble, simply define your algorithm and add the name of your algorithm settings.ALGORITHMS. Make sure your algorithm returns either True or False.

### Explanation of Exceptions:
__TooShort__: The timeseries was too short, as defined in settings.MIN_TOLERABLE_LENGTH  
__Incomplete__: The timeseries was less than settings.FULL_DURATION seconds long  
__Stale__: The timeseries has not received a new metric in more than settings.STALE_PERIOD seconds  
__Boring__: The timeseries has been the same value for the past settings.MAX_TOLERABLE_BOREDOM seconds  
__Other__: There's probably an error in your code, if you've been making changes.  