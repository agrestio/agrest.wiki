LinkRest Protocol is a simple client-server communication protocol based on HTTP and JSON. Its goal is simplifying and unifying access to data via REST. Protocol operates on an object model implicitly shared between a client and a server. With the knowledge of the model, the client may request a certain entity in a certain way that best suites its UI needs. E.g. it may request a "page" of objects, sorted in a specific order, matching a criteria, with each object including a subset of attributes and related entities. This gives the client exactly what it needs, thus simplifying the code, minimizing the number of trips to the server, and optimizing the size of the response.

Server on the other hand can be written in a generic fashion with no need for custom code to handle data presentation specifics. In fact this is what LinkRest *framework* is all about - it is a tool to implement a REST server that understands LinkRest Protocol.

## Protocol Scope

LinkRest Protocol specifies the following things:

* set of URL query parameters that are driving request logic.
* format of the body of requests (POST/PUT) 
* format of the body of responses.
* response codes

## NOT in Protocol Scope

LinkRest Protocol DOES NOT specify:

* a structure of the base resource URL. Such URL is something client and server need to agree upon between themselves. It can be anything a user wants it to be. E.g. in a URL like the one below LinkRest might only add its own query parameters after the question mark:

    https://example.org/myservice/someentity/1234?p1=v1&p2=v2
* a vocabulary of supported methods. In the examples here GET/PUT/POST/DELETE are used in their "natural" meaning, mapping respectively to SELECT/CREATE/UPDATE/DELETE data operations. This is not mandated by LinkRest, but is still highly recommended when designing your resources.

## JSON

JSON is present in both requests and responses. In requests it is used in the values of some query parameters. In responses it is used in bodies to represent backend data and the request status details. In theory JSON representation is interchangeable with XML, at least for the responses. Though current implementation of LinkRest framework is fully based on JSON.

## Response Format

LinkRest response 

## GET Requests

## PUT Requests
