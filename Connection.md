[ZeroMQ](http://www.zeromq.org/) provides several protocols and messages exchange schemes. This library reduces it to "tcp" protocol and two following schemes:

* [request/reply](//github.com/webinarium/encmq/wiki/Request-Reply-Schema),
* [publish/subscribe](//github.com/webinarium/encmq/wiki/Publish-Subscribe-Schema).

Thus, the following classes are provided by the library:

* encmq::server
* encmq::client
* encmq::publisher
* encmq::subscriber

All these classes will be described in details in further sections. The only note to be made here is that you can connect only _client_ to _server_ and _subscriber_ to _publisher_. Any other connections are invalid. Also, _server_ or _publisher_ must be created before _client_ or _subscriber_. On creation, _server_ _(publisher)_ will bind to specified network interface. After that you can create any number of _clients_ _(subscribers)_, which will try to connect to specified network address.

Each connection or binding is established in the constructor of related object and all that you have to do is to specify address and port number. Connection is closed when the object is being destroyed.
