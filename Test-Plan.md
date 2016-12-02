# Introduction

Pique is an automated engine for gathering, sorting, and displaying trending web content. It is designed to streamline 
content consumption, allowing users to access top and trending content from multiple social media platforms quickly.

Content is queried from multiple sources and streamed into a Redis data queue, sorted by their source location. Each 
post is assessed based on the number of different types of interactions, such as likes, comments and shares and given a 
"popularity score". The posts from different all sources are then sorted according to their popularity scores and 
velocity (the change in their score over time) and placed back in a different Redis queue, in order and ready for 
consumption. The front end is accessed as a web app and simply sends GET requests to our back end which serve up the 
data from the appropriate queue.

##

# Verification Strategy

Our product is being developed to meet a perceived need based on our understanding of the way that many users interact 
with social media. This is the need to be able to quickly view the most relevant (top, trending, or hashtag-related) 
posts on social media at that moment. In order to ensure that our product is actually meeting this need for the users, 
we will need to get regular feedback from our targeted user base regarding the usability and helpfulness of our product. 
This will include feedback on the content we're providing (is it the content they want to see) as well as how easy and 
intuitive our site is to use.

Our user base is anyone who uses social media, so an easy way for us to get feedback will be to ask our friends and 
classmates to look at our product and see what they say. Since we want to get feedback regularly and early in the 
development process, there are many stages at which we will seek this feedback:

1. At the beginning: when we tell them about our idea for the product and how it will work, do people think that this 
is something they would use? Which social media sites would they like to see posts from on our site? Is there an 
existing service that meets this need, and what do they like about that particular product?

1. With mock-ups: do they like the way the website looks? Do they understand how they would navigate the site naturally, 
or do they need instructions on how to navigate the site?

1. With an initial UI prototype: is it easy to understand the content they're seeing? Is anything confusing to them? Are 
the main features of our product (searching between top, trending, and hashtag-related posts) immediately obvious to 
them when they go to the site?

1. With the full product: is the content relevant to what they want to see? Is there a good mix of content that they're 
interested in? Is anything missing?

Hopefully receiving and using this feedback from our targeted user base during development will ensure that our final 
product is successful at meeting the needs of social media users.

##

# Non-functional Testing & Results

A list of the Pique's non-functional requirements, as outlined in our Requirements &amp; Use Cases document is listed 
below, followed by a test plan to address each.

## Performance Requirements

1. Pique must provide users with content access at a lower latency (from content creation to consumption) than accessing 
each individual social media site for the same trending content

2. Pique must be significantly easier to use than browsing multiple social media sites simultaneously

3. Database Access Object must respond to all queries within 0.1 seconds during normal operation

4. The Pique landing page must respond and load within 0.5 seconds of a request, barring latency due to legacy client 
hardware

5. The Pique data cache must not exceed a reasonable storage limit

Performance requirements by nature are dissimilar from pass/fail unit test scenarios and are not quantifiable in the 
same way. We feel that trying to constrain subjective or scale outputs such as those described above to Bernoulli Trial 
cases is counter productive and have therefore elected to describe them in a different way.

Our first two performance requirements are subjective goals dealing with ease of use and user experience. That is, users 
must feel as though our product is easier to use and that they gain some sort of benefit of using it. Therefore the 
testing procedure for these is similar to steps 2-4 of the verification strategy outlined above. We can gather 
information from a few different types of scenarios, document the results, and use them to optimize our product to 
meet the goals.

| Scenario | Reasoning | Outcome Notes |
| --- | --- | --- |
| Full walkthrough of product | Gathers feedback on **missing** desired features |   |
| Guided walkthrough of product | Gathers feedback on **difficult to use or find** features |   |
| "Hands off" demo (let users walk themselves through the product) | Gathers feedback on **ease of learning** the product. |   |

The remaining three non-functional requirements are purely related to the desired performance of the system. While real 
goals, the product can not be written off as working or not working based on their results, unlike pass/fail 
functionality tests. Rather, following the adage "First we make it work, then we make it beautiful, then we make it 
fast"; we test a complete and correct system to see if it meets our performance goals, and make decisions based on the 
results. For these goals we will do iterations upon our completed product, following a format similar to as follows:

| Iteration | Data Access (ms) | Page load time (ms) | Cache Size (MB) | Other Goals (unit) |
| --- | --- | --- | --- | --- |
| 1 | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: |
| 2 | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: |
| ... | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: |
| n | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: | Worst:Best:Avg: |

Where upon iteration n we have decided that our performance either meets our goals or cannot reasonably be improved 
further within the project budget constraints.

## Software Quality Attributes

1. We will need to keep in mind adaptability for adding future media sources that Pique will pull from, or removal of 
existing social media sources from Pique's lineup

2. The Pique landing page will remain available 99% of the time during operation

3. Pique source code will remain fully tested and maintainable with every release, ensured via peer code and test suite 
review

4. Pique source code will remain intrinsically portable on the JVM

Although media source adaptability was addressed in the system design, we will need to ensure that the system remains 
adaptable throughout Pique's iterative development lifecycle. This is addressed both with a well-documented design 
process (so that a developer or tester knows to maintain adaptability), and an intensive version control workflow and 
code review process (to ensure that one developer's implementation does not break from this design), which is detailed 
below.

We've decided to maintain a feature branch version control workflow throughout Pique development. This allows us to 
deter defects from reaching the master branch, and encourages frequent testing and code review.

An invariant of our particular process is that not one developer can commit code directly to master. The developer must 
create a feature branch off master, and then create a pull request to merge changes into master. Before the pull request 
can be merged, however, the feature branch must be up to date with master, be reviewed and approved by a peer, and pass 
all tests in the automated test suite.
 
![](http://www.rahulpnath.com/images/git_featurebranch_workflow.png)
From https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow

While the application will be intrinsically portable on the Java Virtual Machine, the development, automated build 
process, and system tests we've planned will ensure that Pique can successfully run on a multitude of machines, 
including workstations, dedicated servers, and temporary virtual machines.



# Functional Testing Strategy

Throughout development, we will perform unit, integration, and system tests. Testing tools provided within the Play 
framework allow us to create integration tests to run alongside unit tests, all of which will be run as part of our 
deployment test suite. This test suite can be run manually within a development environment, but will also be run with 
each push to our remote Github repository on all branches, and when a pull request is made to pull a branch into 
master in pursuit of Continuous Integration.

At least once a week, the latest master build will be deployed to a remote test environment, on which we will perform 
longer-term system tests. A fully documented load test at production scale will be performed before release, so that we 
can understand the limits of our system within the particular production environment.

## Testing Approach

In order to improve software testability, Pique software is designed and developed with the SOCK model for testability 
in mind. The SOCK model is defined as follows:

- **S**imple: Simple components and applications are easier (and less expensive) to test.
- **O**bservable:  Visibility of internal structures and data allows tests to determine accurately whether a test passes 
or fails.
- **C**ontrol:  If an application has thresholds, the ability to set and reset those thresholds makes testing easier.
- **K**nowledge: By referring to documentation (specifications, Help files, and so forth), the tester can ensure that 
results are correct

From _"How we Test Software at Microsoft"_, Page, Johnston, and Rollison

Following this model will ensure that Pique testing is simple, streamlined, that testers create meaningful tests, and 
that we receive the maximum value from our testing procedure as a result.

Test cases will be created using a medley of functional test methods, including equivalence class partitioning, boundary 
value analysis, and combinatorial analysis wherever appropriate. Equivalence class partitioning allows us to break down 
a large number of potential tests into a subset of meaningful test cases with the same amount of coverage, reducing test 
redundancy. Boundary value analysis will help us to understand whether methods handle edge cases correctly; we will 
stick to the 3\*(BC) model — in which each boundary, as well as its left and right neighbors are all tested — wherever 
possible. In the case that a method has multiple inputs, combinatorial analysis will allow us to pair down test inputs 
so that we maintain a manageable number of non-redundant test cases.

## Bug Tracking

In order to streamline development efforts, bugs will be tracked as issues within the Pique Github repository. Bugs are 
evaluated on two criteria: severity and priority, each with four distinct levels, defined as follows:

| **Severity** |   | **Priority** |   |
| --- | --- | --- | --- |
| Critical | All is lost. This bug breaks everything. | Urgent | This bug needs to be fixed. Yesterday. |
| Major | The system _technically_ operates with this defect, but remains unusable in some major facet. | High | This defect must be resolved as soon as possible. |
| Minor | This defect affects minor functionality, and is relatively simple to fix | Medium | This can be fixed throughout the regular course of development. |
| Trivial | This issue does not affect functionality whatsoever, merely an inconvenience or light cosmetic change. | Low | This defect should be resolved, but can be deferred until higher priority work is completed. |

Normally (but not always) higher severity defects will correspond to higher priority, and vice versa.

Tasks and issues throughout Pique development is tracked using Github's internal issue tracker. When a task is 
completed, the issue is tagged in the pull request. Another team member will review the code in the pull request for 
various criteria, including the fulfillment of each issue tagged. Once the pull request is approved, and all unit tests 
pass, the feature branch can then be merged into the master branch. This will automatically close the associated issues. 
If the issues are not tagged, the reviewer will close the issue manually.

##

# Adequacy Criterion

Testing of a component evolves as follows:

1. Unit test the individual component
2. Integration test the component with each component with which it interacts
3. Test the component as part of the whole system

1. Unit Testing
  1. Each method should have at least one test for a reasonable input, and one for each edge case input
  2. Negative cases are tested at this level
2. Integration Testing
  1. Each behavioural interaction (determined by specifications) is tested, once for a reasonable input and once for 
  each edge case
3. System Testing
  1. Each use case path through the system has an automated test that mimics the UI requests to the backend
  2. Each use case path is tested end to end driven by actual UI interactions by manual testing
    1. A written guide should be produced that is designed to mimic the automated system tests substituting the mimicked 
    UI actions for actual UI actions
    2. Manual testing should follow the guide systematically and results documented, as to be repeatable and verifiable

##Rationale

The testing adequacy criterion were designed to maximize the efficiency and capabilities of testing at each level. Unit 
testing is the quickest and should be done as to ensure a class behaves correctly for all reasonable or reasonably 
predicted edge case inputs. Once this is complete, we can test interactions between components to ensure they interact 
as we expect, according to their specifications. That is, we ensure that the components are not just functional, but 
correctly functional. Finally, once all this is complete we run system tests which imitate use case paths through the 
system in two ways. The automated component will not use the UI, but imitate the requests it would send in code. The 
one and only manual component of our testing is the one that involves our UI, testing that it behaves the same way as 
the automated tests that mimic its behaviour. The reason that we chose to do this is that the comparative cost for the 
overhead of a UI test framework and code writing (and its inherent fickleness) versus the benefit on our simple UI was 
deemed unrewarding.

# Test Cases & Results

As a complete set of passing unit tests is required for a feature branch to be pulled into master, all unit tests are 
passing.

## API Testing

These tests will check that our APIs are correctly getting data.

Getting Content from Reddit

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Can authenticate | Oauth credentials | Authentication successful |   |   |   |
| 2 | Can retrieve bulk content | N/A | Content is retrieved and parsed into our format |   |   |   |
| 3 | Can store content retrieved | N/A | Posts are successfully added into the data tier |   |   |   |
| 4 | Can request certain post | Post ID | Post is retrieved |   |   |   |

Getting Content from Twitter

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Can authenticate | Oauth credentials | Authentication successful |   |   |   |
| 2 | Can retrieve bulk content | N/A | Content is retrieved and parsed into our format |   |   |   |
| 3 | Can store content retrieved | N/A | Posts are successfully added into the data tier |   |   |   |
| 4 | Can request certain post | Post ID | Post is retrieved |   |   |   |

Getting Content from Imgur

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Can authenticate | Oauth credentials | Authentication successful |   |   |   |
| 2 | Can retrieve bulk content | N/A | Content is retrieved and parsed into our format |   |   |   |
| 3 | Can store content retrieved | N/A | Posts are successfully added into the data tier |   |   |   |
| 4 | Can request certain post | Post ID | Post is retrieved |   |   |   |



## Testing for Sorting Posts

These tests will check that the data we get from our APIs is getting correctly sorted into Redis queues.

Identifying and Sorting Top Posts

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Data from multiple sources is sorted correctly according to score | Posts to be sorted | Posts are sorted in descending order by popularity score |   |   |   |
| 2 | Sorted data is stored back in the data tier | Posts to store | The posts are put correctly back into the data tier |   |   |   |

Identifying and Sorting Trending Posts

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Data from multiple sources is sorted correctly according to velocity | Posted to be sorted | Posts are sorted in descending order by popularity velocity |   |   |   |
| 2 | Sorted data is stored back in the data tier | Posts to store | The posts are put correctly back into the data tier |   |   |   |


Identifying and Sorting Posts containing Top Hashtags

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Find posts with hashtag | Hashtag | All posts in the data tier that contain that hashtag are returned |   |   |   |

Identifying and Sorting Top Hashtags

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Identify hashtag trends | List of Posts | The top X hashtags are identified |   |   |   |
| 2 | Get top posts for a hashtag | Hashtag | The top posts with that hashtag are returned |   |   |   |
| 3 | Get trending posts for a hashtag | Hashtag | The most trending posts with that hashtag are returned |   |   |   |


Calculating Popularity Score

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Calculate popularity score of post and rebuild | Post with no popularity score | Post has been rebuilt, now with popularity score field | Post has been rebuilt, now with popularity score field | P |   |
| 2 | Calculate popularity score of post past lower score bound | Post with negative sum of comments, likes, shares | Post has been rebuilt, now with popularity score bounded to 0 | Post has been rebuilt, now with popularity score bounded to 0 | P |  |
| 3 | Calculate popularity score of post at lower bound | Post with zero sum of comments, likes, shares | Post has been rebuilt, now with popularity score of 0 | Post has been rebuilt, now with popularity score of 0 | P |  |
| 4 | Calculate popularity score of post near lower bound | Post with near zero sum of comments, likes, shares | Post has been rebuilt, now with positive popularity score near 0 | Post has been rebuilt, now with positive popularity score near 0  | P |  |
| 5 | Calculate popularity score of post past upper bound | Post with comments, likes, shares, all set to integer max value | Post has been rebuilt, now with popularity score bounded to integer max value | Post has been rebuilt, now with popularity score bounded to integer max value | P |  |
| 6 | Calculate popularity score of all posts in list | List of posts without popularity scores | Each post has been rebuilt, now with a popularity score | Each post has been rebuilt, now with a popularity score | P |  |
| 7 | Calculate popularity score of all posts in empty list | empty list of posts | empty list of posts | empty list of posts | P |  |


Preparing data for use by or produced from sorter classes

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Prepare postList from list of posts | list of posts | List of posts is converted to postList object | List of posts is converted to postList object | P |  |
| 2 | Prepare postList from empty list of posts | empty list of posts | Empty list of posts is converted to empty postList object | Empty list of posts is converted to empty postList object | P |  |
| 3 | Prepare pages from list of posts | list of posts with size greater than the number of posts in a page | List of posts is partitioned into (size / num posts per page) + 1 postList objects, in order | List of posts is partitioned into (size / num posts per page) + 1 postList objects, in order | P |  |
| 4 | Prepare pages from empty list of posts | empty list of posts | empty list posts is converted to empty list of postlists | empty list posts is converted to empty list of postlists | P |  |
| 5 | Expand pages into list of posts | list of postLists | List of postLists is converted to single list of posts, in order | List of postLists is converted to single list of posts, in order | P |  |
| 6 | Expand empty list of pages into list of posts | empty list of postLists | empty list of postlists is converted to empty list of posts | empty list of postlists is converted to empty list of posts | P |  |

## Testing for Storing Data

These tests will check that our post data is getting correctly stored to and served from Redis and its in-memory variant.

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |
| 6 |  |  |  |  |  |  |
| 7 |  |  |  |  |  |  |
| 8 |  |  |  |  |  |  |


## Testing for Parsing and Displaying Data

These tests will check that our post data is getting correctly received from Redis and displayed on the webpage.

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Posts are correctly retrieved | N/A | Post object is correctly retrieved |   |   |   |
| 2 | Posts are correctly parsed | N/A | A parsed object's fields are all correct |   |   |   |

## UI Testing

These tests will check that our UI is working correctly.

| Test # | Purpose | Input | Expected | Actual | P/F | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Clicking on a post opens expanded view | Click on post | The post opens in expanded view |   |   |   |
| 2 | Can click a hashtag to see more of that topic | Click on hashtag | Posts matching that particular hashtag are now shown |   |   |   |
| 3 | Can search a hashtag to see more of that topic | Search a tag in the search bar | Posts matching that particular hashtag are now shown |   |   |   |
| 4 | Can sort by top scoring | Click "Top" | Posts are shown and ordered in decreasing popularity score |   |   |   |
| 5 | Can sort by fastest rising score | Click "Trending" | Posts are shown and ordered in decreasing popularity velocity |   |   |   |
