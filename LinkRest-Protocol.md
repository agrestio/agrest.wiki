LinkRest Protocol is a simple client-server communication protocol based on HTTP and JSON. Its goal is simplifying and unifying access to server data via REST. Protocol operates on an implicit object model shared between a client and a server. With the knowledge of this model, the client may request a certain entity in a certain way that best suites its UI needs. E.g. it may request a given "page" of objects, sorted in a specific order, matching a criteria, with objects including only certain attributes and certain related entities. This simplifies the client code, minimizes the number of trips to the server, and optimizes the size of the data.

Server on the other hand can be written in a generic fashion with no need for custom code to handle data presentation specifics. In fact this is what LinkRest *framework* is all about - it implements exactly such a server.

## Protocol Scope

LinkRest Protocol specifies the following things:

* a set of URL query parameters that are driving request logic.
* a format of the body of requests (POST/PUT) 
* a format of the body of responses.

LinkRest protocol does NOT specify the structure of the resource URL itself. It can be anything a user wants it to be. E.g. in a URL like the one below:

    https://example.org/myservice/someentity/1234?p1=v1&p2=v2

LinkRest might only add its own query parameters after the question mark.

JSON is present in both requests and responses. In requests it is used in the values of some query parameters. In responses it is used in the body to represent backend data and the request status details. In theory JSON representation is interchangeable with an XML one, though current implementation of LinkRest is fully based on JSON.

## GET Requests

