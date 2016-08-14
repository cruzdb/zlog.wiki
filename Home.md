# Issue Tracking

The GitHub issue tracker is used to manage the zlog project. Issues are tagged with labels that are categorized using the following label prefixes:

* A: area (A-kvstore for key-value store)
* E: effort (E-easy, E-intermediate)

# Projects

## Performance

Single OSD Performance:

* Backend versions 1, 2, and 3 (see below)
* With entry sizes 128b, 1K, and 4K
* On Jewel and upstream
* Replication 1x

Scalability Tests:

Fundamentally with replication of 1x scalability should be linear. In practice it has been difficult to find a client configuration that can adequately drive a given OSD configuration. Currently we are spending a lot of time exploring different configurations. Instead we are going to pivot back to the single OSD case and explore that methodically. Having a dedicated set of hardware (rather than CloudLab reservations) will be useful for doing longer scalability experiments later. 

## Core ZLog

### Backend Versions

* Version 1
    * This is the very first (and current) implementation
    * Performance evaluation and bug fixes

* Version 2
    * Metadata in omap/xattr, entry payload in bytestream
    * Implemented but needs max object size bug fix ([#53](../issues/53))
    * Fix concurrent history updates ([#54](../issues/54))
    * Optimize single client object-full reconfiguration ([#56](../issues/56))

* Version 3
    * Same as v2 but uses an in-memory index to avoid omap
    * Implementation hasn't started

In backend versions v2 and v3 objects becomes large over time (object bytestream offset grows as entries are appended). In order to cap this size we need to start a new stripe. One way to accomplish this is to respond to a client with a `FULL` message and then this client will initiate the creation of a new, empty stripe by sealing the current epoch. All the other clients will discover this and things will proceed until another object is full.

This scheme may introduce a large latency to clients during the sealing process as their writes are rejected, they update (and potentially propose) a new projection, and retry the I/O. This can be partially optimized by using a random delay aimed to cause one client to propose a successful projection, and the others to get the new projection (as opposed to also trying to propose a new projection).

Another option may be to anticipate when the objects will fill up and optimistically create a new projection and distribute this to the clients. The method of prediction may need to be based on arrival times and throughput as well as the object size and distribution of entry sizes. The crucial component here is being able to smoothly transition from one epoch to the next without all the retries that introduce latency. This means that we effectively need to pre-compute the sequence number limits for each object. Clients can collaborate on this by periodically exchanging and discovering stats. Or there could be another entity that performs monitoring.

Interesting Problems:

* Creating new stripes is hard to do efficiently. Multiple clients competing. Timing. We can do a lot within a single client process to optimize this, but client processes don't communicate so there is that.
* Model checking (spin? tla+?)

## Applications

* bookkeeper and helwig
* adapt pg_paxos to run on zlog
* adapt rqlite to run on zlog
* zookeeper-like iterface
* implementation of CoW tree used in hyder
* existing partial implementation of Tango
* ???

## Infrastructure

* single client append optimization (no sequencer required)
* backend abstraction (v1, v{2,3}, rocksdb/dev-mode)
* model checking implementation

## Research

* tiering
* stripe abstraction
* other challenges associated with v2

