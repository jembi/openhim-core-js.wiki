The OpenHIM is a tool that helps to simplify interoperability between services in a SOA. The OpenHIM is split into two logical parts:

1. The core
2. The mediators

The core performs common functions that are useful for a SOA environment. It provides an interface that point of service application (clients) are able to contact in order to reach the services provided in the SOA. You can think of this interface as a reverse proxy for your applications but with some special features. These features include:

* Access control - defaults to mutual TLS (client and server certificates) but can also be set to basic auth
* Every request and response is stored for accountability
* Metrics are calculated to give an indication of how the SOA is running
* Support for HTTP request or plain sockets
* Multi-casting of requests to multiple endpoints

The mediators are optional, pluggable services that can add implementation specific functionality to the OpenHIM. These are often used for the following two use cases:

* Message format adaptation - this is the transformation of messages received in a certain format into another format (eg. HL7 v2 to HL7 v3 or MHD to XDS.b).
* Message orchestration - this is the execution of a business function that may need to call out to other service endpoint on oother system. (eg. Enriching a message with a client's unique identifier retrieved from a client registry).

For more information about getting started creating mediators, see: https://github.com/jembi/openhim-core-js/wiki/Creating-an-OpenHIM-mediator

The OpenHIM-console provides an easy to use user interface for managing an OpenHIM server. Find more information about the OpenHIM-console here: https://github.com/jembi/openhim-console

OpenHIM terminology
===================

* Client - a point of service application that sends request to the OpenHIM server so that they can be authorised and passed on to the appropriate service within the SOA.
* Channel - a channel holds configuration that matches certain request received on the OpenHIM interface (usually by a certain URL pattern). The channel contains information like what routes to send the request to (there can be multiple of these per channel) and who has access to send request to this channel
* Route - a description of an endpoint to forward requests to.

If you have any questions that are not covered in this guide, please [submit an issue](https://github.com/jembi/openhim-console/issues/new) with the 'documentation' label and we will strive to add it to this page.