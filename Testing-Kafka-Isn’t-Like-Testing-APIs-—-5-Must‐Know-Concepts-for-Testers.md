**Author:** Nirmal Chandra  
**Estimated Reading Time:** 5–6 minutes

# 1. Introduction

In this Post, we will quickly explore what all some of the fundamental concepts to know at the least while dealing with Kafka as a data streaming engine. 
Also, we will learn how to test an application that uses Kafka for data streaming.

This will give us some insight into what we can test in a ETL Data Pipeline or in a microservices application involving Kafka.


# 2. How Kafka is Different from Other MQs(Message Queues)

Message Queues (MQs) like Kafka, ActiveMQ, and RabbitMQ all support asynchronous communication and decoupling between server and client.

Kafka, however, is uniquely designed as a **distributed, parallel processing, partitioned, and replicated messaging system**. It offers high-throughput capabilities, distinguishing it from simpler MQ systems(exampple: ActiveMQ etc).

![image](https://github.com/user-attachments/assets/1ed3d573-9756-459f-8c04-97c52cb7779e)

[Image credit: Kafka Architecture Diagram 1 (TutorialsPoint)]


# 3. What all Kafka Concepts We Should Know

Kafka’s data streaming and distributed nature introduces unique testing scenarios and challenges. 

Here are the 12 fundamental components you need to understand so that will save you from being overwhelmed:

1. **Broker**  
2. **Topic**  
3. **Partitions**  
4. **Record**  
5. **Produce**  
6. **Consume**
7. **Consumer Group**
8. **Offsets**
9. **Commit**
10. **key**
11. **value**
12. **headers**

Understanding where topics reside, how records are produced/consumed, and how listeners work is essential.

![image](https://github.com/user-attachments/assets/ea8cde09-9594-4593-b344-5530fbd66d7f)

[Image credit: Kafka Topic Explaination(TutorialsPoint)]

---

## 3.1. What Does a Broker Do?

A **broker** is a Kafka server. It allows producers to send messages and consumers to fetch messages by topic, partition, and offset.

---

## 3.2. What Is a Topic and Partitions?

<img width="997" alt="image" src="https://github.com/user-attachments/assets/0c951893-edb9-4b34-befa-39b0c99e9cf4" />

A Kafka topic is like a postbox where letters (messages) are dropped. The partitions are like having several postmen sorting and delivering those letters at the same time, so everything gets delivered faster and more smoothly. In summary: Topics are divided into a number of partitions for parallel processing.

---

## 3.3. Knowing the Record Formats

A **record** (or message) is written to or read from a topic. It can be in formats such as **RAW, JSON, CSV, AVRO**, etc.  
Kafka records are stored as **key-value pairs**, 
e.g.

JSON record wrapped with a key-value pair example:
```json
{
  "key": "1234",
  "value": "Hello World"
}
```

JSON record:
![Kafka JSON record example](https://github.com/user-attachments/assets/5d8cfb38-8131-4a1e-aa30-f3da0fd8a6b7)

Raw Text record:
![Kafka raw record example](https://github.com/user-attachments/assets/0f64f898-5655-45b1-8e79-ebee66a282ba)

A record with a header:
![Kafka Header example](https://github.com/user-attachments/assets/9000f119-b1f7-420f-9a01-a1a65e8d14a8)


### 3.4. Producer Testing

Producing means **writing records** to a topic.  
Example:

```json
{
  "key": "1234",
  "value": "Hello World"
}
```

---

### 3.5. Consumer Testing

Consuming means **fetching records** from one or more topics.  
You should assert that the consumed record matches the expected one:

```json
{
  "key": "1234",
  "value": "Hello World"
}
```

You may receive multiple records depending on when the consumption starts.

---

## 3.6. What Exactly Should We Test in a Kafka Applications

Here’s what you can test and validate in your Data Pipeline:

1. Whether a record has landed in the **correct topic**  
2. Whether that record has landed in a **specific partition**  
3. Whether that record has correct timestamp which means **did it land in correct sequence**
4. The **format** of record (e.g., AVRO, JSON, raw TEXT) was correct
5. The **count** of records landed matched the expected number from the Source DB/File-system
6. The intended invalid record landed in a **Dead Letter Queue (DLQ)**
7. AVRO records were validated as per **Schema Registry** and contains Data as defined by business

## 3.7. Consumer Group
A Kafka Consumer Group is a set of consumers that work together to read data from a Kafka topic. Each message in the topic is delivered to only one consumer in the group, allowing them to share the workload. This helps process data in parallel and improves efficiency.

## 3.8. Offset
Kafka offset is a unique number that identifies the position of a message within a partition. It helps Kafka keep track of which messages have been read or processed. Each new message gets the next offset number in the sequence.

---

# 4. Conclusion

In this short tutorial, we covered the core concepts of Kafka and what all things we can test in a Kafka-based applications. 

In the next tutorial I will walk you through a Business usecase step by step with manually testing and validating the Business requirement, to show how exactly all these basic concepts hang together.

Keep in mind: These exact concepts are necessary for doing "automated testing" of Kafka applications too, which I will cover, in my next Post, that's after the "Manual Testing of Kafka" post.
