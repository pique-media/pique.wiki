# Setting up Play Framework

Visit the [Play Installation page](https://www.playframework.com/documentation/2.5.x/Installing) and follow the instructions detailed there. 
Don't forget to add the executable to your path!

If you haven't already, [clone the Pique source code](https://github.com/edolinsky/pique). You should then be able to 
start your local instance of Pique by executing `activator run` in the pique-java directory.

# Environment Variables

Environment variables are used for configuring data storage, external API access for data sources, and other things we
need to configure, but don't necessarily want to display on our public repository. If you need them (for grading of this
project, for example) and we haven't supplied them, please ask!

Expected environment variables can be found in the static class `app.services.PublicConstants`.
