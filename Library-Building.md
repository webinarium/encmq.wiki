## Project structure

EncMQ depends on several 3rd party libraries, which are put into the ```vendor``` directory and, if necessary, are built together with the library.

* ```cmake``` - common CMake files
* ```encmq``` - the library itself
* ```keygen``` - RSA keys generation utility
* ```test``` - UnitTest application
* [```vendor/log4cplus```](http://log4cplus.sourceforge.net/) - run-time logging library
* [```vendor/protobuf```](http://code.google.com/apis/protocolbuffers/), [```vendor/protoc```](http://code.google.com/apis/protocolbuffers/) - compile-time serialization library
* [```vendor/zeromq```](http://www.zeromq.org/) - networking library

## Prerequisites

To build the project sources you need at least:

* OpenSSL library
* CMake
* a compiler

### OpenSSL library

For data encryption the EncMQ uses [OpenSSL](http://www.openssl.org/). You have to install the development version of this library to get required include files.

### CMake

The library uses [CMake](http://www.cmake.org/) to generate required build configuration, makefiles, etc. You have to get CMake as of version 2.6 or later, but it's recommended to take at least 2.8, because CMake 2.6 is not good in finding required OpenSSL files.

### Compiler

EncMQ pretends to be a cross-platform library and, talking about its building, CMake helps with this, so you probably can use any compiler on any system. The proven cases are GCC for Linux and Visual Studio 2008 or later for Windows - both are fine and can be used to build the project.

### ZeroMQ (optional)

If you have ZeroMQ library installed in your system, EncMQ will not build ZeroMQ from its sources and will just link against your system files.

### Boost (optional)

The UnitTest application uses 'DateTime' and 'Thread' Boost libraries, so you have to install it if you are going to work with tests. If required Boost libraries are not found, it will not break the compilation - UnitTest application is automatically excluded from building with no harm to the library.

Boost libraries must be as of version 1.29.0 at least. You can find installation details at [Boost home page](http://www.boost.org/). Windows users, who don't want to fall into building the Boost, can use official prebuilt Boost binaries from [BoostPro Computing](http://www.boostpro.com/download/). Just download installer, launch it, and choose at least following items to install (they will be automatically downloaded by installer):

* Boost header files
* Boost DateTime
  * Multithreaded
  * Multithreaded debug
  * Multithreaded, static runtime
  * Multithreaded debug, static runtime
* Boost Thread
  * Multithreaded
  * Multithreaded debug
  * Multithreaded, static runtime
  * Multithreaded debug, static runtime

![BoostPro](https://raw.github.com/wiki/webinarium/encmq/boostpro.png)

## Building for Linux

If you are familiar with CMake, you know how to generate a project file for your favourite IDE, like KDevelop, Code::Blocks, Eclipse, whatever. Otherwise the simplest way is generate standard UNIX makefiles:

```sh
$ git clone https://github.com/webinarium/encmq.git
$ cd encmq
$ ./unix.sh
```

This will generate some default configuration. If you need another, you can use one of following options:

```sh
$ ./unix.sh Debug
$ ./unix.sh Release
$ ./unix.sh RelWithDebInfo
$ ./unix.sh MinSizeRel
```

When generation is successfully completed, just launch compilation as usual:

```sh
$ make
```

This will build the entire project. You can also list all possible make's targets with ```make help```.

In case of errors in CMake or building please raise [new issue](//github.com/webinarium/encmq/issues/new) with detailed description and output.

## Building for Windows

First of all, generate Visual Studio 2008 solution:

```sh
> git clone https://github.com/webinarium/encmq.git
> cd encmq
> vs2008.cmd
```

When generation is successfully completed, you will see ```encmq.sln``` file, which can be opened in the IDE.