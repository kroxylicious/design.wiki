# Problem

Several filters need to do things based on the topic name, but Kafka is in the process of changing many RPCs to use topic ids. 
Topic names are unique in "space" (the topic namespace). 
Topic ids are unique in both space and time, allowing to distinguish two topics with the same name and in the same cluster that exist(ed) at different times.

* [KAFKA-10551](https://issues.apache.org/jira/browse/KAFKA-10551) will add support for topic ids in `Produce` requests.
* Version 13 of `Fetch` request added support for topic Ids. 
* See [KAFKA-8872](https://issues.apache.org/jira/browse/KAFKA-8872) for other RPCs

The filter instances need to know the mapping of id to name. But in deployment with multiple proxy instances (e.g. HA), a client might have made its `Metadata` request via some other proxy instance, so the proxy instance handling e.g. `Fetch` might not have previously observed a `Metadata` response which included that topic id.

