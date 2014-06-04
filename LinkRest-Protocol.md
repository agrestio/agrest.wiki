LinkRest Protocol is what you must understand when writing a LinkRest client.

LinkRest Protocol is a simple client-server communication protocol based on HTTP and JSON. Its goal is simplifying and unifying access to data via REST. Protocol operates on an object model implicitly shared between a client and a server. With the knowledge of the model, the client may request a certain entity in a certain way that best suites its UI needs. E.g. it may request a "page" of objects, sorted in a specific order, matching a criteria, with each object including a subset of attributes and related entities. This gives the client exactly what it needs, thus simplifying the code, minimizing the number of trips to the server, and optimizing the size of the response.

Server on the other hand can be written in a generic fashion with no need for custom code to handle data presentation specifics. In fact this is what LinkRest *framework* is all about - it is a tool to implement a REST server that understands LinkRest Protocol.

## Protocol Scope

LinkRest protocol specifies a default mapping of LinkRest concepts to the HTTP protocol:

* Set of URL query parameters and format of these parameter values.
* Format of the body of requests (POST/PUT).
* Supported HTTP methods - GET/PUT/POST/DELETE and their meaning.
* Response codes for successful and failed requests.
* Format of the body of responses.

The protocol is not strict and users may potentially redefine which HTTP attributes are used for which LinkRest functions. LinkRest Framework is flexible enough to be remapped to an alternative style.

What is NOT specified in the protocol is a structure of the base resource URL. Such URL is something client and server need to agree upon between themselves. It can be anything a user wants it to be. E.g. in a URL like the one below LinkRest might only add its own query parameters after the question mark:

    https://example.org/myservice/someentity/1234?p1=v1&p2=v2

## JSON

JSON is present in both requests and responses. In requests it is used in the values of some query parameters. In responses it is used in bodies to represent backend data and the request status details. In theory JSON representation is interchangeable with XML, at least for the responses. Though current implementation of LinkRest framework is fully based on JSON.

### Dates and times in JSON
JSON doesn't have a datatype for either date or time. Both are represented as strings. Both server and client must ensure that date/time strings are in [[ISO 8601 format|http://en.wikipedia.org/wiki/ISO_8601]]. E.g.:

    2014-04-19T11:08:53Z
    2014-04-10T11:08
    2014-04-19

Developers should not assume that the server is in the same time zone as the browser. All timezone-aware expressions should contain time zone offset or "Z" suffix (for "Zulu" time).

## Response Format

### Simple Response
A response that contains no data, just a boolean status and a message. On success it might look like this:

    HTTP/1.1 200 OK
    
    {
       "success":true,
       "message":"all is good"
    }

On failure it might look like this:

    HTTP/1.1 500 Server error
    
    {
       "success":false,
       "message":"Database connection failure"
    }

### Data Response
Similar to simple response, except it adds "data" and "total" keys in the root object. And usually omits the message:

    HTTP/1.1 200 OK
    
    {
       "success":true,
       "data":[
            { ... some object ... },
            { ... some object ... }
        ]
       "total":2
    }

Contents of each data object are defined by the request entity structure and request parameters. Note that "total" is not necessarily equals to the number of objects in the "data" array. Instead it is the number of objects that matched the request, ignoring "start" and "limit" parameters discussed in the next chapter. This is very useful for paginated requests.

## GET Request

GET requests select data. A sample GET to a LinkRest resource may look like this:

    https://example.org/myservice/someentity?start=5&limit=2&include=id&cayenneExp=%7B%22exp%22%3A%22numeric%20%3D%2012345%22%7D
    
    HTTP/1.1 200 OK
    
    {
       "success":true,
       "data":[
            { "id":11 },
            { "id":234 }
        ]
       "total":200
    }

LinkRest defines the following parameters that can be passed in the query string during GET:

### start / limit

"start" is a number that defines an offset in the "data" list. All the objects below this offset are discarded from response. Default "start" is 0. 

"limit" is a number that defines the maximum number of total objects in the "data" list. Default is infinity (no limit). 

"limit" is applied after "start". So for a list with a total of 10 objects, if start = 2 and limit = 5, the client will see objects in the range of indexes 2..6. These two parameters are used together to implement pagination on the client.

### sort / dir

### group / groupDir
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

### filter

This is somewhat specific to ExtJS. A more general way of filtering is to use "cayenneExp" described above. 

## PUT Request

## POST Request

## DELETE Request
