---
status: Done
category: Social
date: 2026-12-12
---

# Design Facebook's News Feed - Practice Notes

### Design Facebook's News Feed Guided Practice - December 12, 2026

![[Excalidraw/Facebook News Feed.excalidraw.md]]

See also: [[HLD Index]] · [[Scaling Reads]] · [[Scaling Writes]] · [[Caching]] · [[DynamoDB]].

<!-- EXCALIDRAW_PRACTICE practiceId="cmxkedyr70bw001adjx8bx5zv" -->

#### Key Takeaways

**Requirements**

* For social feed systems, favor availability over consistency and define an acceptable staleness window (typically under 1 minute). Users can tolerate seeing a post 30-60 seconds late, but a feed that fails to load is a much worse experience.

* Always anchor latency requirements to the user action type. Posting content and viewing a feed are both user-facing actions, so sub-500ms is the right target. Background jobs like fan-out or analytics can tolerate much higher latency.

* When stating scale requirements, distinguish between total users and active users. 2 billion total users with unlimited followers per account has very different infrastructure implications than a system with capped follower counts, especially for fan-out on write strategies.

**Core Entities**

* The three core entities for a social news feed are User, Follow, and Post. User stores account info, Follow stores directed relationships between users (follower and followee IDs), and Post stores content tied to a creator. These three tables are the foundation for generating any user's feed.

**API**

* REST endpoints should use noun-based resource names that represent a collection. Instead of /users/[id]/follow, use /users/[id]/followers because it names the resource being modified, not the action being taken. This follows REST conventions and makes your API more intuitive.

* JWTs and auth tokens belong in the Authorization request header, not the request body. The header is the standard location because it separates authentication metadata from business data, and many frameworks and proxies automatically handle auth headers for security purposes.

* Using PUT for a follow relationship is correct because PUT is idempotent, meaning calling it multiple times produces the same result. This prevents duplicate follow relationships if a client retries the request. Use PUT when the operation should be safe to repeat.

**High Level Design**

* For infinite scroll on a reverse chronological feed, pagination moves backward in time. If the user has already seen posts down to timestamp T1, the next page query should fetch posts where createdAt is less than T1, not greater. Going the wrong direction returns already-seen or newer posts.

* A raw timestamp alone is not a safe cursor because multiple posts can share the exact same createdAt value, causing duplicates or skipped items across page boundaries. Use a composite cursor made of createdAt plus postId so the feed service has a unique, stable position to resume from.

* Each paginated feed response should return two things together: the list of items for the current page and a nextCursor derived from the last item in that list. The client passes that nextCursor back on the next scroll event to fetch the following page.

* When modeling a follow relationship in a social graph, store it as a directional edge with two fields: followerId (the person doing the following) and followeeId (the person being followed). Add a secondary index on followeeId so you can efficiently query in both directions, for example finding all followers of a given user.

**Deep Dives**

* When using fan-out on write, always decouple post creation from feed population using an async worker queue. The post write should return immediately, and background workers handle copying post references into each follower's precomputed feed. This keeps post creation fast under load and makes the two concerns independently scalable.

* For celebrity or high-follower accounts, skip precomputation on write entirely and merge their posts at read time. This avoids massive write amplification (one post going into millions of feeds). Use a follower count threshold stored in a config or metadata table to decide which strategy applies, and refresh it periodically as accounts grow.

* A cursor for paginating a merged feed must include both a timestamp AND a post ID as a tiebreaker, not just a timestamp alone. When merging two sources (precomputed feed + celebrity posts), two posts from different sources can share the same timestamp, so a single timestamp cursor is ambiguous and can cause skipped or repeated items.

* A distributed cache reduces database load for hot posts, but a single viral post can still overload one cache node because all reads for that key go to the same shard. The fix is local replication, where the hot post is copied to multiple cache instances and reads are spread across them. This way, throughput for one viral post scales with the number of replicas instead of being bottlenecked on one node.

​

#### My Answers

**Requirements**

**Q:** What are the non-functional requirements for this system?

> Availability >> consistency. <1min eventual consistency Posting & view <500ms Support 2B users Unlimited follwers/follows

**Core Entities**

**Q:** What are the core entities of the system?

> User - can follow other users and create posts Follow - relationship b/w two users Post - created by any user and shown in feed of users following creator.

**API**

**Q:** What are the main REST APIs that this system will need?

> POST /posts { content:{ text:"", media?:"" }\
> PUT /users/[id]/follow ----------------> {//200OK }\
> ------------------------> { // 200 OK postId:"" }\
> { userId:JWT }\
> GET /feed?pageSize={size}&cursor={timestamp}------------> {items:posts[],nextCursor:string}

**High Level Design**

**Q:** How will users be able to create text posts?

> Users will reach out to service via. And post data will be saved in, ASCII value store horizontally. Key level key value store, let's suppose, DynamoDB.

**Q:** How will users be able to friend/follow people?

> You just reach out to follow service. They will call follow API. With the user taking action. His identity can be extracted from a header. Which, which is used being, is being used for authentication and the follower ID is in URL param. And follow service checks for authentication user ID and then the entry is made into the follow table. To support reverse query lookup also. we add a global secondary index to our volatile, which reverses. the relationship between user followed and user following. the route routing and authentication and all is being taken care, taken care of by the API.

**Q:** How will users be able to view a feed of posts from people they follow? Don't worry about pagination yet.

> We'll solve with at scale later. For simplicity. Let's go with the very naive solution. User will reach out to feed, feed service. Providing calling their API for feed. Feed service will reach out to DynamoDB, get all the users that current user follows. And then reach out to post table for all the posts. Which those users have created. And then sort them. In reverse order of time, or created at timestamp. And then return to user.

**Q:** How will users be able to page through their feed? (i.e., infinite scroll - scroll down to see older posts without reloading the entire page)

> Three service will return a cursor. It is a combination of timestamp or user ID. or post ID. So let's say I client requests another batch of posts. After having seen the first page. Which, let's say, contain X number of posts, let's say 50. Future will then again, in a similar manner, reach out to follower to get all the followers. So all the users that the requesting user follows. And then reach out to post table. And get all the posts created before the cursor timestamp and return them. Say, in an, in a bits, in a

**Deep Dives**

**Q:** How do we efficiently read feeds for users who follow thousands of accounts while maintaining low latency?

> If we continue with our old approach of getting users and getting their, and then getting their posts. On the runtime for every. Feed call. It will obviously be. Adding to our latency. How to solve this? Because let's say our user has n number of users, the follow, follow call can itself take some time, and then individual posts call for all those users will take up more time and will add up. to latency. To solve these, we can maybe fan out a read. Fan out at write rather than fan out at read. Whenever a post is created with a post service. We'll make an entry into post stable. But also make an entry into pre-computed feed table. This pre-computed feed table has user user ID, post ID, and created at. And let's say we are keeping 200. posts for all the users that a user follows. That way once user requests a feed, we just need to go through pre-computed feed. And return that feed. If a user scrolls or goes to a page where we do not have, we cannot serve that field from precomputed field, we can fall back to our old mechanism.

**Q:** How would you keep the precomputed feed entries in the right chronological order and support cursor based pagination when new posts are being fanned out to many users at the same time?

> I'm not exactly clear what the question is. But if the question is around how we are making our cursor. to survive a live fan out. Then. I'll try to answer that. Offset pagination cursor will not. Cut our case. So we'll have to use a tset cursor type of thing. E code a composite cursor. If then the cursor is an object token, a base64 JSON containing the last three items short key and tie breaker. Suggest timestamp and post ID. Before cursor queries strictly. For scrolling older fetch items is strictly older than the cursor. Handle items arriving ahead of the cursor. New posts find out to the top of the feed have a larger short key than the current cursor, so they do not shift existing items below the cursor. If a slow fan out worker, right, suppose where short key is smaller and use, then uses concurrent cursor, the item sits further down in the unregistry and will naturally appear when the user page loads deeper.

**Q:** How do we avoid write amplification when a celebrity user with millions of followers creates a post that needs to update millions of other users feeds?

> Your order identification, we can follow a hybrid approach. For let's say a user with less than 10,000 followers. Or less than 100,000 followers, we will always recompute the fee. But for users where they have more than hundred thousand followers we will follow a hybrid approach. Let's say a user has some celebrity user, someone gets, which it follows. And if a field request is made, we'll get the pre-computed field. For the celebrity users, compute. the field on the runtime. and then return it to user. It keeps us away from fanning out writes to too many users at the same time. When a celebrity user. creates a post.

**Q:** How would you have the feed service combine a user’s precomputed feed with posts from celebrity accounts at read time while still returning a single chronological page with a cursor?

> We keep both sources sorted by the same sort key. It should ease our problems of merging it. And for merging, let's say, we get all the posts from celebrity users and from non-celebrity users. We do a K-way merge. using a priority heap or something. And then make the next cursor based on what this keyway merge resulted in. rather than any of the particular sources.

**Q:** How can we handle "hot posts" (viral content from any user) which are read millions of times per minute? Focus on preventing database hot spots.

> Hard posts if they are being read too many times from the database server. Maybe we can put a cache in front of our Dynamo. We can maybe use a DynamoDB accelerator. Or a Redis cache. Which we can update for celebrities or posts. Once they, once we analyze that they are me. That more than some x number of times.

​