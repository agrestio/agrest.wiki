LinkRest is a set of tools to build RESTful API to your data backend. It consists of an HTTP-based [[protocol|LinkRest Protocol]] and a server-side Java framework. With the framework you can write a REST interface to your database with minimal code. With the protocol you can write a client (e.g. a JavaScript app, a native mobile app, etc.) with consistent and unified data access layer. Taken together, LinkRest is a tool to handle your data interaction across the system layers.

LinkRest framework is closely integrated with [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services) 2.0.

LinkRest was originally written with Sencha/ExtJS client in mind, but it is not specific to any given client technology. It can be used with iOS and Android applications, jQuery, etc. All the client needs is to adopt LinkRest protocol for server communication.

LinkRest is written on top of [[Apache Cayenne ORM|http://cayenne.apache.org]] and supports any relational data store, such as MySQL or Oracle. Alternative data stores can be provided with relative ease for NoSQL databases, flat files, etc. E.g. we've written POJO and LDAP backends.

LinkRest is open source and is distributed under the terms of [[BSD license|http://en.wikipedia.org/wiki/BSD_licenses]]