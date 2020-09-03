RTM provides services for the aggregation of datapoints (internally called "measurements") over an ordered axis, which is in general the timestamp attribute of the datapoints. In particular, the implementation aims to parallelize and speed up the computation by partitioning the computation job into small tasks which can then be executed in parallel, thus leveraging the hardware resources made available. As of v3.0 the computation can be distributed across multiple tiers as well as horizontally in order to achieve extreme scalability.

# Measurements

Once measurements are inserted into the mongodb collection, they can be queried for aggregation. This documentation page will rely on the following dataset for a visual representation of the transformations occuring in the aggregation service:
![](https://github.com/exense/rtm/blob/master/docs/images/sample-dataset.JPG)

## Dataset Aggregation

The design of the aggregation pipeline prioritizes two use cases which tend to drive two extreme types of behavior in RTM:
- the "stat summary" scenario, which provides statistic on a single, very inclusive aggregation interval containing a very large amount of measurements (aka datapoints), i.e potentially the entire collection's content.
- the "finest granularity" scenario in which a user wants to display as many aggregated intervals as possible in order to see the finest details affecting the system under measurement over time. Under the current implementation, the smallest possible interval size is 1 millisecond.

In scenario one, which is depicted below:
![](https://github.com/exense/rtm/blob/master/docs/images/usecase1-preagg.JPG)
The computation of the very large ("max") interval datapoints will result in only one aggregate result carrying statistics for all of the datapoints:
![](https://github.com/exense/rtm/blob/master/docs/images/usecase1-result.JPG)

In scenario two, which is depicted below:
![](https://github.com/exense/rtm/blob/master/docs/images/usecase2-preagg.JPG)
The computation performed with a very small interval size will result in a large amount of aggregate results each carrying statistics for the few datapoints contained in that tiny interval:
![](https://github.com/exense/rtm/blob/master/docs/images/usecase2-result.JPG)
It is worth noting that some (many?) of these aggregate results will be empty, in which case the service will not return a corresponding value for such an interval.
