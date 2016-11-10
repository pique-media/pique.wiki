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
The data collection and source classes can be represented in the following class diagram:
[![](http://i.imgur.com/sVa14c9.png)](http://i.imgur.com/sVa14c9.png)

#Responsibilities
Each DataCollectionRunner is responsible for scheduling its requests to the API such that we operate at about 75% of the API's query limit.
This level of operation was chosen such that we leave some room for testing (for example through Travis CI builds) while also running the server,
as they operate off of the same API key set.

Additionally, a DataCollectionRunner should notify the [Sorting Node](https://github.com/pique-media/pique/wiki/Sorting-Node) when it receives data,
so that the SortingNode can operate on it. This waiter-notifier architecture allows us to optimize our thread usage by letting our sorting node idle
while there is nothing new to sort and our DataCollectionRunners schedule periodic requests.
