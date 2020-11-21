# Apache Kafka Series - Kafka Security | SSL SASL Kerberos ACL

Kafka Security in 0.10 version

Aditional s/w : 

Download and Install Ubuntu Bash for Windows: https://docs.microsoft.com/en-us/windows/wsl/install-win10 MobaXterm for all the activities in the terminals if you want to have the setup Gerd has: https://mobaxterm.mobatek.net/https://github.com/simplesteph/kafka-security-manager

**Source code** : https://courses.datacumulus.com/downloads/kafka-security-a42/


# Kafka Security

# Encryption (SSL)
All data being sent is fully visible on network (encryption)

**Encryption - **   kafka producer/consumer -----Encrypted Data-----> kafka brokers (9093 SSL)

# Authentication (SSL & SASL) **

Currently any client can access your kafka cluster (authentication)

**kafka producer/consumer** -----Authentication Data-----> kafka brokers (Verify and Authenticate kafka producer/consuemers) 


**In this course we do SSL Auth and SASL Kerberos Auth**

SSL Authentication : clients authenticate to kafka using SSL Certificates

SASL Authentication :

	PLAIN : clients auth using username/password (weak)
	Kerberos : such as microsoft active directory (strong - hard to setup)
	SCRAM : username /password (strong - medium to setup)



# Authorisation (ACL)

Clients can publish/consumer any topic data (authorisation)

Once Authenticated, Kafka can verfiy its identity

It still needs to be combined with authorisation, so that kafka knows
that 

	User alice can view topic finance
	User bob cannot view topic trucks

ACL (Access Control Lists) have to be maintained by adminstrations and 
onboard new users

**Course Structure**

Part 1 :  Encryption

Setup Kafka in AWS   + SSL Encryption

Part 2 : Authentication

SSL Authentication + SASL Kerberos Authentication

Part 3 : Authorisation

ACLs in Zookeeper



