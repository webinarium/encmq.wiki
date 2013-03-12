Request-reply schema is a classic client/server connection. A _client_ connects to a server's IP and sends a single message _(request)_. A _server_ is permanently listening for requests and processes each received. Server can also respond on the request, sending another message _(reply)_. Each reply is sent directly to the client, originated the request. If internal protocol between server and client supposes that some message must be replied, then client has to wait for this reply before sending another request.

Let's illustrate the schema in the following example. A server will expect messages with a login, and will send back some user's information including first and last names. If a user with requested login is not found in the server's database, the message will contain a non-zero error code.

## Proto file

First of all we have to describe our messages in a '.proto' file:

```protobuf
package userinfo;

message request
{
    required string login = 1;
};

message reply
{
    required int32  errorcode = 1;
    optional string firstname = 2;
    optional string lastname  = 3;
};
```

## Server

Now let's implement the server:

```c++
#include <encmq.h>
#include <userinfo.pb.h>

int main ()
{
    encmq::initialize();
    encmq::server server("eth0", 5555, "private.key");

    while (true)
    {
        userinfo::request req;
        userinfo::reply   rep;

        server.receive(&req);

        if (req.login() == "apushkin")
        {
            rep.set_errorcode(0);
            rep.set_firstname("Alexandr");
            rep.set_lastname("Pushkin");
        }
        else if (req.login() == "arodygin")
        {
            rep.set_errorcode(0);
            rep.set_firstname("Artem");
            rep.set_lastname("Rodygin");
        }
        ...
        else
        {
            rep.set_errorcode(1);
        }

        server.send(&rep);
    }

    return 0;
}
```

## Client

The client's code could be something like following:

```c++
#include <encmq.h>
#include <userinfo.pb.h>

int main ()
{
    encmq::initialize();
    encmq::client client("192.168.0.1", 5555);

    userinfo::request req;
    userinfo::reply   rep;

    req.set_login("apushkin");

    client.send(&req);
    client.receive(&rep);

    if (rep.errorcode() == 0)
    {
        std::cout << "First name: " << rep.firstname() << "\n"
                  << "Last name:  " << rep.lastname()  << "\n";
    }

    return 0;
}
```

## Blocking and non-blocking modes

All send and receive attempts in this example are performed in _blocking mode_. It means, that sending thread will be suspended until the message is successfully sent, while receiving thread will be suspended until new message is appeared in its queue. Thus, server will sleep in its ```server.receive(&req)``` line until some client sent a request, and a client, in its turn, will be stopped on its ```client.receive(&rep)``` line while server is processing its request.

You can send and receive in _non-blocking mode_, using related parameter of corresponding function and checking the returning value. For example, if you will try to receive a message in a non-blocking mode while your queue is empty, the ```receive``` function returns ```false```, which means that there is nothing to receive in the queue at the moment.

Blocking mode is recommended for most cases and is default.

## Dynamic messages

The example above assumes that receiving part knows what type of message will arrive to the ```receive``` function. But it's often situation when you expect any of several supported messages, you don't know which one will arrive next, and you have to know the type of the received message to process it.

For such cases another form of ```receive``` function exists. It automatically determines type of arrived message and dynamically allocates related data structure in the memory. Please be aware that it's caller's responsibility to release the memory when the message is not needed anymore.

Let's take a look at another example, where server expects any of 3 predefined messages. The messages could be declared in a '.proto' file as following:

```protobuf
package protocol;

message request1
{
    // some fields of the message
};

message request2
{
    // some fields of the message
};

message request3
{
    // some fields of the message
};
```

Assume that server loops infinitely, receiving one message at a time:

```c++
#include <encmq.h>
#include <protocol.pb.h>

int main ()
{
    encmq::initialize();
    encmq::server server("eth0", 5555, "private.key");

    while (true)
    {
        google::protobuf::Message * msg = server.receive();

        if (msg->GetDescriptor() == protocol::request1::descriptor())
        {
            protocol::request1 * req = dynamic_cast <protocol::request1 *> (msg);

            // process message 'req'
        }
        else if (msg->GetDescriptor() == protocol::request2::descriptor())
        {
            protocol::request2 * req = dynamic_cast <protocol::request2 *> (msg);

            // process message 'req'
        }
        else if (msg->GetDescriptor() == protocol::request3::descriptor())
        {
            protocol::request3 * req = dynamic_cast <protocol::request3 *> (msg);

            // process message 'req'
        }
        else
        {
            // unknown message
        }

        delete msg;
    }

    return 0;
}
```

## Encryption

A traffic between server and client can be encrypted using AES-128 in OFB mode. When encryption is enabled, a client generates random symmetric key when connects to a server. This key is automatically provided in each message being sent to a server to make the server able to decrypt the message. Of course, the key can be intercepted, which makes no sense to the encryption. To avoid it, this key is also encrypted using asymmetric RSA, where public key is available to a client while private key belongs to a server. You may use your own pair of RSA keys if you already have them, or generate new pair with 'keygen' utility, which is a part of this project.

### RSA keys

The private RSA key is always provided to a server in its constructor:

```c++
encmq::server server("eth0", 5555, "private.key");
```

The public RSA key can be provided to a client in the same way - via constructor. But this is optional for a client - when public key is omitted, encryption for this particular client is disabled:

```c++
// encryption is disabled
encmq::client client("192.168.0.1", 5555);

// encryption is ensabled
encmq::client client("192.168.0.1", 5555, "public.key");
```

If a client was created with encryption enabled, it generates random symmetric key, encrypts the key with public RSA key, and puts the encrypted key in its every outgoing message. Server decrypts received client's key with the private RSA key, and then decrypts the rest of the message with just decrypted symmetric key. All replies from the server are also encrypted with the same client's key.

When decryption is disabled for a client, all its messages are transferred "as is".

## Defence against distortion

To avoid influences and injections into transfering messages, each message (from both client and server) is signed with message authentication code using HMAC via SHA-160. If receiver found that MAC of just arrived message is wrong, the message is ignored and corresponding exception is raised.