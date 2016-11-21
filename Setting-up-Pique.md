# Cloning the Pique Repo

Clone the master branch (or, if you're feeling particularly adventurous, clone a feature branch) at [The Pique Repository](https://github.com/pique-media/pique)
using git.

# Setting up Play Framework

Visit the [Play Installation page](https://www.playframework.com/documentation/2.5.x/Installing) and follow the 
instructions detailed there. 
Don't forget to add the executable to your path!

If you haven't already, [clone the Pique source code](https://github.com/edolinsky/pique). You should then be able to 
start your local instance of Pique by executing `activator run` in the pique-java directory.

# Environment Variables

Environment variables are used for configuring data storage, external API access for data sources, and other things we
need to configure, but don't necessarily want to display on our public repository. If you need them (for grading of this
project, for example) and we haven't supplied them, please ask!

## Application Environment Variables

The following environment variables are required by the Pique application itself:

* `runtime_env` - setting this to `production` will result in Pique using Redis as a data store. Any other field (or
none) will result in Pique using its own 'in memory' data store.
* `twitter4j_consumerKey` - Twitter API consumer key
* `twitter4j_consumerSecret` - Twitter API consumer secret
* `twitter4j_accessToken` - Twitter API access token
* `twitter4j_accessTokenSecret` - Twitter API access secret

When using Redis, the following variables are required:

* `redis_url` - URL of Redis instance
* `redis_port` - Port at `redis_url` on which Redis is listening

## Production Environment Variables

When running Pique in a production environment (Elastic Beanstalk), the following variables are required:

* `http_port` - http port on which the load balancer listens
* `app_secret` - Secret string (can be any string, but needs to be kept private as the application is not secure if public)

## Test Environment Variables

When _testing_ Redis, the following variables are required:

* `data_source` - set to `redis` to enable Redis tests to run

# Testing Pique

Once you have the Activator tool set up, you should be able to run the tests using `activator test`. This does
require the environment variables mentioned above.

# Deploying Pique

Once you have the Activator tool set up, you should be able to create a deployable package using `activator dist` in 
your command line. This will create a zip package in the `pique/target/universal/` directory that you can upload to an
AWS ElasticBeanstalk application. This requires environment variables, as detailed in the **Environment Variables** 
section.

# Structure

Pique directory structure mainly follows the [Anatomy of a Play! Application](https://www.playframework.com/documentation/2.5.x/Anatomy). 
The application itself is located in `app`, which contains `controllers`, `models`, `filters`, and `services`, where most 
of the backend components are implemented, as well as Scala-templated HTML for display on the browser. 
`javascripts`, `stylesheets`, and `images` passed to the browser are located in `public`. Other directories of interest
are `test`, `conf`, and `logs`.
 
# Design Patterns

Play takes most of its design from the Model-View-Controller design pattern, but also makes use of singletons, templates,
builders, observers, data access objects (and possibly some others we may have forgotten about).

