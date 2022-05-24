Welcome to the design wiki!

# Proxy Use Cases

There are a number of potential use cases which have been identified which could be solved through a proxy at the Kafka protocol level.
The list below is neither ordered nor exhaustive. Each page describes the use case and the associated challenges in more detail.

1. [Configuration Policy Enforcement](Use_case_Config_policy) For instance enforcing limits on the total number of partitions within a cluster. There are open questions whether this is strictly enforceable and whether or not we should try to do it in upstream Kafka before resorting to a proxy
1. [Topic Encryption](Use_case_Topic_encryption) Enable certain topics to be encrypted to avoid SREs who have access to the underlying disks to be able to read the data.
1. [Tar Pit](Use_case_Tar_pit) Slow down malicious or badly behaved users. The ability to disconnect individual connections might allow us more options wrt reauthentication.  
1. [Multitenancy](Use_case_Multitenancy) Enable topic and user isolation within a single Kafka cluster
1. [Authentication](Use_case/Authn) Performing authentication in a proxy reduces load from the Kafka brokers
1. [Schema validation](Use_case_Schema_validation) Ensure that all messages on a given topic adhere to a particular schema
1. [Audit logging](Use_case_Audit_logging) Keep track of who created a topic, how much did they produce, etc. Getting client IP Addresses (not currently possible)
