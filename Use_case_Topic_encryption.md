# Why?

See Strimzi's [topic encryption](https://github.com/strimzi/topic-encryption).

# How?

See Strimzi's [topic encryption](https://github.com/strimzi/topic-encryption).

# Challenges

## Topic ids

More recent versions of `Fetch` request use topic ids, rather than topic names.
This means the proxy would need to know the mapping of id to name in order to know whether to decrypt the message batches (and the key with which to do it).
But in deployment with multiple proxies, a client might have made its `Metadata` request via some other proxy instance, so the proxy instance handling `Fetch` might not have previously observed a `Metadata` response which included that topic id.
So the proxy would need to make "its own" `Metadata` requests in order to handle these more recent versions of the `Fetch` RPC.

## Message batch inflation

