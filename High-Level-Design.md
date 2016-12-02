# Introduction

We plan to develop Pique as an application that social media consumers can use to access top and trending content from 
multiple sources with minimal latency in one simply executed session. This requires a well-designed, visually pleasing 
front-end, and a highly efficient back-end.

This document outlines the architecture and high-level design of the Pique system.

# System Architecture and Rationale

The Pique system architecture is based on the Model View Controller Application model, where the data within the model 
is populated asynchronously by a Pipe and Filter sub-architecture.

**Filter:** Transforms the data it receives and hands the filtered data off to the next component

**Pipe:** Transfers data between components

**Model:** Manages data and system interaction logic

**View:** Displays output representation of data

**Controller:** Processes input and translates into commands for either the model or view

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/200px-MVC-Process.svg.png)
[Image source](https://en.wikipedia.org/wiki/User:RegisFrey)

https://developer.chrome.com/apps/app_frameworks

https://msdn.microsoft.com/en-us/library/dn568100.aspx_

## Overview

The major components of our system are as follows:
1. Website to display top and trending social media posts
2. Backend that organizes the posts and serves curated content
3. Data cache to hold streams of recent post data and queues of sorted data
4. Data collectors that gather posts from major social media sites via their APIs (Twitter, Reddit, Imgur, etc.)


## Components
### Play   
_https://www.playframework.com/_

The web application is built using Play, an open source web application framework for Java and Scala. It is built on 
top of Akka, a framework built around using high level abstractions and having high fault tolerance. Play extends this 
to the web application domain to focus on making lightweight and stateless web applications that are easily changeable 
and adaptable. Play features RESTful API hosting, website templating in Scala (via the Twirl Template Engine), MVC 
application model, and _"services"_ Play's version of always-on worker processes.

### Redis  
_http://redis.io/_

Redis is an open-source on-memory data structure store, which can be used as a database, cache, or message store. It 
supports automatic eviction (Least Recently Used), persistence to disk, automatic failover, keys with limited 
time-to-live, multiple queue streams, and the ability to publish or subscribe to specific streams. Open-source libraries 
exist to interface with Redis in multiple languages, including Java and Scala.

### External APIs 
_https://api.imgur.com/_        _https://dev.twitter.com/rest/public_       _https://www.reddit.com/dev/api/_

The data for our system is provided by other social media applications such as Imgur, Reddi, and Twitter. APIs for these 
platforms tend are RESTful interfaces that allow us to query for publicly available posts and their related information. 
Other additional social media sources may have non-REST APIs and should be supported by our system's generic types 
if needed.

### Bootstrap  
_http://getbootstrap.com/_

Bootstrap is a front-end framework for HTTP, CSS, and JavaScript designed to streamline front-end development. It boasts 
dynamically adjusted layout, making web applications responsive to the client device&#39;s characteristics.

### Amazon Web Services (AWS)
_https://aws.amazon.com/_

Amazon Web Services provides a variety of cloud-based services to fulfill a variety of computing needs. We'll be using 
AWS' Elastic Beanstalk application hosting service. This will allow us to host Pique on a remote server for use by all 
users. Elastic Beanstalk also provides one-step deployment, which we can combine with Play's one-step build process for 
easy deployment to production.

# Data

Pique operates on a single non-relational set of individual data entities, and thus maintains a simple 
Entity-Relationship model, as follows:

![](http://i.imgur.com/u0M1peV.png)

The non-relational nature of Redis allows for any Post entity to be stored in one or more channels of data, as we see 
fit. More information about the structure of these data channels is found in "Detailed Design." A unique 
identifier will be associated with each entity.

Since a Post entity could come from any one of Twitter, Reddit, or Imgur,  we shall use 
'likes,' 'shares,' and 'comments' as generic terms for user interactions with a post, even though — for example — on 
Twitter they may be called "favorites," "retweets," and "comments" instead.

Posts that have been gathered but not yet stored will not yet contain a popularity score or popularity velocity. The 
number of comments, shares, likes, and timestamp (of content creation) will be used to create a popularity score, which 
will allow us to sort top posts. Evaluating a post's popularity score over time will yield a popularity velocity, 
which can be used to sort trending posts.

Sorted Posts containing popular hashtags will be cached separately by hashtag, allowing users to search for posts by 
hashtag.

The remaining information contained in a Post entity will be used by the front-end to display the content and related 
information of the post among other posts.

In order to serve data to the front end, Posts to be displayed on the front end will be stored in a PostList entity,
which is simply a list of PostLists. This allows for a very simple paging mechanism when displaying continuous data.

##Protocol Buffers (Protobufs) 
_https://developers.google.com/protocol-buffers/_

Protocol Buffers is a method of serializing structured data, developed by Google, designed to be smaller and faster than 
XML. Extensible data structures are converted to binary data streams, allowing for minimal required storage and fast 
transmission between components. Post entities will be stored in protobuf format throughout the Pique system.



Pique takes most of its design from the Model-View-Controller design pattern, but also makes use of singletons, templates,
builders, observers, data access objects, and possibly some others we may have forgotten about.

#Medium-Grade Design

This section outlines the details of each component of the Pique architecture in more detail. For an even more detailed
design of specific components, see the corresponding **Detailed Design** section.

##Class Diagram

The class diagram for our system is shown here:

[![](http://i.imgur.com/JyxIknB.jpg)](http://i.imgur.com/JyxIknB.jpg)

\*\* _This will be extended with the implementation of additional features_

##Components

A description of how each component will fit into the system, and some information about its responsibilities within the
Pique architecture.

###Data Consumer

There will be a class that will communicate with each of the external social media APIs to fetch new data. We are 
planning on implementing basic functionality to consume content from Twitter, Reddit, and Imgur, but a general class 
structure will allow us to extend to other services in the future.

###Redis

A server running Redis will be used for two different data store models within the Pique architecture, as follows:

* **Post Stream:** A server running Redis will store newly found content in a set of queues, each corresponding 
to a source site.
* **Content Display Queue:** A set of posts sorted by popularity index or trending index, to be generated by the 
sorting node.

###Sorting Node

A Play framework service which pulls posts from multiple post streams and evaluates content based on similarity and 
available popularity metrics, or by a specific hashtag keyword.

###Backend API

A simple RESTful API to mediate between the front-end and Redis server and fetch post data when 
requested. This is provided through the Play framework.

###Website UI

This class will contain the main UI that will display the posts, and let the user sort them according to three specific 
views: top, trending, or hashtag.

#Detailed Data Flow Diagram

The following diagram shows the flow of data — both requests and data entities — throughout the Pique architecture.

![](http://i.imgur.com/eT2czpI.png)

#GUI

The user interface is built using Scala-based HTML Templates, using the Twirl Template Engine (which is built into the 
Play Framework), and uses the Bootstrap Framework.

##Basic Feed View

This is the view the user will see upon loading the landing page.

![](http://i.imgur.com/9bbWLS4.png)

Top content will be displayed by default, but the user can toggle between &#39;Top&#39; and &#39;Trending&#39; content 
by clicking the respective fields at the top right hand menu bar, or search for specific hashtags in the search bar. 
A scrolling list of top hashtags is displayed to the left of these options, and can be clicked to load content 
containing the particular hashtag.


##Expanded Posts View

When a user clicks on a post to access it in more detail, the post expands on the right hand side of the window, and 
the remaining content is compressed to the left hand side of the window, as below:

![](http://i.imgur.com/G5dp9zH.png)

#Validation

Validation is baked into every stage of the Pique engineering process. All documents created, design plans, and 
implementations are peer-reviewed before a preliminary release and at every iteration. During this review process,
the content developed is compared to the requirements of the user, as well as the requirements we have set out for the
system in our *Requirements Vision and Scope* Document.

When unsure about a particular design decision, we will verify our choices with potential users of the product, or 
technical peers depending on the nature of the problem.

As Pique development is iterative, prototypes will be produced throughout development. We can leverage these prototypes
to test our design decisions with the user.

Pique development follows a fairly strict feature branch workflow, with peer reviews at multiple steps of design and 
implementation. For more information about this process, see the *Test Plan* document.


#Design Changes and Rationale
* _Sun. Oct. 20_: Validation Section added
* _Mon. Oct. 28_: Notion of PostList Entities added to aid in protobuf deserialization on the front-end. (Protobuf 
serialization later switched to JSON, but PostList Entities will still be used as a paging mechanism for the front end.)
* _Tue. Nov 1_: Reference to workflow specification in Test Plan Document
* _Wed. Nov. 9_: Added updated class diagram



* See each of the **Detailed Design** Documents for more information about our design changes, and why we made those
particular changes.
