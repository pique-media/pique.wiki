This page details the design for our data collection component. This component is responsible for querying our set of data sources
and placing the results into the data tier.

#Purpose
The data collection component is a collection of threads that query sources periodically for content.

#Breakdown
The structure of the data collection component is as follows:

* A collection thread pool is made, each given a DataCollectionRunner.
* Each runner is given an implementer of AbstractDataCollector. This is either a JavaDataCollector or a RestfulDataCollector,
depending on if the source is being accessed through a java library or directly through a REST API
* Each AbstractDataCollector contains a Source object, which manages the implementation details of how to use that particular source.

Each AbstractDataCollector represents an entity that queries a particular source, and each DataCollectionRunner represents an autonomous entity
that collects from that source.

##Class Diagram
The data collection and source classes are represented in the following class diagram:
[![](http://i.imgur.com/sVa14c9.png)](http://i.imgur.com/sVa14c9.png)

#Responsibilities
Each DataCollectionRunner is responsible for scheduling its requests to the API at a particular chosen rate. This rate should be selected according
to the following guidelines:
1. The time between queries should be based on a reasonable approximation on the rate of post generation for each source. That is, if more than 25%
of our requests are coming back with no new posts, the rate is too high.
2. The rate should be selected as to leave room in the limit for production and testing between developer machines and Travis. However, imposing testing limits
on developers is an acceptable necessity That is, developers should be rate limit conscious.
3. The number of queries done in one day to a source should be a calculated estimate that includes checking back on a post for updated scores. The rate should
then be selected to account for this necessity.

Note: We originally chose our rate to be at about 75% of each API's query limit. This level of operation was chosen such to let the running production server
and travis build tests both function without exceeding our rate limit. However we found this to be terribly inefficient, as we could not have more than one developer
or travis running tests at the same time and left no room in the query limit for checking back up on posts for changes in their scores. This lead us to establishing
the above rule set.

Additionally, a DataCollectionRunner should notify the [Sorting Node](https://github.com/pique-media/pique/wiki/Sorting-Node) when it receives data,
so that the SortingNode can operate on it. This waiter-notifier architecture allows us to optimize our thread usage by letting our sorting node idle
while there is nothing new to sort and our DataCollectionRunners schedule periodic requests.
