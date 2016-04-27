# Overview
One of the strong guarantees that the orbit scheduler delivers by default is that only one message can be processed at once, further messages are queued and will not be processed until all proceeding messages in the queue have finished processing. Additionally, Orbit will not process messages while any task in the messages execution chain is still executing.

Developers are able to mark specific messages as reentrant, this will allow the framework to interleave message processing on the same actor where the processing of a message awaits or results in the return of an in-progress task or chain of tasks.
Messages will never be processed in parallel but developers may see interleaving on the same thread. It is important that actors which use reentrancy handle this behavior correctly. 

```java
@Override
@Reentrant
public Task<Void> doSomething()
{
    await(sync.task("lock2")); // While this is awaiting, other messages may interleave
    return Task.done();
}
```