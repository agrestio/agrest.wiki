LinkRest Protocol is a simple communication protocol between client and server based on HTTP and JSON. It allows both backend and frontend developers to write entity-specific REST resources in a generic fashion. And at the same time it allows clients to customize their view of the server. 

## Protocol Scope

LinkRest Protocol specifies the following things:

* a set of URL query parameters, driving request logic.
* a format of the body of requests (POST/PUT) 
* a format of the body of responses.

LinkRest protocol does not specify the structure of the resource URL itself. It can be anything a user wants it to be. E.g. in a URL like the one below:

    https://example.org/myservice/someentity/1234?p1=v1&p2=v2

LinkRest might only add its own query parameters after the question mark.

JSON is present in both requests and responses. In requests it is used in the values of some query parameters. In responses it is used in the body to represent backend data and the request status details. In theory JSON representation is interchangeable with an XML one, though current implementation of LinkRest is fully based on JSON.
