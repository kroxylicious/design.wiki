Welcome to the design wiki!

# Proxy Use Cases

There are a number of potential use cases which have been identified which could be solved through a proxy at the Kafka protocol level.
The list below is neither ordered nor exhaustive. Each page describes the use case and the associated challenges in more detail.

1. [Configuration Policy Enforcement](use_case_config_policy) For instance enforcing limits on the total number of partitions within a cluster. There are open questions whether this is strictly enforceable and whether or not we should try to do it in upstream Kafka before resorting to a proxy
1. [Topic Encryption](use_case_topic_encryption) Enable certain topics to be encrypted to avoid SREs who have access to the underlying disks to be able to read the data.
1. [Tar Pit](use_case_tar_pit) Slow down malicious or badly behaved users. The ability to disconnect individual connections might allow us more options wrt reauthentication.  
1. [Multitenancy](use_case_multitenancy) Enable topic and user isolation within a single Kafka cluster
1. [Authentication](use_case_authn) Performing authentication in a proxy reduces load from the Kafka brokers
1. [Schema validation](use_case_schema_validation) Ensure that all messages on a given topic adhere to a particular schema
1. [Audit logging](use_case_audit_logging) Keep track of who created a topic, how much did they produce, etc. Getting client IP Addresses (not currently possible)
