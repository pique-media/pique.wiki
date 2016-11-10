This page outlines the detailed design of Pique's sorting node; the component which ultimately decides what content the 
user views when using Pique.

#Purpose

The sorting node is a singleton module within the Pique architecture, which runs periodically to generate a new set of
data which shall be displayed on the front-end.

#Responsibilities

The sorting node is responsible for parsing all posts gathered, creating a popularity score for each post 
based on the meta-data gathered, and sorting posts into particular bins based on popularity, change of popularity over
time (popularity velocity), and by specific hashtags.

#Timing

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

Note that the user request initiates the interaction between a Controller and the Data Access class, and that this 
request can occur asynchronously from the rest of the process described. The data that is returned during this process
is always the most recently created collection of objects to be displayed. In the case that there is no information to
be displayed (sorting node has not yet successfully run), an empty data set is returned, and the Controller is then
responsible for informing the user of this particular state.

The relationships between the Sorting Node, Data collectors, Data Storage, and the overarching Content Controller class
is displayed in the following class diagram:

[![](http://i.imgur.com/cCxtsGd.png)](http://i.imgur.com/cCxtsGd.png)

#Implementation

The sorting node's current functionalities are shown in the following class diagram:

[![](http://i.imgur.com/cCxtsGd.png)](http://i.imgur.com/cCxtsGd.png)

These methods allow the sorting node to obtain data gathered by the collectors, process it in different ways according 
to how we would like to present it to the user, and prepare the data for display on the front-end.

##Filtering

The sorting node provides some filtering above that which is performed by the data collectors.

###Low Popularity

If a posts scores below a certain threshold of popularity score, as determined by the sorting node, it will not be 
displayed along top posts.

###Similarity

If a collection of more than one posts is deemed too similar, superfluous posts are removed to streamline the user's
interaction with Pique. The popularity score of the remaining posts may be adjusted to account for its apparent popularity.

We plan on using a [Jaccard index](https://en.wikipedia.org/wiki/Jaccard_index) to determine similarity between specific
fields within a post.

#Design Changes and Rationale
* _Mon. Nov. 3_: In order to save the sorting algorithm extra trouble of filtering posts that do not fit the description
of what Pique should display to the user (not top content, not trending), a notion of a pre-filter within the data
collection classes has been added.
