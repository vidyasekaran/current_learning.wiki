# Apache Kafka Series - Kafka Security | SSL SASL Kerberos ACL

Kafka Security in 0.10 version[Kafka SSL Architecture](data:image/png;base64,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)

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



1. Run EC2 we already had - I have created an assigned elastic ip
2. download kafka from https://www.apache.org/dyn/closer.cgi?path=/kafka/2.5.1/kafka_2.12-2.5.1.tgz

wget https://mirrors.estointernet.in/apache/kafka/2.5.1/kafka_2.12-2.5.1.tgz

3. Starting zookeeperr 

/home/kafka/kafka_2.12-2.6.0/bin> ./zookeeper-server-start.sh -daemon /home/kafka/kafka_2.12-2.6.0/config/zookeeper.properties
Check logs tail -n 5 /home/kafka/kafka_2.12-2.6.0/logs/zookeeper.out

4. Start kafka server and check logs
/home/kafka/kafka_2.12-2.6.0/bin> ./kafka-server-start.sh -daemon /home/kafka/kafka_2.12-2.6.0/config/server.properties
/home/kafka/kafka_2.12-2.6.0/logs>tail -n 10 ~/logs/kafkaServer.out


# **Utility Scripts to start/stop all available**


Source : https://courses.datacumulus.com/downloads/kafka-security-a42/
D:\Kafka-Security-Udemy\code_v3\Kafka-Security-master

Refer "Service" file extension - files are setup files 
For Zookeeper the setup script : D:\Kafka-Security-Udemy\code_v3\Kafka-Security-master\Setup-Zookeeper-Security\zookeeper

To start stop 
cd D:\Kafka-Security-Udemy\code_v3\Kafka-Security-master\Setup-Zookeeper-Security
sudo systemctl enable zookeeper

cd D:\Kafka-Security-Udemy\code_v3\Kafka-Security-master\Setup-Kafka
sudo systemctl enable kafka 

**NOTE: Copy the start/stop utility file to AWS EC2 or anywhere and use it.**

**Stop Zookeeper**

/home/kafka/kafka_2.12-2.6.0/bin
[root@ip-172-31-39-218 bin]# ./zookeeper-server-stop.sh

**Stop Kafka**

/home/kafka/kafka_2.12-2.6.0/bin
[root@ip-172-31-39-218 bin]# ./kafka-server-stop.sh


stop kafka server and zookeeper-server.stop.sh

/home/kafka/kafka_2.12-2.6.0/bin/kafka-server-stop
/home/kafka/kafka_2.12-2.6.0/bin/zookeeper-server.stop.sh


To automatically start /stop service in linix 

you create a file /etc/systemd/system/zookeeper.service and place below content in there... same for kafka also

[Unit]
Description=Apache Zookeeper server
Documentation=http://zookeeper.apache.org
Requires=network.target remote-fs.target
After=network.target remote-fs.target

[Service]
Type=simple
ExecStart=/home/kafka/kafka_2.12-2.6.0/bin/zookeeper-server-start.sh /home/kafka/kafka_2.12-2.6.0/zookeeper.properties
ExecStop=/home/kafka/kafka_2.12-2.6.0/bin/zookeeper-server-stop.sh

[Install]
WantedBy=multi-user.target

once above process is done u can start stop kafka/zookeeper
sudo systemctl enable zookeeper
sudo systemctl enable kafka


# Producer / Consumer Test


**Add below ports for zookeeper to EC2 instance**

Custom TCP - ports : 2181 (zookeeper) - with myip (source) - description zookeeper
Custom TCP - ports : 9092 (kafka) - with myip (source)- description kafka plain text port

# Open /home/kafka/kafka_2.12-2.6.0/server.properties

Modify the AWS public DNS for below configs in 
Comment already existing below config and enable value for both 

advertised.listeners=PLAINTEXT://##your-public-DNS##:9092
zookeeper.connect=##your-public-DNS##:2181

# Start zookeeper and kafka

[root@ip-172-31-39-218 bin]# /home/kafka/kafka_2.12-2.6.0/bin/zookeeper-server-start.sh /home/kafka/kafka_2.12-2.6.0/config/zookeeper.properties
[root@ip-172-31-39-218 bin]# /home/kafka/kafka_2.12-2.6.0/bin/kafka-server-start.sh /home/kafka/kafka_2.12-2.6.0/config/server.properties


# **Create Kafka Topic**

~/kafka/bin/kafka-topics.sh --zookeeper ec2-18-196-169-2.eu-central-1.compute.amazonaws.com:2181 --create --topic kafka-security-topic --replication-factor 1 --partitions 2

# **Create Kafka Consumer**

[root@ip-172-31-39-218 bin]# ./kafka-console-consumer.sh --bootstrap-server ec2-15-206-248-73.ap-south-1.compute.amazonaws.com:9092 --topic kafka-security-topic

# **Create Kafka Producer**

[root@ip-172-31-39-218 bin]# ./kafka-console-producer.sh --broker-list ec2-15-206-248-73.ap-south-1.compute.amazonaws.com:9092 --topic kafka-security-topic
[Kafka SSL Archi](https://www.google.com/url?sa=i&url=http%3A%2F%2Fjohnzengtech.blogspot.com%2F2019%2F01%2Fkafka-security.html&psig=AOvVaw0tyyAqfajBNFkolSMKtqhf&ust=1606037475139000&source=images&cd=vfe&ved=2ahUKEwji_PD6qZPtAhUh2zgGHYThAz4QjRx6BAgAEAc)

# SSL Encryption in java

We will setup a certificate authority 
	setup a	broker certificate
	sign  a broker certificate
	setup a key store for kafka broker
	setup a trust store for kafka client
	reboot kafka broker with SSL mode (port 9093)
	test our setup using secure SSL producer and consumer


**We are going to create a CA for issuing SSL Certificates**
**we will create a certificate for our kafka broker**
**we will verfiy the content of the SSL Certificates**

