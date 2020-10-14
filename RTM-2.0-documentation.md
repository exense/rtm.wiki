# Release notes
Version 2.0 brings a complete rewrite of RTM's backend and the introduction of parallel, distributed, incremental aggregation. A strong focus has been set on performance and scalability. Also, new dynamic charts based on D3.js now display the aggregation results in real time.

The data model has also evolved so datasets dating back to RTM 0.x or 1.x. will have to be migrated manually.

# Installation
## Install MongoDB
* Download at :  https://docs.mongodb.com/master/administration/install-community/
* Install an instance locally or on the host of your choice.
* If your mongodb instance doesn't use default configuration values (anything different from localhost:27017 and no usr/pwd), you'll want to edit the file rtm.properties to set your custom values prior to moving to next step.

## Install RTM (on Jetty or Tomcat)
To start RTM, use either jetty via the following command line, simply using the jar file or add the war file to the webapps folder of a tomcat installation.

`java -cp "{path}\rtm-{X.Y}-jar-with-dependencies.jar" org.rtm.jetty.JettyStarter -config~={path}\rtm.properties`

The webapp should then accessible through the url http://localhost:8099/rtm

# Inserting Measurements
The following command line will create a measurement with the name myMeasurementName, with an epoch start time of 1494428139000, a value of 1234 and flag it with the logical group name myMeasurementGroup.

`curl localhost:8099/rtm/rest/ingest/structured/myMeasurementGroup/1494428139000/myMeasurementName/1234`

You can also attach as much additional custom data as you wish in order to flag your measurement or perform filtering or grouping in your analysis later on. Just append semicolumn-separated key-value pairs like such (note: the ";" is here url-encoded as %3B):

`curl localhost:8099/rtm/rest/ingest/structured/myMeasurementGroup/1494428139000/myMeasurementName/1234/client=127.0.0.1%3Buser=john`

Native connectors with direct access to the DB are also available for higher performance, just ask.

# Browsing Measurements

Go to the Measurement view by clicking on Measurement in the navigation bar.

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/measurement.png__235x41_q85_crop_subsampling-2_upscale.png)

In order to select data, just add a selector by clicking on the "Add Selector" button, and start filling out filters as shown on the image below. You don't have to enter this many filters, you can start out by using just the eId filter and setting its value to that of the logical group you've chosen at ingestion time.

Alternatively, you can just add a selector but add no filter, which will result in the loading of the entire collection from the database.

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/aggservice.png__922x112_q85_crop_subsampling-2_upscale.png)

Here is the mapping between the default data you've inserted via the REST call and the fields which you need to filter on :

`localhost:8099/rtm/rest/ingest/structured / myMeasurementGroup / 1494428139000 / myMeasurementName / 1234`

sample|field name
---|---
myMeasurementGroup|eId
1494428139000|begin
myMeasurementName|name
1234|value

# Agreggation

Now let's go to the Aggregation view by clicking on Aggregation in the navigation bar:

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/capture.png__236x47_q85_crop_subsampling-2_upscale.png)

Selecting your data for aggregation works the same way as for the measurement browser, meaning that you'll pick the data using the same selectors in the upper view. However, there are additional parameters which will decide how exactly the aggregation will be performed. Here are the main parameters of the service :

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/aggservice.png__922x112_q85_crop_subsampling-2_upscale.png)

* intervalSize : It's the range or "bucket size" which RTM will use in order to group up data points. This will indirectly decide how many dots will be included in each series. A very high value will result into a single-dot summary. A very small value will cause for very many dots to be displayed on the chart. By default, the value provided there will be interpreted as milliseconds. Using the string "auto" will cause for the server to compute a value resulting in 30 buckets (configurable).
* groupby : also called split. RTM expects a key there. By default we'll use the field "name" to split on the measurement names, but you can use any custom attribute 
* cpu # : this picks the number of tasks and hence maximum CPU cores which will be used to process the next aggregation request
* partition # : this value represents the number of sub-buckets which will be created to process the data points belonging to each bucket. You'll want to keep this value a multiple of the number of cpus, but you'll need to reduce it in the event that you're computing many dots (high granularity). If you expect that your series will produce hundreds of dots / buckets, make sure to reduce this value to 1
* timeout (s) : this value will decide how long an aggregation request is allowed to run for. Upon reaching the timeout value, all objects related to that request will be decommitted and garbaged. Increase this value if you're computing a particularly large set, which you expect will take unusually long to be processed
Once you've sent an aggregation request using the Search button, and in the even that the result isn't immediately complete, you'll be able to use the Pause and Resume buttons if you wish for the chart to stop redrawing.

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/pauseresume.png__187x39_q85_crop_subsampling-2_upscale.png)

Once the results start streaming back, you can pick the metric you want in the drop down metric menu :

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/dropdown.png__146x303_q85_crop_subsampling-2_upscale.jpg)

Here's what these metrics means :

* MIN: minimum value for the interval - exact
* MAX: minimum value for the interval - exact
* CNT: number of measurements in the interval - exact
* SUM: sum of all the values in the interval - exact
* AVG: mean value in the interval - exact
* TPS: transactions per second, meaning the number of measurements / interval size x 1000 milliseconds. It provides you with a throughput metric that's independant of the interval size you've picked  - exact
* TPM: transactions per minute, meaning the number of measurements / interval size x 60000 milliseconds. It provides you with a throughput metric that's independant of the interval size you've picked  - exact
* PCL50: the median value for the interval (also known as 50th percentile) - approximate (precision can be configured)
* PCL80: the value of the 80th percentile - approximate (precision can be configured)
* PCL90: the value of the 90th percentile - approximate (precision can be configured)
* PCL99: the value of the 99th percentile - approximate (precision can be configured)
You can also decide to turn on the table view (which is switched off by default) by clicking the checkbox in its title:

![](https://github.com/exense/rtm/blob/master/docs/images/2.0/tablecheckbox.png__670x260_q85_crop_subsampling-2_upscale.png)

The table view is great for summaries (i.e single-dot series), whereas a chart doesn't have much value in that scenario.

# Tips and Guildelines

## INDEXES
The current version of RTM relies on an index for the primary dimension (time value). As of v2.0.1, this index is not yet added automatically. Here's how to add it:

`db.measurements.ensureIndex({ 'begin" : 1})`

If you create masses of small logical groups of measurements rather than pack many measurements in a single group, you might want to add the following index as well :

`db.measurements.ensureIndex({ "eId" : 1, 'begin" : 1})`


## CUSTOM CONFIGURATION
Many things can be tweaked via the file rtm.properties. From timeouts to default values in the GUI to histogram precision values... So here's a list of the most important values which you might want to check out:

```
##################
# Server settings#
##################
rtm.port= http port number to access the web app and the ingestion servlet 
```

```
ds.host= hostname of the mongodb instance
ds.port= port number of the mongodb instance
ds.dbname= database name inside the mongodb instance
ds.measurements.collectionName= collection name to be used 
```

```
###############################
# Data model settings#
############################### 
model.key.eId= default key for the logical grouping of measurements
model.key.begin= default key to use for the primary dimension (a number, representing time via epoch, in most use cases)
model.key.name= default key to use for the measurement name attribute
model.key.value= default key to use for storing the measurement's value
model.key.sId= obsolete, might be used again later when we start persisting aggregation results again
model.key.end= obsolete, had to do with aggregation results persistence as well
```

```
###############################
# Global service settings#
###############################
aggregateService.defaultStreamTimeoutSecs= default time out value after which a stream is cleared and an aggregation request pipeline aborted
aggregateService.defaultTargetDots= default number of buckets that RTM will try to shoot for when using the special intervalSize value "auto"
histogram.nbPairs= number of histogram buckets to be used per time bucket, by default. Increasing this value will increase memory usage and percentile precision
histogram.approxMs= minimum space between two histogram buckets, decrease this value if your standard deviation is an order of magnitude lower or more, increase it if your standard deviation is an order of magnitude higher or more
```

```
###############################
# Server-side service settings#
###############################
```

```
##################
# Client settings#
################## 
client.debug= used for development purposes
client.splitChar= dev only 
 
client.AggregateChartView.currentChartMetricChoice= default metric which the chart will display
client.AggregateChartView.chartBeginKey= obsolete/internal
client.AggregateChartView.chartGroupbyKey= obsolete/internal
client.AggregateChartView.chartMaxSeries= obsolete/internal
client.AggregateChartView.chartMaxDotsPerSeries= obsolete/internal 
client.AggregateTableView.checkedAggTableMetrics=default list of comma-separated metric names to be displayed by default in the table view
client.AggregateTableView.dateMetrics=internal
client.AggregateTableView.excludeList= metrics list to be excluded from the list displayed in the table
client.AggregateTableView.switchedOn= unfold table view by default or not 
client.AggSPControllerView.defaultSid= obsolete
client.AggSPControllerView.defaultGranularity= default intervalSize value to be inserted in the service parameter input field
client.AggSPControllerView.defaultGroupby= default groupby value to be inserted in the service parameter input field
client.AggSPControllerView.defaultCpu= default number of cpu cores to be inserted in the service parameter input field
client.AggSPControllerView.defaultPartition= default number of partitions to be inserted in the service parameter input field
client.MeasurementListView.checkedTableMetrics= default fields to display
client.MeasurementListView.dateMetrics= internal
client.MeasurementListView.excludeList= fields to exclude from display
client.MeasurementListView.pagingValue= default page size for browsing through measurements 
```

```
########################
#Global domain settings#
######################## 
aggregateService.domain= internal
measurementService.domain= internal
domainSeparator= internal 
```