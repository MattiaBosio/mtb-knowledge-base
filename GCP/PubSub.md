# Pub/Sub Service

Pub/Sub is a publish/subscribe (Pub/Sub) service, a messaging service where the senders of messages are decoupled from the receivers of messages.

## Components
The following are the components of a Pub/Sub service:
- *Publisher* (also called a producer): creates messages and sends (publishes) them to the messaging service on a specified topic.
- *Message*: the data that moves through the service.
- *Topic*: a named entity that represents a feed of messages.
- *Schema*: a named entity that governs the data format of a Pub/Sub message.
- *Subscription*: a named entity that represents an interest in receiving messages on a particular topic.
- *Subscriber* (also called a consumer): receives messages on a specified subscription

## Workflow
![alt text](https://docs.cloud.google.com/static/pubsub/images/pubsub-components.png)

The following procedure discusses the workflow of the Pub/Sub service:

1. Two publisher applications, Publisher 1 and Publisher 2, send messages to a single Pub/Sub topic. Publisher 1 sends message A and Publisher 2 sends message B.

2. The topic itself is attached to two subscriptions. These are Subscription 1 and Subscription 2.

3. The topic is also attached to a schema.

4. Each subscription receives a copy of A and B messages from the topic.
5. Subscription 1 is connected to two subscriber applications, Subscriber 1 and Subscriber 2. The two subscriber applications receive a subset of the messages from the topic. In this example, Subscriber 1 receives message B while Subscriber 2 receives message A from the topic.
6. Subscription 2 is only connected to a single subscriber application called Subscriber 3. Thus, Subscriber 3 receives all the messages from the topic.


## Life of a message
Assume that a single publisher client is connected to a topic. The topic has a single subscription attached to it. A single subscriber is connected to the subscription.

![alt text](https://docs.cloud.google.com/static/pubsub/images/pub_sub_flow.svg)

The following steps describe how a message flows in Pub/Sub:

1. A publisher application sends a message to a Pub/Sub topic.
2. The message is written to storage.
3. Along with writing the message to storage, Pub/Sub delivers the message to all the attached subscriptions of the topic.
In this example, it's a single subscription.

4. The subscription sends the message to an attached subscriber application.
5. The subscriber sends an acknowledgment to Pub/Sub that they have processed the message.
6. After at least one subscriber for each subscription has acknowledged the message, Pub/Sub deletes the message from storage.

## Status of a message in Pub/Sub

While a message is outstanding to a subscriber, Pub/Sub doesn't try to deliver it to any other subscriber on the same subscription. The subscriber has a configurable, limited amount of time, known as the ackDeadline, to acknowledge the outstanding message. After the deadline passes, the message is no longer considered outstanding, and is available for delivery again.

There can be three states for a message in a Pub/Sub service:

- **Acknowledged messages (acked)**. After a subscriber application processes a message sent from a topic to a subscription, it sends an acknowledgment back to Pub/Sub. If all the subscriptions on a topic have acknowledged the message, the message is asynchronously deleted from the publish message source and from storage.

- **Unacknowledged messages (unacked)**. If Pub/Sub doesn't receive an acknowledgment within the acknowledgment deadline, a message might be delivered more than once. For example, the subscriber might send an acknowledgment after the deadline expires or the acknowledgment might be lost due to transient network issues. An unacknowledged message is continued to be delivered until the message retention duration expires since the message was published. At this point, the message expires.

- **Negatively acknowledged messages (nacked)**. Nacking a message by a subscriber causes Pub/Sub to redeliver it immediately based on default retry settings, which can be modified. When a subscriber nacks messages that are invalid or when it cannot process the messages, the subscriber helps ensure that these messages are not lost and that they are successfully processed. You can use modifyAckDeadline with a value of 0 to nack a message.

## Choose a Pub/Sub publish and subscribe pattern
When there are multiple Pub/Sub publisher and subscriber clients, you must also choose the kind of publish and subscribe architecture that you want to set up.

![alt text](https://docs.cloud.google.com/static/pubsub/images/pubsub-patterns.png)

Some of the supported Pub/Sub publish subscribe patterns include the following:

 - **Fan in (many-to-one)**. In this example, multiple publisher applications publish messages to a single topic. This single topic is attached to a single subscription. The subscription is, in turn, connected to a single subscriber application that gets all the published messages from the topic.

- **Load balanced (many-to-many)**. In this example, a single or multiple publisher applications publish messages to a single topic. This single topic is attached to a single subscription that is, in turn, connected to multiple subscriber applications. Each of the subscriber applications gets a subset of the published messages, and no two subscriber applications get the same subset of messages. In this load balancing case, you use multiple subscribers to process messages at scale. If more messages need to be supported, you add more subscribers to receive messages from the same subscription.

- **Fan out (one-to-many)**. In this example, a single or multiple publisher applications publish messages to a single topic. This single topic is attached to multiple subscriptions. Each subscription is connected to a single subscriber application. Each of the subscriber applications gets the same set of published messages from the topic. When a topic has multiple subscriptions, then every message has to be sent to a subscriber receiving messages on behalf of each subscription. If you need to perform different data operations on the same set of messages, fan out is a good option. You can also attach multiple subscribers to each subscription and get a load-balanced subset of messages for each subscriber.

## Python SDK
To implement Pub/Sub in Python, you will use the `google-cloud-pubsub` Python library.
The standard Google Cloud Pub/Sub library is built on **threads**: both `publisher.publish()` and `subscriber.subscribe()` return a **Feature**

### Publisher
```python
import os
from google.cloud import pubsub_v1

# Configuration
project_id = "your-project-id"
topic_id = "your-topic-id"

# Initialize Publisher Client
# Best Practice: Reuse this client object for multiple publishes
publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path(project_id, topic_id)

def publish_message(data_str):
    # Data must be a bytestring
    data = data_str.encode("utf-8")
    
    # Non-blocking call returns a 'future'
    future = publisher.publish(topic_path, data)
    print(f"Published message ID: {future.result()}")

publish_message("Hello from Python!")
```

## Subscriber (pull logic)
```python
from google.cloud import pubsub_v1
import time

project_id = "your-project-id"
subscription_id = "your-subscription-id"

# Initialize Subscriber Client
subscriber = pubsub_v1.SubscriberClient()
subscription_path = subscriber.subscription_path(project_id, subscription_id)

def callback(message):
    print(f"Received message: {message.data.decode('utf-8')}")
    # Always acknowledge the message so it isn't resent
    message.ack()

# Subscribe to the topic with the callback
streaming_pull_future = subscriber.subscribe(subscription_path, callback=callback)
print(f"Listening for messages on {subscription_path}...")

# Keep the main thread alive
try:
    streaming_pull_future.result()
except KeyboardInterrupt:
    streaming_pull_future.cancel() # Stop the subscription
```
Even though it looks like it's waiting for events (via a callback), it is actually a StreamingPull.

## Best practices
- **Acknowledge After Processing**: Ensure your code processes the message before calling `message.ack()` to avoid data loss if the script crashes mid-task.
- **Idempotency**: Because Pub/Sub guarantees "at-least-once" delivery, your code should be able to handle receiving the same message twice without causing duplicate work.
- **Reuse Clients**: For performance, do not create a new PublisherClient for every message; create one globally and reuse it.
- **Flow Control**: In your subscriber settings, configure flow control to prevent overloading your script if thousands of messages arrive at once.

### Reuse Publischer Client
Reusing a single `PublisherClient` is a core best practice in Google Cloud Pub/Sub because it significantly reduces latency and resource overhead.
When you create a new client, your code has to re-establish authorized connections and spin up internal gRPC channels, which is an expensive and time-consuming process.
Reasons for reusing a client:
- **Connection Overhead**: The first publish request after creating a new client is always slower because it must authorize the connection.
- **Resource Efficiency**: One PublisherClient instance manages multiple background threads and connections. Creating many instances can lead to memory exhaustion or hanging threads.
- **Thread Safety**: While the modern Python PublisherClient is generally thread-safe for publishing, creating it is not. You should initialize the client once in your main thread before starting any workers
- **Advanced Optimization**: Batching. Reusing the client also allows you to take advantage of batching. Instead of sending messages one by one, the client can group them together to save on network costs and improve throughput. 
```python
# Configure the client to batch messages automatically
batch_settings = pubsub_v1.types.BatchSettings(
    max_messages=100,  # Publish every 100 messages
    max_latency=1,     # ...or every 1 second
)
publisher = pubsub_v1.PublisherClient(batch_settings)
```

### Reuse SubscriberClient
Unlike the Publisher, the **SubscriberClient** often manages a StreamingPull connection, which stays open to receive a steady stream of data. Reusing the client avoids the overhead of repeatedly setting up this authorized connection.

#### Implementation: Shared Client for Multiple Subscriptions
If you need to listen to multiple subscriptions at once, you should still initialize one client and use it to manage multiple "futures".
```python
from google.cloud import pubsub_v1
import concurrent.futures

# Initialize one global client
subscriber = pubsub_v1.SubscriberClient()
project_id = "your-project-id"

def start_listening(subscription_id):
    path = subscriber.subscription_path(project_id, subscription_id)
    
    def callback(message):
        print(f"Received from {subscription_id}: {message.data.decode('utf-8')}")
        message.ack() # Always ack to prevent redelivery

    # The client handles the background threads automatically
    return subscriber.subscribe(path, callback=callback)

# Listen to multiple paths using the SAME client instance
subs = ["sub-one", "sub-two"]
futures = [start_listening(s) for s in subs]

# Keep the main thread alive to continue receiving messages
try:
    # Use concurrent.futures to wait for all subscriptions
    concurrent.futures.wait(futures)
except KeyboardInterrupt:
    for f in futures:
        f.cancel() # Properly shut down connections
```

### Pulling logic in SDK
The "pulling" logic is entirely abstracted away inside the Google Cloud Pub/Sub Python SDK.

When you use the `subscriber.subscribe()` method, the SDK handles the complex background work for you. Here is exactly what is happening under the hood:

While traditional pulling requires your code to repeatedly ask, the SDK uses a high-performance variant called StreamingPull:

- *Bidirectional Stream*: The SDK opens a persistent, long-lived connection (gRPC stream) to the Pub/Sub server.
- *Server-Side Push*: Because that stream is open, the Pub/Sub server can "push" messages to your client the millisecond they arrive, without you having to ask again.


The SDK starts and manages automatically several background processes for you:

- **Background Threads**: It spins up a pool of background threads to listen to the stream so your main program can keep running.
- **Lease Management**: It automatically "extends" the deadline for your messages. If your code takes 30 seconds to process a message but the timeout is 10 seconds, the SDK sends a "Still working!" signal to Google so the message isn't given to someone else.
- **Flow Control**: It manages how many messages are pulled at once based on your settings, preventing your Python app from being flooded with millions of messages simultaneously.

## Pull vs. Push Subscriptions
Here is the breakdown of the two models:
| Feature | Pull (The Code Provided) | Push (Webhook Model) |
|---------|--------------------------|----------------------|
| Initiator | The Subscriber Client initiates a request to the Pub/Sub server for messages. | The Pub/Sub Server initiates a request to your application (via an HTTPS POST). |
| Connection | Maintains an open, persistent bidirectional stream (StreamingPull). | Sends a single HTTP request for each message (or batch). |
| Library | Requires the google-cloud-pubsub client library. | No library needed; just an HTTPS endpoint (like a Flask/FastAPI route). |
| Control | High: You control exactly when and how many messages to pull. | Lower: The server pushes data as fast as your endpoint can handle it. |

When you select "Pub/Sub" as a trigger for a Cloud Function, Google creates a Push subscription for you in the background.

### Take home messages
- Use Pull (StreamingPull) in your standalone Python scripts or workers that need to process large volumes of data with high control.
- Use Push (via Cloud Functions) when you want to trigger a Cloud Composer DAG or a small serverless task immediately upon a message arriving

### How a Push Subscriber Works (custom webhook)
- **No Pulling**: Your code does not "ask" for data; it simply waits to be "called".
- **Automatic Acknowledge**: You don't need to call .ack(). If your server returns a 200 OK or 204 No Content status code, Pub/Sub considers the message acknowledged.
- **Retries**: If your server returns an error (like 500), Pub/Sub automatically retries with exponential backoff.



