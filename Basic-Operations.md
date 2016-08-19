# Basics

The `zlog` library provides a high-performance, strongly consistent [shared-log abstraction](#shared-log-service), and may be used directly as a basis for a distributed service or application. Additionally, the `zlog` project provides a distributed, transactional [key-value store engine](#key-value-storage-engine) built on top of the log service.

The `zlog` service depends on a storage backend. Currently the project provides both a development and production backend. The development backend is an in-memory solution that is suitable for getting started with application and service development. The production backend supports the Ceph/RADOS distributed storage system, and requires additional installation steps. If you are interested in support for a different backend, check out the storage backend plugin API.

# Shared-Log Service

# Key-Value Storage Engine

First create a connection to the sequencer service:

```c++
zlog::SeqrClient seqr("localhost", "5678");
```

Next create a brand new log. A given log is striped across objects in a RADOS
pool.  When you create a new log provide a handle to the pool, as well as a
striping width and a name for the log.

```c++
const int stripe_width = 100;
zlog::Log log;
zlog::Log::Create(ioctx, "mylog", stripe_width, &seqr, log);
```

Now the log is available to use. In the following code snippet a string is
appended to the log which returns the position at which the string was stored.
Finally the string at the reported position is read back and verified.

```c++
ceph::bufferlist bl_in;
bl_in.append("My first log entry");

uint64_t pos;
log.Append(bl_in, &pos);

ceph::bufferlist bl_out;
log.Read(pos, bl_out);

assert(bl_in == bl_out);
```

There is also support for asynchronous log operations. First create a new `Log::AioCompletion` object and then call `Log::AioAppend` to initiate the operation.

```c++
ceph::bufferlist bl; // data to append
uint64_t position;
Log::AioCompletion *c = Log::aio_create_completion();
log.AioAppend(c, bl, &position);
```

Then you can wait on the append to complete and verify success.

```c++
c->wait_for_complete();
assert(c->get_return_value() == 0); // success
std::cout << position << std::endl;
c->release(); // clean-up
```

Rather than waiting on the operation to complete, a callback can be specified when creating the completion object. We use an `AioState` object to keep track of the context. The callback, `aio_cb`, is shown below.

```c++
struct AioState {
  Log::AioCompletion *c;
  uint64_t position;
}

AioState *s = new AioState;
ceph::bufferlist bl; // data to append
s->c = Log::aio_create_completion(s, aio_cb);
log.AioAppend(c, bl, &s->position);
```

In the handler we print out the final position contained in the context and free up resources.

```c++
static void aio_cb(AioCompletion::completion_t cb, void *arg)
{
  AioState *s = (AioState*)arg;
  std::cout << s->position << std::endl;
  s->c->release();
  delete s;
}
```