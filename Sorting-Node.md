This page outlines the detailed design of Pique's sorting node; the component which ultimately decides what content the 
user views when using Pique.

# Purpose

The sorting node is a singleton module within the Pique architecture, which runs periodically to generate a new set of
data which shall be displayed on the front-end.

# Responsibilities

The sorting node is responsible for parsing all posts gathered, creating a popularity score for each post 
based on the meta-data gathered, and sorting posts into particular bins based on popularity, change of popularity over
time (popularity velocity), and by specific hashtags.

# Timing

The sorting node needs to operate periodically. While this could be done on a pre-determined schedule, we may see
irregularities in content production, which could result in a lack of data being displayed in some cases. Instead, we 
have decided to implement a "notify-and-check" system. With this system, each content gatherer will notify the sorting
node when new data is loaded into the data store. The sorting node will then check on the number of posts available for
processing, and decide whether to process this data based on this number.

The following timing diagram describes this process in the case that there are a sufficient number of posts available 
for processing:

![](http://i.imgur.com/ilSVLOZ.png)

This second timing diagram describes the flow in the case that there are an insufficient number of posts available 
for processing:

![](http://i.imgur.com/A2YfJ4i.png)

Note that the user request initiates the interaction between a Content Controller and the Data Access class, and that this 
request can occur asynchronously from the rest of the process described. The data that is returned during this process
is always the most recently created collection of objects to be displayed. In the case that there is no information to
be displayed (sorting node has not yet successfully run), an empty data set is returned, and the Controller is then
responsible for informing the user of this particular state.

The relationships between the Sorting Node, Data Collection Runner (which controls a data collector), Data Storage, 
and the overarching Content Controller class is displayed in the following class diagram:

[![](http://i.imgur.com/GeuvxbI.jpg)](http://i.imgur.com/GeuvxbI.jpg)

# Implementation

The `SortingNode` class is an implementation of `Runnable`. Its `run` method simply waits on a notification from
one of the data collectors indefinitely. Once a notification is received, it invokes its own method `sort`.

The sorting node's method `sort` first evaluates whether there are enough newly gathered posts to process (as specified 
by a configurable threshold), as described in the Timing section above, and exits if there are not enough posts. If 
there are a sufficient number of posts to proccess, the Sorting node invokes a number of `Sorter` classes, which sort
various content based on specific criteria. The relationship between the Sorting Node and these Sorters is shown below.

[![](http://i.imgur.com/z2UlZhF.jpg)](http://i.imgur.com/z2UlZhF.jpg)

The `SortingNode` class is responsible for calculating the popularity score of each new post before running each of the 
different sort functionalities on the set of new posts (and in some cases, existing posts)by use of a `Calculator` object.

## Sorters

There are two types of sorters, `PostSorter` and `StringSorter`. Each sorts collections of content referenced to in 
their name. 

## Post Sorter

The main sorter classes used in Pique extend `AbstractPostSorter`, which sorts a collection of Post entities. These 
classes support two main methods, `sort`, which sorts the specified posts according to the Class' own criteria, and
`load`, which stores the sorted data in the data store for consumption by the user. The relationship between 
`AbstractPostSorter` and each of the individual Post Sorters follows.

[![](http://i.imgur.com/5qqn4Eg.jpg)](http://i.imgur.com/5qqn4Eg.jpg)

### Top Post Sorter

The `TopPostSorter` class sorts new posts and existing top posts according to their popularity score. The popularity 
score of old posts is recalculated during sorting to account for the age of the posts. The newly sorted posts are then 
loaded into the top post display channel, replacing the existing posts.

### Trending Post Sorter

The `TrendingPostSorter` class sorts new posts based on their popularity velocity, which is determined by the difference 
in popularity score since the particular post was last evaluated. The newly sorted posts are then loaded into the 
trending display channel.

### Hashtag Post Sorter

The `HashtagPostSorter` class sorts new posts based on the hashtags contained within each post. Posts are sorted into 
individual channels by hashstag, and loaded into the top of the particular hashtag display channel.

## String Sorter

String sorters sort sets of strings. Similar to Post Sorters, all string sorters extend `AbstractStringSorter`. These 
classes also support similar `sort` and `load` methods, but instead sort collections of strings. The relationship between 
`AbstractStringSorter` and its extensions is as follows.

[![](http://i.imgur.com/FzaC1Pu.jpg)](http://i.imgur.com/FzaC1Pu.jpg)

### Top Hashtag String Sorter

The `TopHashtagStringSorter` class determines the list of current top hashtags based on the number of posts stored under 
each hashtag channel in the data store at any given time. Its `sort` method can take a list of strings as input, but if 
this list of strings is `null` or an empty list, it will instead use the entire set of available hashtags currently 
available.

## Calculator

The `Calculator` class provides methods to calculate the popularity score of posts or lists of posts. This is done using 
a weighted sum of likes, comments, and shares (or equivalent metrics for sources which may not fit these exact metrics), 
with a linear time decay. The time decay is calculated such that the popularity score of a post is scaled linearly to 0 
over the course of three days in the Pique system.

# Design Changes and Rationale
* _Mon. Nov. 3_: In order to save the sorting algorithm extra trouble of filtering posts that do not fit the description
of what Pique should display to the user (not top content, not trending), a notion of a pre-filter within the data
collection classes has been added.

* _Tue. Nov. 15_: Sorting Node designed to include Sorter abstract classes, to provide better extensibility and ease of 
implementation of new functionalities in the future. 
