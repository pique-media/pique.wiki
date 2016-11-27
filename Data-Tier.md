This page outlines how we've chosen to store and transmit data throughout the Pique architecture.

From the start, we knew we needed to be able to store a large amount of data, and that we needed to access it very 
quickly. Since Pique's goal is based around getting trending content to the user quickly, we found that we could take 
some liberties with data persistence. It's also not the end of the world if we lose some data; if it's important, pique 
will see it again.

#Data Storage

Within Pique, data is stored and transferred in a relatively common format, whether in Java Object format, or serialized 
into byte arrays. The method of data storage is also abstracted, allowing us to choose the best method of storage based
on whether we are running Pique in production, test, or development environments. This section outlines our choices
of data storage and transmission throughout Pique.

##Protocol Buffers

[Protocol buffers](https://developers.google.com/protocol-buffers/), or protobufs, are an extensible mechanism for 
serializing structured data, designed by developers at Google. Just like XML or JSON, data can be stored in an 
extensible structured format. However, unlike XML or JSON, protobufs are serialized into an array of bits, making 
them incredibly small. This makes protocol buffers perfect for Pique, as they are light on storage, and can be 
transmitted very quickly.

###How we use Protobufs

Pique uses two different, but very closely related classes of protocol buffers. Each post gathered contains a particular
set of data, which must be stored. We've created the aptly named **post** entity to store such information for each post, 
contained in its own buffer.

Pique needs a way of sending these posts to the user's browser. Unfortunately, protobuf parsing tools can't distinguish 
between individual elements in a bit stream, so the simplest way is to construct a second protobuf type, which contains 
a list of **post** entities, which we've called **postlists**. Below is a diagram showing the relationship between the two, 
and the type of data we've chosen to store in a **post**.
![](http://i.imgur.com/GDuuVTI.png)

Pique uses these protocol buffers not only as a method of storage, but can also use them as serialized data served to 
the front-end or some other subsystem which needs to access the same data a user would. 

##Abstraction in Data Storage and Transmission

The implementation abstracts interaction with data stores, including the type of data that is stored. In the event that 
we decide to swap out data stores, or the method in which we store data, we would simply need to write a new class with 
the required methods to do so.

The same can be said about serialization. Pique currently serializes data to the front end in JSON format, but if we 
want to return data in protobuf binary or a different format, we simply need to edit our data-serving controllers to 
accept a new `Content-Type` header type, and add a simple serializer class to translate the stored data to the required 
data type.

###Serializer

The `Serializer` Interface provides a template for what a serializer should do. In short, it should be able to process
PostList objects, and translate them into a format for transmission to a browser or REST client. Currently, we have
two separate implementations of `Serializer`.

####BinarySerializer

Originally, we had hoped to implement the front-end in such a way that it could deserialize posts from Protobuf binary 
wire format. However, after further research into other developers' past experiences with using Protobuf for serving
front-end (and much trial and error), we have decided not to serve the front-end using Protobuf wire format at this time.
We've kept it in our implementation, as it may prove useful with further iterations of the product.

####JsonSerializer

`JsonSerializer` transforms PostLists into JavaScript Object Notation, using Google's [gson library](https://github.com/google/gson). 
JSON is a natural choice for serving a JavaScript front-end.

####Class Diagram

The following diagram shows the fields, methods, and relationships of all Serializer classes:

[![](http://i.imgur.com/1f7U8EP.png)](http://i.imgur.com/1f7U8EP.png)

##Redis
Data is really cool. Fast data is even cooler. [Redis](http://redis.io/) is a **data cache** _(not database)_ that 
allows for blazingly fast data access, and what we've chosen to use to cache our data in Pique.

Redis is fast mostly because it is implemented to use a computer's memory, not its hard drive. It operates on a 
key-value store, much like a dictionary, with a few extra features, like data expiry, automatic failover, and optional 
persistence to disk. Redis' keys map to lists of values by default, as shown below.

![](http://i.imgur.com/SJmnteJ.png)

##How we use the Data Tier

The Data Tier is used in two ways within Pique. One is essentially a set of first-in first-out (FIFO) queues, 
and the other is a set of stacks where nothing really gets popped off the top of the stack, and PostLists disappear 
periodically from the bottom of the stack (but we want that to happen).

First up, the queues. When data is gathered from social media sites, a **post** is created loaded into a particular 
queue associated with the source. The source name (prefixed by our selected source namespace) serves as the key within 
Redis, and the value list formulates the queue. The sorting node then consumes the posts off the other end of the queue, 
as shown below.
![](http://i.imgur.com/Cj2Fb9P.png)
It's important to note that the set of source content queues is arbitrarily large, and that _facebook_, _twitter_, 
and _reddit_ are used here for example. For the final deliverable, we will have Twitter, Reddit, and Imgur implemented. 
See our **Requirements** document for more details.

The sorting node creates **postList** entities, which end up being the list of content the viewer sees at the front-end. 
Each **postList** is loaded into the _front_ of the list corresponding to a particular Redis key (again, with a 
particular namespace prefix), so that the controllers always access the most recent content. The oldest **postList** in 
a particular key-value list expires when the list reaches a certain size.
![](http://i.imgur.com/Mv4aD9a.png)

###Data Expiry

In the case of our **PostList** stacks, we've decided to implement expiry on both stored **postList** entities within 
any key, as well as key expiry. This functionality is currently implemented in `RedisAccessObject` only, for use in a
production environment.

####PostList Expiry

Within any key, if the stack of **PostList** entities reaches a certain size, the stack will be truncated from the
bottom when a new **PostList** is added to the top of the stack. This helps manage our storage space, and ensures that
outdated data does not affect our calculations in sorting & ranking.

####Key Expiry

When a key is created, updated, or accessed, a time-to-live value for the key is created. If the key is not updated or
accessed again before the time limit is up, it will expire and be removed from storage. This is particularly 
advantageous when dealing with hashtags, as unpopular hashtags will be removed from our system, so that the user only
obtains relevant and recent data, and Pique will see better storage performance over time.

###Namespaces

Pique uses namespaces to distinguish different families of keys within its data store(s). Namespaces are delimited from
key names using a single ':'.
The Namespaces used in Pique are as follows:

| Namespace | Definition |
| --- | --- |
| source | Keys under this namespace contain Posts generated by a data collector |
| display | Keys under this namespace contain PostLists generated by the sorting node, for display on the front-end |
| displaystring | Keys under this namespace contain Strings sorted by the sorting node, for display on the front-end |
| hashtag | Keys under this namespace contain PostLists (for display and further processing) containing Posts with a specific hashtag, as denoted by the key name |
| test | Keys under this namespace contain data generated by a test. Tests should clear out these keys when finished |

## Data Access Classes

Pique employs abstraction in its data access. This gives us the freedom to swap out our storage format, or even entire
data storage service, with minimal work.

The main Data Access class, `AbstractDataAccess` defines the functionality for our data tier. Classes that extend this
class are required to communicate between the Pique backend and our method of data storage. They translate `String` 
keySpaces and `Post` and `PostList` value lists to and from the data storage format.

### Functionality

`AbstractDataAccess` supports the following methods:

[![](http://i.imgur.com/V2zTNCF.jpg)](http://i.imgur.com/V2zTNCF.jpg)

Classes that extend `AbstractDataAccess` Implement the following methods, a subset of those listed above:

```
    /**
     * Adds a new post to this data store's list of posts (end of queue) under a particular key.
     * If no key exists, a key-value pair is created and Post is the first element in the value list.
     *
     * @param keyString string denoting key in data store
     * @param post      Post object to be stored
     * @return length of list of posts under keyString after insertion of new post
     */
    abstract protected long addNewPost(String keyString, Post post);

    /**
     * Adds a series of posts to this data store's list of posts at a key, in order at the end of the queue.
     * If no key exists, a key-value pair is created and listOfPosts is stored in the value list.
     *
     * @param keyString   string denoting key in data store
     * @param listOfPosts list of posts to append to value list at key
     * @return length of list of posts under keyString after insertion of new posts
     */
    abstract protected long addNewPosts(String keyString, List<Post> listOfPosts);

    /**
     * Retrieves and removes post from the beginning of the queue at keyString in data store
     * If key does not exist, or list is empty, returns the empty optional
     *
     * @param keyString string denoting key in data store
     * @return The first element under keyString in data store, or the empty optional if not availalbe
     */
    abstract protected Optional<Post> popFirstPost(String keyString);

    /**
     * Retrieves all Posts under a particular keyString
     *
     * @param keyString string denoting key in data store
     * @return list of Posts at keyString; empty list if keyString does not exist in data store
     */
    abstract protected List<Post> getAllPosts(String keyString);

    /**
     * Deletes the first numPosts Posts under keyString. If numPosts is greater than the size of the list at keyString,
     * size elements are cleared.
     *
     * @param keyString string denoting key in data store
     * @param numPosts  number of posts to be deleted from beginning of list at keyString
     * @return string denoting status of trim operation
     */
    abstract protected String deleteFirstNPosts(String keyString, Integer numPosts); // todo: change return type

    /**
     * Adds a new postList entity to the beginning of this data store's list of postLists under a particular key.
     * If no key exists, a key-value pair is created and postList is stored at the beginning of the new value list.
     *
     * @param keyString string denoting key in data store
     * @param postList  postList entity to be entered at beginning of list under keyString
     * @return size of list at keyString after insertion of new postList
     */
    abstract protected long addNewPostList(String keyString, PostList postList);

    /**
     * Retrieves, but does not remove postList entity at specified index of the stack at keyString in data store
     * If key does not exist, or list is empty, returns the empty optional
     *
     * @param keyString string denoting key in data store
     * @param index     index of desired PostList under keyString in data store
     * @return The first element under keyString in data store, or the empty optional if not available
     */
    abstract protected Optional<PostList> getPostList(String keyString, Integer index);

    /**
     * Retrieves, but does not remove all postLists under keyString in data store
     * If key does not exist, or list is empty, returns an empty list
     *
     * @param keyString string denoting key in data store
     * @return the list of all postList entities under keyString in data store
     */
    abstract protected List<PostList> getAllPostLists(String keyString);

    /**
     * Returns the number of posts within a particular namespace within the data store. If namespace does not exist,
     * returns 0.
     *
     * @param nameSpace string corresponding to the desired namespace (proceeds namespace delimiter in any unique key)
     * @return the number of posts within all keys under nameSpace
     */
    abstract public long getNumPostsInNameSpace(String nameSpace);

    /**
     * Returns a list of all keys under a specified namespace. Returns an empty list if no keys exist under a specific
     * namespace, or if namespace does not exist in data store.
     *
     * @param nameSpace string corresponding to the desired namespace (proceeds namespace delimiter in any unique key)
     * @return A list containing all string keys under nameSpace
     */
    abstract public List<String> getKeysInNameSpace(String nameSpace);

    /**
     * Returns the size of the list at the specified key string
     *
     * @param keyString desired key string in data store
     * @return the size of the list stored at keyString
     */
    abstract protected long getListSize(String keyString);

    /**
     * Retrieves, but does not remove, the first length elements of the list of strings stored at the specified key string
     *
     * @return the list of strings stored at the specified key string
     */
    abstract protected List<String> getStringList(String keyString, long length);

    /**
     * Replaces the list of strings at keyString with the specified string list. Creates new list if one does not exist.
     *
     * @param keyString  key string in data store
     * @param stringList list of strings to replace
     * @return new length of list under keyString after insertion.
     */
    abstract protected long replaceStringList(String keyString, List<String> stringList);

    /**
     * Replaces the list of postLists at keyString with the specified list of postLists. Creates new list if one does not
     * exist.
     *
     * @param keyString keyString of postList collection
     * @param postLists list of postLists to replace existing postLists
     * @return string denoting status of trim operation
     */
    abstract protected long replacePostLists(String keyString, List<PostList> postLists);
```

Extensions of `AbstractDataAccess` provide an implementation of the data storage requirements with a specific method of
storage and storage format. The `AbstractDataAccess` class then uses the public abstract methods provided by these 
classes, and builds on the protected abstract methods to provide the full functionality the Pique backend requires. 
These functionalities include, but are not limited to, namespace management, and special methods required by different
Pique subsystems.

### Redis Access Object

`RedisAccessObject` extends `AbstractDataAccess` to interface between the Pique backend and Redis, storing information
in serialized binary format.

### In Memory Access Object

`InMemoryAccessObject` extends `AbstractDataAccess` to interface between the Pique backend and a data store maintained
on memory on the same instance. This allows for quick and easy development and testing, without the need to connect to
an external data store. `InMemoryAccessObject` stores and serves information using `String` keys, mapped to `Lists` of
`Post` or `PostList` objects.

### Test Data Access

`TestDataAccess` is a stub class used in unit tests and during front-end development so that we do not have to pull live 
data in order to test the front end.

###Class Diagram

The following diagram shows the relationships between Data Access Classes:

[![](http://i.imgur.com/dLuMhY1.jpg)](http://i.imgur.com/dLuMhY1.jpg)

## Test Data Generator

Test Data Generator is included in the `dataAccess` package, providing a number of useful static methods for generating 
fake data to be used in unit tests and during iterative development.

##Design Changes and Rationale
* _Wed. Oct. 26_: The original Data Tier Design & Implementation relied too heavily on the functionalities of Redis,
and the specific data storage format of serialized `Post`/`Postlist` objects to Binary. Specific functionalities were
changed so that the Pique backend deals only in mappings of String keys to Lists of `Post`/`Postlist` objects. This was
designed such that should we change the format of data storage from binary (for example, possibly to JSON strings), 
or storage service (as in the case of InMemory vs Redis), one class that extends `AbstractDataAccess` need only be
implemented.
* _Thu. Oct. 27_: Notion of a `serializer` added to serve data to the front end in different formats, and allow us to 
easily change the format of this data.
* _Thu. Nov. 3_: `getNumPostListsInNameSpace`, `getKeysInNameSpace`, `deleteFirstNPosts`, and `getAllPostLists` 
Methods added to better serve functionality required by the sorting node, as per [Sorting Node Design](https://github.com/pique-media/pique/wiki/Sorting-Node).
* _Mon. Nov. 7_: PostList expiry in Redis clarified.
* _Wed. Nov. 9_: Change to JSON Serialization from Protobuf binary wire format; implementation of deserialization has 
proven to be superfluous for our purposes, and JSON is much easier to work with on the front-end. To aid in this, we 
chose to use Google's gson to serialize PostList objects. Changed `AbstractDataAccess.popFirstPostList` to 
`AbstractDataAccess.getPostList` to better serve front-end paging, moved namespace management responsibilities to 
`AbstractDataAccess`, and refactored this class to serve namespaces.
