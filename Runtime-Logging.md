The library uses [log4cplus](http://log4cplus.sourceforge.net/) for run-time logging. A client, uses the library, is responsible for one-step configuration of the library's logger before calling any library function by following statement:

```c++
#include <encmq.h>

int main ()
{
    encmq::initialize();
    // ...
    return 0;
}
```

Also a client can change the logging level at run-time, for example:

```c++
    encmq::set_loglevel(ENCMQ_DEBUG_LOG_LEVEL);
```

The list of all possible levels is following:

```c++
ENCMQ_OFF_LOG_LEVEL
ENCMQ_FATAL_LOG_LEVEL
ENCMQ_ERROR_LOG_LEVEL
ENCMQ_WARN_LOG_LEVEL
ENCMQ_INFO_LOG_LEVEL
ENCMQ_DEBUG_LOG_LEVEL
ENCMQ_TRACE_LOG_LEVEL
```

Initially logging level is turned off.
