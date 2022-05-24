# What?

A proxy which just does logging is a very simple use case, but attractive for a couple of reasons:

* If a Kafka cluster is behind a L4 network proxy, such as HA Proxy, then Kafka's internal audit logging will record the IP address of that proxy rather than the IP of the actual client. HA proxy supports the [PROXY protocol](http://www.haproxy.org/download/1.8/doc/proxy-protocol.txt) which allows passing this information upstream, but Kafka brokers do not support this. A proxy could.

* Kafka's `Authorizer` doesn't have full details of what a client is trying to do/the requests being made, so is somewhat limited in how much detail it is able to record.

# How?

Intercept all the RPCs of interest (maximally all the client-facing RPCs) and log them.
For performance the logging would need to be asynchronous.

# Challenges

## Identity
Knowing the IP address is not enough. The audit use case is interested in _who_. So the proxy would need to understand the [identity](ClientIdentity) of the remote client.