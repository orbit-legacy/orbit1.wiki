# Actor Interface Annotations
## StatelessWorker
```java
@StatelessWorker
public interface MyActor extends Actor {}
```
Causes your actor to be a stateless worker. See [[stateless workers|Concepts: Stateless Workers]].

## NoIdentity
```java
@NoIdentity
public interface MyActor extends Actor {}
```
Denotes that this actor does not have an identity and acts as a singleton. Actor is accessed using Actor.getReference(clazz) instead of Actor.getReference(clazz, id).

## PreferLocalPlacement
```java
@PreferLocalPlacement(percentile=100)
public interface MyActor extends Actor {}
```
Denotes that this actor should prefer to be placed locally if not already activated and the local node is capable of hosting it. Optional percentile value allows developers to define the likelihood of preferring local placement (default 100). 

# Message Interface Annotations
## OneWay
```java
@OneWay
public Task someMessage() { return Task.done(); }
```
This message is OneWay.  No result (value or status) will be returned, no guarantee that message will be processed.
The Task might contain an exception if there was a problem locating the target object or serializing the message.

## OnlyIfActivated
```java
@OnlyIfActivated
public Task someMessage() { return Task.done(); }
```
This message is only executed if the actor has already been activated.  Unlike normal messages, this will not cause an actor to activate.


## CacheResponse
```java
@CacheResponse(maxEntries = 1000, ttlDuration = 5, ttlUnit = TimeUnit.SECONDS)
Task<String> getAccountName(int id);
```
This message caches its result, on a per actor, per parameter-set basis.  The data persists for the given duration, or until at least the specified number of entries has been reached (whichever constraint is encountered first).  Cached values are not guaranteed to immediately evict once maxEntries has been reached.

Caches can be force-flushed using ExecutionCacheFlushController.

# Message Implementation Annotations
## Reentrant
```java
@Reentrant
public Task<Void> doSomething() {}
```
Causes your message to be reentrant. See [[reentrancy|Concepts: Reentrancy]].

# DTO Annotations
## Immutable
```java
@Immutable
public class SomeMessageDTO {}
```
Denotes that an object is considered immutable and therefore the framework does not need to clone it. The application must ensure that the object is actually immutable and does not change once it has been passed to the framework. 