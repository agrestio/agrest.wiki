LinkRest is (1) a simple model-driven client-server communication [[protocol|LinkRest Protocol]] on top of REST and (2) a server-side Java framework that provides tools to build the server for this protocol. The framework allows you to write a REST interface to your database with minimal code. The protocol allows you to write clients, such as JavaScript apps, native mobile apps, etc. with consistent and unified data access layer. Taken together, LinkRest is a tool to handle your data interaction across the system layers.

LinkRest framework is closely integrated with JAX-RS 2.0 REST containers.

LinkRest was originally written for a Sencha/ExtJS client, but it is not specific to any given client technology. It can be used from iOS and Android applications, jQuery, etc. All the client needs is to adopt LinkRest protocol for server communication.

LinkRest is written on top of [[Apache Cayenne ORM|http://cayenne.apache.org]] and supports any relational data store, such as MySQL or Oracle. Alternative data stores can be provided with relative ease for NoSQL databases, flat files, etc. E.g. we've written POJO and LDAP backends for LinkRest.

LinkRest is open source and is distributed under the terms of [[BSD license|http://en.wikipedia.org/wiki/BSD_licenses]]