Data is really cool. Fast data is even cooler. [Redis](http://redis.io/) is a _data cache_ (not database) that allows for blazingly fast data access, and what we've chosen to use to cache our data in Pique.

Redis is fast mostly because it is implemented to use a computer's memory, not its hard drive. It operates on a key-value store, much like a dictionary, with a few extra features, like data expiry, automatic failover, and optional persistence to disk. However, unlike most key-value stores, Redis' keys map to lists of values by default.

## How we use it

Redis is used in 2 ways within Pique. One is essentially a set of first-in first-out (FIFO) queues, and the other is a set of stacks where nothing really gets popped off the top of the stack, and stuff disappears periodically from the bottom of the stack (but we're ok with that).

First up, the queues. When data is gathered from social media sites, a 'post' entity is created loaded into a particular queue associated with the source. The unique identifier associated with the source serves as the key within Redis, and the value list formulates the queue. The sorting node then consumes the posts off the other end of the queue.

The sorting node creates 'postList' entities, which end up being the list of content the viewer sees at the front-end. Each postList is loaded into the _front_ of the list corresponding to a particular redis key, so that the controllers always access the most recent content. Each postList entity in a particular value list expires when the list reaches a certain size, and so the bottom of the stack is truncated every once in a while.