---
status: Done
category: Communication
date: 2026-11-24
---

# Design a Messaging App Like WhatsApp - Practice Notes

### Design a Messaging App Like WhatsApp Guided Practice - November 24, 2026

<!-- EXCALIDRAW_PRACTICE practiceId="cmwu6egf922k701adfz53x710" -->

![[Excalidraw/Whatsapp.excalidraw.md]]

#### Key Takeaways

**Requirements**

* For real-time messaging systems, target end-to-end message delivery latency under 500ms as a benchmark. This matters because users perceive delays above this threshold as the system feeling 'slow' or unreliable.

* The three core non-functional requirements for any messaging system are low latency (fast delivery), at-least-once or exactly-once delivery guarantees (no lost messages), and fault tolerance (the system keeps working when servers fail). Memorize these as a starting checklist.

* Scalability for messaging systems is often measured in messages per second or total messages stored, not just users. A system serving billions of messages requires thinking about horizontal scaling of both message brokers and storage layers independently.

**Core Entities**

* Separate the Client entity from the User entity in messaging systems. A single User can be logged into multiple devices at once, so tracking Clients independently lets the system deliver messages to all active sessions for that user.

* When modeling a Chat entity, capture whether it is 1-on-1 or a group up front, since this affects message fanout logic, permission rules, and membership constraints like a max group size of 100.

**API**

* Avoid sending raw binary file data over a WebSocket. Instead, use a separate HTTP POST endpoint to upload files, which returns a pre-signed URL or an attachmentId. This keeps the WebSocket channel lightweight and uses HTTP's built-in strengths for large payload transfers.

* Sensitive identifiers like userId should be passed once in the WebSocket handshake headers (as part of authentication), not repeated in every message payload. This reduces redundancy and keeps sensitive data out of the message body where it could be logged or exposed.

**High Level Design**

* When modeling a group chat, separate the chat record from participant membership into two tables. The chat table stores metadata like name and created_at, while a participants table stores rows of (chatId, userId). This lets you efficiently look up all chats for a given user by indexing on userId, which is called a reverse lookup and is essential for showing a user their chat list.

* In a horizontally scaled chat system, WebSocket connections are stateful and tied to a specific server, so two users in the same chat may be connected to different servers. The standard fix is to use a pub/sub layer like Redis between chat servers so that when one server receives a message, it publishes to a channel and all other servers subscribed to that channel can push the message to their connected clients.

* For offline message delivery, store a separate inbox or delivery-status record per recipient rather than just storing the message once. This is because the same message can be delivered immediately to one online user and held for later for an offline user. On reconnect, the server queries the inbox for pending messages, replays them to the client, then marks those entries as delivered or deletes them.

* For media uploads in a chat system, the chat server should issue a presigned URL to the client and then step out of the data path entirely. The client uploads the file directly to blob storage using that URL, and the chat server only stores a lightweight reference like an attachmentId in the message record. Recipients then fetch the media directly from blob storage using that reference, keeping bandwidth and CPU pressure off your chat servers.

**Deep Dives**

* When a WebSocket connection closes, the server should immediately unsubscribe from that user's Redis Pub/Sub topic on the WebSocket close event itself. Using a timer instead creates a window where messages get forwarded to a dead connection. The inbox pattern covers any messages that slip through during the brief overlap.

* During a graceful server shutdown, iterate over all active connections, send each client a reconnect signal, and then unsubscribe from their Redis topics in order. This makes the drain process deterministic and avoids ghost subscriptions lingering on a dying server.

* When a user has multiple devices, you can either publish one message per client ID topic (simple but multiplies Pub/Sub traffic by device count) or publish once to a userId topic and let each Chat Server fan out locally to its own connected clients for that user. The second approach is more efficient and worth knowing as an optimization.

* In a multi-device chat system, store inbox and pending delivery state keyed by client ID rather than user ID. This means offline delivery works per device, so a laptop that was offline still gets a message even if the phone already received it.

​

#### My Answers

**Requirements**

**Q:** What are the non-functional requirements of the system?

> Message delivery latency <500ms\
> Guarantee of delivery\
> Handle billions of messages\
> System should be resilient\
> Out of scope 1.Spam and security concerns

**Core Entities**

**Q:** What are the core entities of the system?

> User - interacting with system Message - core of system Client - user can have multiple devices connected Chat - can 1:1 or groups(<=100 members)

**API**

**Q:** What are the external APIs that your system will expose in order to satisfy the functional requirements?

> (All messages/commands are sent over Web socket as we need 2 way communication)\
> // -> createChat { "participants": [], "name": "" } -> { "chatId": "" }\
> // -> sendMessage { "chatId": "", "message": "", "attachments": [] } -> { "status": "SUCCESS" | "FAILURE", "messageId": "" }\
> // -> createAttachment { "body": ..., "hash": } -> { "attachmentId": "" }\
> // <- chatUpdate { "chatId": "", "participants": [], } -> "RECEIVED"\
> // <- newMessage { "chatId": "", "userId": "" "message": "", "attachments": [] } -> "RECEIVED"\
> -> modifyChatParticipants { "chatId": "", "userId": "", "operation": "ADD" | "REMOVE" } -> "SUCCESS" | "FAILURE"

**High Level Design**

**Q:** Design a simple system that allows users to create chats and add participants.

> Client will make a connection with a full load balancer over a web socket. Which will connect to chat server. For keeping it simple and we are like this. Modeling the question. Solution is. Single instances of. Load alpha load balancer in chat server but we can scale it better later. Which will reach out to DynamoDB. DynamoDB. Works here because write volume is sufficiently high. It gives us a managed capacity. And, and sharding. Etcetera. We don't have to take care of. Then for every chat we'll have a chat table which will have its chat ID and participants. It will be an array of users. Then they will for reverse lookup will also have chat participant table which will have chat ID and participant ID. Record for every participant in the chat.

**Q:** Update the design to allow users to send and receive messages.

> User will send message. My load balancer. To chat server. Now different users can be connected to different chat servers. We can. Kind of try to manage it. With a Kafka or something. But since we need a durable guarantee of delivery, for these messages. Let's use a pair. Redis PubSub. With inbox table so for every user we'll have a inbox table or the messages which are still to be delivered and those messages will be published to Redis. For purpose, if and when the client changes its acknowledgement. Those inbox table messages will be deleted from those inbox tables.

**Q:** Extend the design to allow users to receive messages later if their client is offline

> Whenever a user sends a message, if the receiving user is offline. We make the messages enter into message table and inbox table. And whenever the me- user for whom the message was intended is online, wake again, we can query inbox table. For those messages to be published, Redis takes, Redis performs strict scales of online users and inbox table, querying inbox table takes care of. of offline users.

**Q:** How can we send/receive media attachments in messages?

> Passing our attachments through test server is not a good strategy. As well, as it would consume network bandwidth at multiple places in our design. So we use a blob storage. Whenever a user needs to create an attachment, it gets re-signed upload URL from check server. And uploads that attachment directly to the blob storage. And then chat storage and blob storage together decide. The data message has a media. And user sending message. via chat server will only have that media identifier or if the media ID or attachment ID. And for downloading since these are not so frequent downloads, a CDN would be a overkill here. Because, for apparently presigned URLs. of direct blocks to the clipboard.

**Deep Dives**

**Q:** How can we enable billions of simultaneous users?

> We can scale as chat servers horizontally. Could this pose as a new question? Different users communicating with each other can be. Connected to different chat servers. We need a way. So that chat servers can route. Messages to. Correct chat server where they, the message is intended for. This can be solved in multiple ways. Consistent hashing of chat servers can be one of the solutions, and to keep track of all the servers, we can use a zookeeper like, zookeeper or a DTCD like. service. But what challenges it proposes is we need a careful orchestration of crossing connections so users can connect to other servers without triggering a thunder herd During scaling, we need to ensure that events are sent to both servers to prevent dropping messages. All these problems are solvable. But they do not really scale well. A best solution for this case is Redis Composer. When a user connects to chat server, the server will connect to PubSub to subscribe to topics for that user ID. Any messages received from that subscription are then forwarded onto the WebSocket connection for that user. When a message needs to be sent, we publish the message to the PubSub topic for relevant user ID. The message is received by all the subscribing chat servers. Those chat servers then forward the message. to the user's website. A service at most once, which means it doesn't guarantee delivery. So to overcome that. We follow the inbox pattern. We write to the inbox and messages tables before publishing to Kafka. And the added latency in case of Kafka is mostly acceptable.

**Q:** How would you handle subscribe and unsubscribe churn for user topics as chat servers scale up, scale down, and users reconnect so that you avoid duplicate forwarding or missed delivery during those transitions?

> Inbox pattern. already covers the gap during reconnection. When a check and for a case when a check server goes down or a user reconnects and multiple servers might briefly hold subscriptions for the same user topic. which can be a real operational concern for proxy based design at scale. We need a way to drain subscriptions on server shutdown. This can be, let's say, a server shutdown. And it has multiple subscriptions. For, let's say, some X amount of users. X number of users. When a new server comes up. Or those clients. Connect. To the new server. We will have to, the new server will have to create the subscription. But the older subscriptions are is already there. So we need a way to drain them. How we drain them completely depends on us. Let's say whenever a user is connecting again to a new server. All the subscriptions related to that user can, old subscriptions related to that user can be discarded and a new one's created, but that can be a problem at scale, so maybe some duplicate publishing is okay. We can keep a timer based approach, so whenever a user disconnects, we clear all access subscriptions.

**Q:** What do we do to handle multiple clients for a given user?

> We'll create a client to use the ID mapping. And now all the Redis subs observe. And the inbox table will move to client ID rather than user ID. So that we can ensure a message intended for a user is delivered to all its clients.

**Q:** How would you handle a user who has many active devices so that message fanout to every client stays efficient without creating too much duplicate work across chat servers?

> When I use it as many active clients, each client has its own Redis subscription topic and a shared server subscribed to each of those topics receives the same message payload. Once per client topic. If a single chat server happens to be connected to all, let's say, ten or five of users' devices, it receives a separate course of events for what is logically a single message. You should clarify. A fan-out multiplier is bounded by a number of clients per user, which are generally small. And this is acceptable. Or if we really need, we can keep a user ID topic, and whenever check server. Gets. The power supply went, it will query the client table, get all the clients which are online. And then push out messages to them. This will greatly reduce the power supply fan out. traffic. Also, offline deliveries already per client, so that should not be a concern in this case.

​