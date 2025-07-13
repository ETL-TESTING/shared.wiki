The Medium Post(Kafka As a Postbox)
===
Read ["Kafka As a Postbox" article here (8 mins read)](https://medium.com/@ncnayak/testing-kafka-isnt-like-testing-apis-5-must-know-concepts-for-testers-b866bc5689ed) which can simplify your approach to "Data Stream Testing".

Step 1: Bring Up Kafka In Your localhost
===

Use the below  YAML file to start Kafka server.
```yaml
version: '3.8'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:5.4.1
    container_name: zookeeper
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: confluentinc/cp-kafka:5.4.1
    container_name: kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
```
1) Copy to a a yaml file, example "docker-compose.yml"
2) Run the following command from your terminal(command line):
```bash
docker-compose up
```
3) You shhouldn't get any error, if you get any error, check your Docker desktop is working fine and it's running/active. Also, [leave a comment on my Medium post here](https://medium.com/@nirmal.nayak/testing-kafka-isnt-like-testing-apis-5-must-know-concepts-for-testers-b866bc5689ed) with a short problem description.

Step 2: Check Kafka is Up and Running
===
To check Kafka started successfully, use the below command:
```
docker ps
```

then, it should output like this:
```bash
> docker ps
CONTAINER ID   IMAGE                             COMMAND                  CREATED        STATUS                  PORTS                                        NAMES
80ef07a8d209   confluentinc/cp-kafka:5.4.1       "/etc/confluent/dock…"   33 hours ago   Up 33 hours             0.0.0.0:9092->9092/tcp                       kafka
32bab7541458   confluentinc/cp-zookeeper:5.4.1   "/etc/confluent/dock…"   33 hours ago   Up 33 hours             2888/tcp, 0.0.0.0:2181->2181/tcp, 3888/tcp   zookeeper

```

Step 3: Connect a UI Tool or use the below CLI Commands to Produce or Consume
===
- For UI Tool, you can use **AKHQ**, which is a Open-Source tool available [here in GitHub](https://github.com/tchiotludo/akhq).
  - Follow the instructions to connect and explore the messages

or 

use the following CLI:

### PRODUCE a "Hello World" message:
```
kafka-console-producer.sh --broker-list localhost:9092 --topic hello-world-topic
```
Next, type your message and hit "Enter" to PRODUCE.

### CONSUME all the messages from the "hello-world-topic":
```
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello-world-topic --from-beginning 
```

Issues
===
Note: 
_If you run into any issues, drop a [comment on the Medium Post here](https://medium.com/@nirmal.nayak/testing-kafka-isnt-like-testing-apis-5-must-know-concepts-for-testers-b866bc5689ed). I’ll make sure to respond or cover it in my next post._

Kafka Core Concepts Post link is [here](https://medium.com/@nirmal.nayak/testing-kafka-isnt-like-testing-apis-5-must-know-concepts-for-testers-b866bc5689ed).

_Don't miss to [Watch the video tutorial here](https://nayaknc.kit.com/17977f21ce) if that helps._