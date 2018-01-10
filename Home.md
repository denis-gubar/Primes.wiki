# Overview

**Primes** is a **Visual Studio C++ 2017** solution which contains 2 C++ 11 compliant projects:
* **Primes** <- main logic implemented here
* **Primes-GTest** <- **GoogleTest** unit test project (now covers only `Sieve` class)

### External libraries
[Boost.Asio](http://www.boost.org/doc/libs/1_64_0/doc/html/boost_asio.html), [Boost.PropertyTree](http://www.boost.org/doc/libs/1_64_0/doc/html/property_tree.html), [GoogleTest](https://github.com/google/googletest)

### Features and ideas implemented as prototype:
* Basic XML parsing. **Boost.PropertyTree** is perfect solution for loading small XML files. You will get very short solution. Check `InpuFileData` struct implementation
* Prime number generator using efficient sieve approach
* Sieve has multithreaded version where task data (memory) is split on nonintersecting pages. According to C++ 11 'Data Race  Avoidance' no synchronizations are needed
* `Sieve` implemented as a singleton where prime numbers are cached
* To support concurrent access to `Sieve` functionality `RWLock` class is implemented (readers do not block each other, the only active writer which blocks all operations)
* `Sieve` implemented as template class which should support any Integral types and with small additional coding *BigInteger* type could be supported
* `std::enable_if` and `std::is_integral` secure correct use of `Sieve` specification with integral types (compile time check!)
* `SyncOutput` class demonstrates `boost::asio::io_service::strand` feature of **Boost.Asio**. It gives great ability to make concurrent tasks synchronized and atomic without explicit locks. Best use: any output stream in concurrent environment should use such synchronization to guarantee no overlapping. Great example of **Boost.Asio** use as general I/O library even without network features
* `AsioServer` class demonstrates power of **Boost.Asio** implementation of an Asynchronous TCP Multithread Server 
* `AsioHandler` template parametrization of `AsioServer` class demonstrates *static implementation* of *Template Method Design Pattern
* Interesting *keep alive* server listener implementation. Credit to `std::enable_shared_from_this` and `std::shared_ptr`
* Great place of C++ 11 lambda functions eliminated the need of `std::bind`/`boost::bind`. It makes easier to write less error prone code
* 2 commands are supported by server listener `GETPRIMES <low> <high>` and `SHUTDOWN`
* `AsioClient` class is an implementation of an Asynchronous TCP Singlethread Client. As with Server implementation asynchronous feature makes application very scalable. Anyway any combination of synchronous/asynchronous client and server implementations are possible as design decision. **Boost.Asio** gives ability to shift from singlethread to multithread implementation in several code lines: more threads should support `thread( [this]() { ioService.run(); } )`
* `AsioClient` contains `io_service::work` object which prevents asynchronous **Boost.Asio** queue from depletion and early exit
* GoogleTest is a great tool to make better application