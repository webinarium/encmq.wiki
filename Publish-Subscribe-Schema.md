In the previous [section](//github.com/webinarium/encmq/wiki/Request-Reply-Schema) we described a request-reply schema, where a client plays an active role in interaction and initiates an exchange, while a server is passive and replies only when being requested. The publish-subscribe schema is something reverse, where server is an active player. Moreover, a server _(publisher)_ can only send messages, and a client _(subscriber)_ - can only receive. The server sends some message on some basis w/out any bothering from outside. Any client, who wants to receive these messages, has to explicitly subscribe using server's IP.

Let's implement an example, where some server publishes weather conditions (no matter where it takes it) each half an hour.

## Proto file

```protobuf
package weather;

message info
{
    required float temperature = 1;
    required float wind_speed  = 2;
    required int32 humidity    = 3;
};
```

## Server

```c++
#include <encmq.h>
#include <weather.pb.h>

int main ()
{
    encmq::initialize();
    encmq::publisher server("eth0", 5555);

    while (true)
    {
        weather::info msg;

        msg.set_temperature(30.2);
        msg.set_wind_speed(1.9);
        msg.set_humidity(86);

        server.send(&msg);

        // sleep for 30 minutes here
    }

    return 0;
}
```

## Client

```c++
#include <encmq.h>
#include <weather.pb.h>

int main ()
{
    encmq::initialize();
    encmq::subscriber client("192.168.0.1", 5555);

    client.subscribe();

    while (true)
    {
        weather::info msg;

        client.receive(&msg);

        std::cout << "Temperature: " << msg.temperature() << " F\n"
                  << "Wind speed:  " << msg.wind_speed()  << " knots\n"
                  << "Humidity:    " << msg.humidity()    << "%\n";
    }

    return 0;
}
```

## Topics

A publishing server can also append any message with a special _topic_, which is a simple string of Latin characters. Topic consists of prefix and suffix, separated by dot (e.g. "x.y"). The topic can be specified by sender in the ```topic``` parameter of ```encmq::publisher::send``` function. If topic is not specified, then message is sent with empty one. In the example above our server could observe for several cities and send weather conditions of each city in separated messages:

```c++
    ...

    while (true)
    {
        weather::info msg;

        msg.set_temperature(30.2);
        msg.set_wind_speed(3.9);
        msg.set_humidity(69);

        server.send(&msg, "il.chicago");

        msg.set_temperature(26.6);
        msg.set_wind_speed(4.0);
        msg.set_humidity(80);

        server.send(&msg, "il.rockford");

        msg.set_temperature(33.8);
        msg.set_wind_speed(2.4);
        msg.set_humidity(93);

        server.send(&msg, "ma.boston");

        // sleep for 30 minutes here
    }

    ...
```

Any subscribing client may subscribe to receive only messages with particular topic. In our example, if we want only information for Chicago:

```c++
    client.subscribe("il.chicago");
```

Also, a client may subscribe to receive all messages with specified topic's prefix. Continuing the example, if we need only Illinois weather:

```c++
    client.subscribe("il.");
```

Trailing dot says to the ```encmq::subscriber::subscribe``` function that the subscription is for all topics with this prefix. And specifying no value in the call of this function means subscription to all messages without exclusion.

Also, a client may have several subscriptions and will receive a message if it fits to at least one of them. And at last, a client have ability to unsubscribe in the same way he subscribed before. Generally, subscriptions can be managed run-time and at the any moment (while connection is alive).
