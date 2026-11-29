---
status: Done
category: Social
date: 2026-11-29
---

# Design Facebook's Live Comments System - Practice Notes

### Design Facebook's Live Comments System Guided Practice - November 29, 2026

![[FB Live comments.excalidraw.md]]

See also: [[HLD Index]] · [[Real-time updates]] · [[Scaling Writes]] · [[DynamoDB]].

<!-- EXCALIDRAW_PRACTICE practiceId="cmwuqj4ul3pzi01adjs43t82x" -->

#### Key Takeaways

**Requirements**

* For live or real-time systems like comments or feeds, always choose availability over consistency and call out that eventual consistency is acceptable. Users can tolerate seeing a comment a second or two late, but they cannot tolerate the system being down or slow.

* When scoping a system design problem, explicitly listing out-of-scope items like auth, spam filtering, or rate limiting shows the interviewer you understand system boundaries and helps keep your design focused on what matters most.

**Core Entities**

* For a live video comment system, the three core entities are the User (who comments), the Stream (the live video session), and the Comment (the message tied to a user and a stream with a timestamp). Starting with these entities helps you reason about relationships, storage needs, and access patterns for the rest of the design.

**API**

* SSE (Server-Sent Events) connections are always initiated with a GET request, not POST. The client opens a GET request to an endpoint like GET /comments/:videoId/stream, and the server keeps the connection open, pushing new events down as text/event-stream. POST is wrong here because SSE is a one-way read operation from the client's perspective.

* For real-time comment feeds on a live stream, SSE is a better fit than WebSockets because comments only flow one direction, from server to client. WebSockets are bidirectional and add unnecessary complexity. SSE is simpler, works over HTTP, and handles reconnection automatically.

* When a POST request creates a new resource, return HTTP 201 (Created) with the newly created object in the response body, including server-assigned fields like the comment ID and timestamp. Returning 204 (No Content) means the client has to make a second request to get that data, which is wasteful.

* Keep resource names consistent and plural across all your API endpoints. For example, use POST /comments/:videoId rather than POST /comment/:videoId. Inconsistent naming makes the API harder to reason about and signals a lack of attention to detail in an interview.

**High Level Design**

* In DynamoDB, your primary key shape determines how data is grouped and retrieved. For a comments table, use videoId as the partition key and createdAt (or commentId) as the sort key. This groups all comments for a video together and lets you query them in time order efficiently with a single query.

* Cursor-based pagination works by returning a pointer to the last item seen, so the next request fetches items after that point. Pick one consistent cursor basis, either a timestamp or an ID, and stick with it. Mixing the two makes the behavior ambiguous and harder to implement correctly.

* When streaming new comments to viewers with SSE, the server should send every new comment for that video in timestamp order on the open connection. Introduce filtering or sampling only after establishing this baseline, because dropping comments early means viewers silently miss real messages.

**Deep Dives**

* When a single videoId hashes to one server and that server gets overloaded with SSE connections, the fix is to shard that hot video across multiple servers using salted hashing. Add a salt (like a random number 0-N) to the videoId before hashing so viewers are spread across N servers instead of one. All N servers still subscribe to the same pub/sub channel for that video, so every comment still reaches every viewer.

* Falling back to CDN polling for hot videos is a valid escape valve, but it comes with a real tradeoff: your hottest videos, which are often the ones where real-time delivery matters most, now get the worst latency. Always name this tradeoff explicitly in an interview rather than presenting CDN polling as a straightforward win.

* When you shard viewers of a hot video across multiple servers using salted videoId keys, all those servers must subscribe to the same pub/sub channel for that video. This is what keeps the fanout correct. The pub/sub layer is the single source of truth for comment events, and each server independently fans out to its own subset of connected viewers.

​

#### My Answers

**Requirements**

**Q:** What are the non-functional requirements?

> Handle millions of videos Thousands of comments per second Availability >>Consistency (eventual consistency is acceptanle) low latency <200ms Out of scope Authorization Spam and hate filters Reply and react to comments

**Core Entities**

**Q:** What are the core entities of the system?

> User Live video Comments

**API**

**Q:** What are the external APIs that your system will expose in order to satisfy the functional requirements?

> POST /comments/:videoId -------------------------> HTTP 204 just confirming Header : JWT { message:"text" }\
> GET /comments/:videoId?cursor={last_comment_id}&paze_size=50&sort=asc ------> comments:[] Header : JWT\
> SSE endpoint\
> GET /comments/:videoId/stream-----------------------------> comments:[] Header : JWT

**High Level Design**

**Q:** How will viewers be able to post comments on a Live video feed?

> Client will reach out to command server. And call POST. Command's API with video ID. The message will be in the post body. And the user's identification will be derived from the header. Rather than including user ID in every request, common server will pass, parse everything and then save the same comment to the comments table. We are, here using DynamoDB because it will serve our use cases better.

**Q:** How will viewers see comments made before they joined the live feed, even if there were tens of thousands of them?

> Users can get comments from the time they join. via get comments API. It will take input video ID, the last comment ID, cursors and how many, let's say. Is it equals fifty last comments sorted by? Time.

**Q:** How will viewers see new comments being posted while they are watching the live video?

> Users will connect to command server. Using the SSE endpoint. With video stream as input. Then several will keep publishing the new comments on the SSD connection which it has established with the client. As soon as any new comment is added, by anyone. It will be published to the user's connection. The issue here is if there are like if the throughput of comments published per second is too much, we will have to keep sending too many events. In that case, we can maybe have a look at sampling. Let's say user gets only fifty requests, fifty events per second for new comments. Other than that are filtered out.

**Deep Dives**

**Q:** How can we ensure comments are broadcasted to viewers in real-time? Don't worry about scale yet. Consider just one live video.

> Users connect with common server. Streaming endpoint, that is streaming endpoint can be a WebSocket server, WebSocket endpoint. Or a SSE endpoint. SSE fits our use case better because clients do not have to send much. Data to server. So maintaining web sockets is just costly in this case.

**Q:** How will the system scale to support millions of concurrent viewers per live video?

> Since comment servers can be multiple. There will be a load balancer, network load balancer, layer 7, in front of all the comment servers and the connecting clients will go through this LVNV update to a server based on which video they are referred. Now, this server will have the current comment which is being published by that user. This of being a rich community needs to reach to all the users. who are watching this current video or needs to be published to access the connection of all the users who are watching this current video. So what we do. We use a Redis web server. Which is partitioned based on video ID. All the new comments related to a particular video go to that particular publisher. Are published on the, that particular channel. And then the comments publish service is listening to all these videos. All theseRedis streams of these videos and then routing them correctly to the clients. Where they need to.

**Q:** How would you handle rebalancing when one video suddenly becomes much hotter than others and the single server chosen by videoId starts running out of connection capacity?

> For videos going above a particular threshold. Of live views, we can try to spread them across comment servers so that no one comment server is overwhelmed. This can be done using salting. The video ID. And then hashing. Based on. That to reach the comment server. This will spread our load horizontally.

​