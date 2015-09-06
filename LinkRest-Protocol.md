## Overview

LinkRest Protocol is a simple HTTP/JSON-based message exchange protocol. It operates on an object model implicitly shared between a client and a server. It defines the format of JSON documents exchanged between client and server, and a set of control keys that let the client to control representation of the model returned from the server. E.g. the client may request a range of objects, sorted in a specific order, matching a criteria, with each object including a subset of attributes and related entities. This gives the client exactly what it needs, thus simplifying the code, minimizing the number of trips to the server, and optimizing the size of the response.

All examples below use an imaginary CMS data model presented that is made of 2 entities: Domain and Article, with a 1..N relationship between them. (Same model is also used [in the LinkRest demo app](https://github.com/andrus/link-rest-cms-demo)).

## JSON Documents

```application/json``` is used in both requests and responses where applicable. In requests it is used in the values of some query parameters. In responses it is used in bodies to represent data store data and the request status details.

### Dates and times in JSON
JSON doesn't have a datatype for either date or time. Both are represented as strings. Both server and client must ensure that date/time strings are in [[ISO 8601 format|http://en.wikipedia.org/wiki/ISO_8601]]. E.g.:

    2014-04-19T11:08:53Z
    2014-04-10T11:08
    2014-04-19

Developers should not assume that the server is in the same time zone as the browser. All timezone-aware expressions should contain time zone offset or "Z" suffix (for "Zulu" time).

### Response: Simple Document
A response that contains no data, just a boolean status and a message. On success it might look like this:

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
   "success" : true,
   "message" : "all is good"
}
```

On failure it might look like this:

```json
HTTP/1.1 500 Server error
Content-Type: application/json    

{
   "success" : false,
   "message" : "Database connection failure"
}
```

### Response: Collection Document
A document that passes the data from the server to the client:

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
   "success" : true,
   "data" : [
      { "id" : 5, "name": "A" },
      { "id" : 8, "name": "B" }
   ],
   "total" : 2
}
```

```"data"``` array contains entity objects. A set of attribute and relationship properties of each object is defined by the entity structure, client request parameters, and user permissions. An object can contain related objects, those in turn can contain their related objects, with no limit on the number of levels of nesting. 

```"total"``` is a number of objects in collection, ignoring optional pagination. If pagination is in use ("start", "limit" parameters), the total may be greater than the number of objects in the "data" collection. Otherwise it is equal to the size of "data".

### Request: Update Document

Update Document is sent from the client to the server to modify an entity collection. It is a Collection document stripped down to its "data" section. There are two flavors - a single object and an array of objects:

```json
{ "id" : 5, "name": "X" }
```

```json

[
   { "id" : 5, "name": "X" },
   { "id" : 8, "name": "Y" }
]
```

## Control Parameters

Control parameters, usually passed as URL keys, apply to the Collection Document and let the server to provide a single generic endpoint per entity, while still allowing the client to shape up the response Collection to its liking. These parameters are normally used with GET, however POST/PUT can also return a Collection Document, so many of the parameters are also applicable when modifying the data.

### Filtering Collection with ```cayenneExp```

A conditional expression that is used to filter the response objects. Expression String should follow the [[format understood by Cayenne|http://cayenne.apache.org/docs/4.0/cayenne-guide/expressions.html]] (hence the name - "cayenneExp"). The root for the property paths is the request entity (unless "cayenneExp" is used within a relationship "include", in which case the root is that related entity). 

Examples:
```java
// filtering on a single property
cayenneExp=vhost='linkrest.org' 

// filtering using "outer join":
cayenneExp=articles+ = null  

// filtering with parameters - positional parameter bindings
cayenneExp=["articles.body like $b","%LinkRest%"] 

// filtering with parameters - named parameter bindings
cayenneExp={ "exp" : "articles.body like $b", "params": {"b":"%LinkRest%"}}
```
### Ordering Collection with ```sort``` / ```dir```

Examples:
```java
// sort on a property
sort=vhost 

// sort descending on a property
sort=id&dir=DESC 

// same, but sort is a JSON object
sort={"property":"vhost","direction":"DESC"} 

// multiple sortings using the same key
sort=[{"property":"name"}, "property":"vhost","direction":"DESC"}] 
```

### Pagination with ```start``` / ```limit```

These two parameters are used together to request from the server a range of objects for a potentially huge collection. They allow to implement efficient data pagination on the client.

```"start"``` is an offset within the "data" array. All the objects below this offset are discarded from the collection. Default "start" is 0. 

```"limit"``` is a maximum number of objects in the collection "data". Default is infinity (no limit). 

"limit" is applied after "start". So for a collection with a total of 10 objects, ```?start=2&limit=5``` would result in objects 2..6 returned from the server. Returned Collection "total" would still be 10.

### Shaping Collection Entities with ```include``` / ```exclude```

Model entities may have "simple" properties (attributes) and properties that point to related entities (relationships). By default Collection Document contains entity representation that includes its "id", all of its attributes, and none of the relationships. "include" and "exclude" parameters allow the client to request a specific subset of entity properties, including related entities. Some examples are given below.

Example 1: Include default properties (all entity attributes) minus "vhost" attribute:

```json
exclude=vhost

{"id":45,"name":"LinkRest Site"}
```

Example 2: Exclude all properties, but "id":

```

include=id
{"id":45}```


Example 3: Multiple includes, one of them points to attributes of related entity:

```json
include=id&include=articles.title 

{"id":45,"articles:[{"title":"LinkRest Includes"}, {"title":"Other Tech News"},{"title":"Introducing LinkRest"}]}
 ```

Include specification can itself be a JSON object and contain "cayenneExp" and "sort" directive that allow to shape up a collection of related objects for each root object:

Example 4: Advanced include:

```json
include={"path":"articles","cayenneExp":"title like '%LinkRest%'","sort":"title"} &include=articles.title 

{"id":45,"articles:[{"title":"Introducing LinkRest"}, {"title":"LinkRest Includes"}]}
 ```