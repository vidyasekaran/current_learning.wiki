# Apache Kafka Series - Kafka Security | SSL SASL Kerberos ACL

Aditional s/w : 

Download and Install Ubuntu Bash for Windows: https://docs.microsoft.com/en-us/windows/wsl/install-win10 MobaXterm for all the activities in the terminals if you want to have the setup Gerd has: https://mobaxterm.mobatek.net/https://github.com/simplesteph/kafka-security-manager

**Source code** : https://courses.datacumulus.com/downloads/kafka-security-a42/


**Kafka Security **

**Encryption (SSL)**

**Authentication (SSL & SASL) **

**Authorisation (ACL)**


Currently any client can access your kafka cluster (authentication)

Clients can publish/consumer any topic data (authorisation)

All data being sent is fully visible on network (encryption)

Encryption -    kafka producer/consumer -----Encrypted Data-----> kafka brokers (9093 SSL)

