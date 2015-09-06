LinkRest Protocol is a simple HTTP/JSON-based message exchange protocol. It operates on an object model implicitly shared between a client and a server. It defines the format of JSON documents exchanged between client and server, and a set of control keys that let the client to control representation of the model returned from the server. E.g. the client may request a range of objects, sorted in a specific order, matching a criteria, with each object including a subset of attributes and related entities. This gives the client exactly what it needs, thus simplifying the code, minimizing the number of trips to the server, and optimizing the size of the response.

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
{
  "id" : 1,
  "name" : "My Site about LinkRest",
  "vhost" : "mysite1.example.org"
}

[
  {
    "id" : 1,
    "name" : "My Site about LinkRest",
    "vhost" : "mysite1.example.org"
  },
  {
    "id" : 2,
    "vhost" : "mysite2.example.org"
  }
]
```

## Control Parameters

Control parameters, usually passed as URL keys, let the server to provide a single endpoint per entity, and still allow the client to shape up the response Collection Document to its liking. These parameters are normally used with GET, however POST/PUT can also return a Collection Document, so many of the parameters are also applicable when modifying the data.

### start / limit

"start" is a number that defines an offset in the "data" list. All the objects below this offset are discarded from response. Default "start" is 0. 

"limit" is a number that defines the maximum number of total objects in the "data" list. Default is infinity (no limit). 

"limit" is applied after "start". So for a list with a total of 10 objects, if start = 2 and limit = 5, the client will see objects in the range of indexes 2..6. These two parameters are used together to implement pagination on the client.

### sort / dir

### query
### include / exclude
### cayenneExp

A conditional expression that is used to filter the response objects. Expression's "root" is usually the request entity (or it can be a target entity of an include, if the expression is scoped to that include). Parameter value is a JSON object with a required "exp" and an optional "param" keys. "exp" is in a [[format understood by Cayenne|https://cayenne.apache.org/docs/3.1/cayenne-guide/expressions.html]].

Example:

    {
        "exp":"numeric = $n and string = $s and date > $d",
        "params": {
            "n":12345,
            "s":"John Smith",
            "d":"2014-04-19T11:08:53"
         }
    }

## PUT Request

## POST Request

## DELETE Request

## Metadata Request
