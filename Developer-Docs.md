RTM provides services for the aggregation of datapoints (internally called "measurements") over an ordered axis, which is in general the timestamp attribute of the datapoints. In particular, the implementation aims to parallelize and speed up the computation by partitioning the computation job into small tasks which can then be executed in parallel, thus leveraging the hardware resources made available. As of v3.0 the computation can be distributed across multiple tiers as well as horizontally in order to achieve extreme scalability.

* Dataset Aggregation

The design of the aggregation pipeline prioritizes two use cases which tend to drive two extreme types of behavior in RTM:
- the "stat summary" scenario, which provides statistic on a single, very inclusive aggregation interval containing a very large amount of measurements (aka datapoints), i.e potentially the entire collection's content.
- the "finest granularity" scenario in which a user wants to display as many aggregated intervals as possible in order to see the finest details affecting the system under measurement over time. Under the current implementation, the smallest possible interval size is 1 millisecond.

The following images provide a visual representation of these two "extreme" scenarios: