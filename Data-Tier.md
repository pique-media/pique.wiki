#Pique Data Tier

This page outlines how we've chosen to store and transmit data throughout the Pique architecture.

From the start, we knew we needed to be able to store a large amount of data, and that we needed to access it very quickly. Since Pique's goal is based around getting trending content to the user quickly, we found that we could take some liberties with data persistence. It's also not the end of the world if we lose some data; if it's important, pique will see it again.

##Protocol Buffers

[Protocol buffers](https://developers.google.com/protocol-buffers/), or protobufs, are an extensible mechanism for serializing structured data, designed by developers at Google. Just like XML or JSON, data can be stored in an extensible structured format. However, unlike XML or JSON, protobufs are serialized into an array of bits, making them incredibly small. This makes protocol buffers perfect for Pique, as they are light on storage, and can be transmitted very quickly.

###How we use Protobufs

Pique uses two different, but very closely related classes of protocol buffers. Each post gathered contains a particular set of data, which must be stored. We've created the aptly named **post** entity to store such information for each post, contained in its own buffer.

Pique needs a way of sending these posts to the user's browser. Unfortunately, protobuf parsing tools can't distinguish between individual elements in a bit stream, so the simplest way is to construct a second protobuf type, which contains a list of *post* entities, which we've called **postlists**. Below is a diagram showing the relationship between the two, and the type of data we've chosen to store in a **post**.
![](http://i.imgur.com/GDuuVTI.png)

##Redis
Data is really cool. Fast data is even cooler. [Redis](http://redis.io/) is a **data cache** _(not database)_ that allows for blazingly fast data access, and what we've chosen to use to cache our data in Pique.

Redis is fast mostly because it is implemented to use a computer's memory, not its hard drive. It operates on a key-value store, much like a dictionary, with a few extra features, like data expiry, automatic failover, and optional persistence to disk. Redis' keys map to lists of values by default, as shown below.
![](http://i.imgur.com/SJmnteJ.png)

###How we use Redis

Redis is used in 2 ways within Pique. One is essentially a set of first-in first-out (FIFO) queues, and the other is a set of stacks where nothing really gets popped off the top of the stack, and stuff disappears periodically from the bottom of the stack (but we want that to happen).

First up, the queues. When data is gathered from social media sites, a **post** is created loaded into a particular queue associated with the source. The source name (prefixed by our selected source namespace) serves as the key within Redis, and the value list formulates the queue. The sorting node then consumes the posts off the other end of the queue, as shown below.
![](http://i.imgur.com/Cj2Fb9P.png)
It's important to note that the set of source content queues is arbitrarily large, and that _facebook_, _twitter_, and _reddit_ are used here for example.

The sorting node creates **postList** entities, which end up being the list of content the viewer sees at the front-end. Each **postList** is loaded into the _front_ of the list corresponding to a particular Redis key (again, with a particular namespace prefix), so that the controllers always access the most recent content. The oldest **postList** in a particular key-value list expires when the list reaches a certain size.
![](http://i.imgur.com/Mv4aD9a.png)