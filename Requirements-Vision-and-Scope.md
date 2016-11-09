#Requirements, Vision, and Scope

##Product Vision Statement

###Motivation / Opportunity 
The Pique web application will be an automated engine for trending web content, 
displaying the top content across several platforms in one space. Pique will save users time and the users will know 
that they are able to keep up with the current trending content from platforms on which they may not be active 
(Facebook, Twitter, etc.) with minimal latency. This will be highly desirable as more and more social media platforms 
emerge and it becomes time consuming to keep up with them all individually.

####Problem Statement

| The problem of | Popular and trending content across several sites being difficult to access and time consuming to keep up with |
| --- | --- |
| affects | Millennials, Internet users |
| the impact of which is | Wasted time and disinterest from seeing repeated content |
| a successful solution would be | A web or mobile application that automatically aggregates popular and rapidly trending content and displays it in a collective space. |

###Product Position Statement

| For | Social media consumers |
| --- | --- |
| Who | Browse the Internet for stimulating content |
| Our System | Is all software |
| That | Pulls trending content from social sites through APIs and displays it |
| Unlike | Hootsuite, Flipboard |
| Our Product | Provides trending content from social media on aggregate; not just that which pertains to a particular brand (as Hootsuite does), and more than just trending news stories (as Flipboard does). |

####Users 
Social media users who want to easily and quickly view the top trending public content each day across all major social 
media sites. They will be expecting a simple interface where you can immediately view the content, without having to 
navigate to different places.

####Feature List

* Top and Trending public posts from Facebook
    * Top = most likes/shares/views
    * Trending = quickly gaining likes/shares/views
* Top and Trending public posts from Twitter
* Potentially top and trending public posts on Imgur, Reddit, and Instagram
* Ability to sort by &quot;hashtags&quot; to view other top content with that same tag
* Filtering to remove too many repeated posts

####Constraints

* Pique must use open-source libraries
* Pique must operate affordably
* Pique must be easily deployable and fully configurable; this will enable us to use both local machines and 
industry-standard virtual machines such as an Amazon Web Services EC2 instance to host the application throughout development.
* Pique must use publicly available API endpoints from a subset of major social media services, and is subject to the 
limitations set by each of these APIs.

####Scope and Limitations

* Features Included:
    * (see feature list)
*  Features not Included:
    * Native Mobile Application (web page only)
    * User login accounts, which means no personalized content (everyone sees the same thing)
    * The &quot;social&quot; part of social media where you&#39;re sharing and interacting with other people (will be viewing only)

####Assumptions and Dependencies

* We are able to poll each of the selected services for sufficient content and supporting data pertaining to said 
content so that we may formulate a scoring algorithm.
* Major browsers will remain compatible with the product (and vice versa) for the duration of its operational lifespan.
* Social media sources will remain responsive throughout the vast majority of the product&#39;s operational lifespan.

##Use Cases

###Use Case 1:

* **Identification** : Use case 1: _Find Top Stories_

* **Primary Actor** : A web user who wants to view the top stories (stories with the most likes or shares) from social media sites

* **Stakeholders and Interests** : This would impact all developers and customers of this product, as this is one the main functionality of Pique.

* **Preconditions** : None

* **Postconditions** : After this use case, the main page of the website will display the current top stories from social media sites

* **Main Success Scenario** :
    1. The user accesses main page
    2. Previews of top stories are displayed on the web page

* **Extensions and Alternative Flows** :
    * The user Reads a Story (extension)
    * The user Finds Trending Stories (extension)
    * The user Finds Related Stories (extension)

* **Open Issues** : None

###Use Case 2:

* **Identification** : Use case 2: _Read a Story_

* **Primary Actor** : A web user who wants to read a story previewed on the web page

* **Stakeholders and Interests** : This would impact all developers and customers of this product, as this is one of the main functionalities of Pique

* **Preconditions** : Use case 1 (Find Top Stories)

* **Postconditions** : After this use case, the main page of the website will have been re-arranged so that the selected story is expanded

* **Main Success Scenario** :
    1. The user opens a story that they want to read in full
    2. The story expands on the page and all other stories below it are moved down to accommodate this

* **Extensions and Alternative Flows** :
    *  The user Finds Trending Stories (extension)
    *  The user Finds Related Stories (extension)

* **Open Issues** : None

###Use Case 3:

* **Identification** : Use Case 3: _Find Trending Stories_

* **Primary Actor** : A web user who wants to view trending social media stories (stories that are gaining likes or shares quickly)

* **Stakeholders and Interests** : This would impact all developers and customers of this product, because this is one of the core functionalities of Pique.

* **Preconditions** : Use case 1 (Find Top Stories)

* **Postconditions** : After this use case, the main page of the website will show trending stories instead of top stories.

* **Main Success Scenario** :
    1. The user accesses &quot;Sort by Trending&quot; from the page menu bar
    2. Current trending stories populate in place of the previously displayed content

* **Extensions and Alternative Flows** :
    * The user Finds Related Stories (extension)
    * The user Reads a Story (extension)

* **Open Issues** : None

###Use Case 4:

* **Identification** : Use Case 4: _Find Related Stories_

* **Primary Actor** : A web user who wants to view all top or trending stories that have a specific hashtag

* **Stakeholders and Interests** : This would impact all developers and customers of this product. It&#39;s possible that not all users will use this functionality, but likely most of them will.

* **Preconditions** : Use case 1 (Find Top Stories)

* **Postconditions** : After this use case, the page will display top and trending stories that contain the targeted hashtag.

* **Main Success Scenario** :
    1. The user targets one of the hashtags contained in a story
    2. The web page displays all stories with that hashtag in place of the previously displayed content.

* **Extensions and Alternative Flows** :
    * The user Finds Trending Stories (extension)
    * The user Reads a Story (extension)

* **Open Issues** : None

##Non-Functional Requirements

###**Performance Requirements** :

* Pique must provide users with content access at a lower latency (from content creation to consumption) than accessing each individual social media site for the same trending content
* Pique must be significantly easier to use than browsing multiple social media sites simultaneously
* Database Access Object must respond to all queries within 0.1 seconds during normal operation
* The Pique landing page must respond and load within 0.5 seconds of a request, barring latency due to legacy client hardware
* The Pique data cache must not exceed a reasonable storage limit

**Software Quality Attributes** :

* We will need to keep in mind adaptability for adding future media sources that Pique will pull from, or removal of existing social media sources from Pique&#39;s lineup
* The Pique landing page will remain available 99% of the time during operation
* Pique source code will remain fully tested and maintainable with every release, ensured via peer code and test suite review
* Pique source code will remain intrinsically portable on the JVM