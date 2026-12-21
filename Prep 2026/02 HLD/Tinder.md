---
status: Done
category: Social
date: 2026-12-20
---

# Design a Dating App Like Tinder - Practice Notes

### Design a Dating App Like Tinder Guided Practice - December 20, 2026

![[Excalidraw/Tinder.excalidraw.md]]

<!-- EXCALIDRAW_PRACTICE practiceId="cmxvpq9l603eh01adwut492gs" -->

#### Key Takeaways

**Requirements**

* Non-functional requirements for latency should cover the entire user-facing flow, not just one piece of it. For a swipe-based app, that means the full profile browsing and swiping experience needs to feel near-instant, because lag anywhere in that flow directly hurts the core user experience and drives architectural decisions like caching and pre-fetching.

* DAU and traffic peak numbers are capacity planning inputs, not non-functional requirements on their own. To make them fit in an NFR section, convert them into a throughput or availability statement, for example 'the system must support X concurrent users with 99.9% availability without degradation'.

* Functional requirements describe what the system does, while non-functional requirements describe how well it does it. A rule like 'avoid showing already-swiped profiles' is functional because it defines behavior, not a quality attribute. Keep these in separate sections to show clear thinking.

**Core Entities**

* In a swipe-based matching system, a Match entity is created only when two Swipe records exist where both users swiped right on each other. This mutual swipe logic is the core business rule and should be enforced at the application layer, often by checking for an existing right swipe from the other user before creating a Match record.

**API**

* Use PUT instead of POST when updating a resource that already exists. POST means 'create a new resource', while PUT means 'replace or update an existing one'. For example, since a user's preferences are created at signup, the correct verb is PUT /preferences, not POST /preferences.

* Avoid passing parameters in a request that the server can already infer from stored data. If a user's max distance preference is saved in their profile, the GET /feed endpoint does not need a distance query parameter. Let the server apply the stored preference automatically, which simplifies the API and reduces the chance of conflicting inputs.

**High Level Design**

* When a match is detected in a swipe system, you should create and persist a Match record in a dedicated store rather than only returning it in the API response. This makes matches a first class object that can be queried, extended with metadata, and used to power features like a match history screen later.

* Mobile push notifications are delivered through platform specific channels. For iOS use APNs (Apple Push Notification service) and for Android use FCM (Firebase Cloud Messaging). These are the standard reliable way to reach users who do not currently have the app open, and naming them in an interview shows you understand real world delivery.

* To send a push notification to a specific user, your system needs to know that user's device token. This token is registered when the user installs the app and should be stored alongside the user record. Without it, the push service has no address to deliver the notification to.

* Swipe traffic is much heavier than profile traffic in a matching app, so separating them into distinct services and data stores is a good design instinct. This lets you scale write throughput for swipes independently without affecting the profile read path.

**Deep Dives**

* When a Bloom filter node goes down, the system cannot just 'run slower' - it needs an explicit fallback. The right answer is to fall back to querying the indexed swipe history table in Cassandra directly during the rebuild window. This is slow but correct, and it beats either skipping filtering entirely (users see already-swiped profiles) or blocking requests until the filter is rebuilt.

* Bloom filter state is rebuilt by replaying records from your durable store, in this case Cassandra swipe records. This makes recovery straightforward because you already have the full swipe history there. Always name your rebuild source explicitly so the interviewer knows recovery is reliable and not dependent on ephemeral data.

* To make a Redis match key idempotent across retries from either user, key it on a canonical pair like min(userId, otherUserId) + max(userId, otherUserId). This ensures that no matter which user's swipe triggers a retry, the lookup always resolves to the same Redis key and you avoid duplicate match creation.

* Bloom filters are the right tool for large swipe history membership checks because they use far less memory than storing every swiped profile ID. The tradeoff is false positives, meaning the filter may occasionally exclude a profile the user has not actually swiped on. For a swipe feed this is acceptable since showing a missed profile is much worse than hiding one.

​

#### My Answers

**Requirements**

**Q:** What are the non-functional requirements?

> Strong consistency for matching 20M DAU and peaks in traffic Low Latency of profile browsing and swiping flow (<500ms) Avoid showing already swiped people Out of scope 1.Pictures,DMs and premium features 2.SPAM and fake profiles 3. Montioring altering etc

**Core Entities**

**Q:** What are the core entities of the system?

> User - people who use our app client Swipe - user A swipes on user B Match - user B swipes on user A who has already swiped on user B

**API**

**Q:** What are the external REST APIs that your system will expose in order to satisfy the functional requirements?

> POST /profile ---------------------> 200\
> {\
> "age_min": 20,\
> "age_max": 30,\
> "distance": 10,\
> ...\
> }\
> GET /feed?lat={}&long={}&distance={} ---------------> User[]\
> POST /swipe/{userId} ---------------------> SwipeId/MatchId\
> Request:\
> {\
> decision: "yes" | "no"\
> }\
> NOTE : user who is making csll is identified by HEADER JWT token. userId in /swipe is user being swiped on.

**High Level Design**

**Q:** How will users be able to create a profile and set their preferences?

> Client will reach out to API gateway and routed to profile service. Profile service will create/update the user profile with changes in request body.\
> Postgres here works as our data is related and fixed in terms of what profile attributed are allowed.

**Q:** How will users be able to get a stack of recommended matches based on their preferences?

> Client will call Profile service via API Gateway. Profile service will call ProfileDB with filering for userPreferences (age,distance,interest etc) and return a stack of profiles which will be shown to user.\
> This query to DB will be highly inefficient for our load and throughput. We can optimise it in later steps.

**Q:** How will the system register and process user swipes (right/left) to express interest in other users, showing a match if you swipe right (like) on someone who already liked you?

> Client sends a POST request to swipe service with the profile ID and the swipe direction. Right or left is parameterized. The API gateway routes this request to the swipe service. Swipe service updates the swipe database with the swipe data. The swipe service checks if there is an inverse swipe in the swipe database, and if so, returns a match to the client.

**Q:** The other user needs to know that they have a new match as well, how will your system notify them?

> Thrive service when it discovers that a reverse swap also exists, creates a new match required in the match table. and then pings that information back to the user who had swiped. in pa- past for that user. Also the user making the current request. gets the match object in response.

**Deep Dives**

**Q:** How would you design the system to ensure that swipe actions are processed both consistently and rapidly, so that when a user likes someone who has already liked them—even if only moments before—they are immediately notified of the match?

> If we try, we can do this with Cassandra also. We can try to enforce shared single partition transactions. Or they are, I think, called low, lightweight transactions in Cassandra. But the better approach or the safe approach here can be Redis. We introduce a Redis layer. a Redis cluster. Which Stripe service easily checks and all and and checking whether a match, a swipe exists. A reverse swipe exists or a match exists. Can we single atomic transaction with Lua script in Redis? If, it is able to detect match, it sends out notifications. Logs, that match in database. Cassandra. So Cassandra is our durable layer, and Redis is our in-memory layer for quick checking the reverse swipes or matches. This introduces another component to our design. which will add management, et cetera, of the Redis cluster, but it should be acceptable.

**Q:** How would you make the Redis atomic match creation flow idempotent so retries from the client or the swipe service do not create duplicate matches or inconsistent Redis and Cassandra state?

> We'll set the next command. While setting the key, we can ask Redis to create it, create this key only if it does not exist earlier. This can be a simple way. to check in Reddit. And if this already exists in Redis, we can simply not create a record in our Cassandra.

**Q:** How can we ensure low latency for feed/stack generation?

> We can use a combination of pre-computed field. And I run time-generated field. All the profile data via CDC lines up in Elasticsearch, which is a read optimizer, read heavy database. This will help query based on all the user preferences whenever a runtime stack is needed. What this runtime stack will only be needed when a particular user has exhausted all the stack match stack presented it too. from the stack cache. A cron runs periodically. on profile DB. It updates the Redis stack cache for for active users. We can maybe optimize this number of users for whom we are pre-computing the. feed. Now the client will reach out to profile service. The profile service will check if the stack cache has a stack for that user to present. It presents that user with that stack. And then returns it. If no cache present for that user, or the previously present previously presented stack has been exhausted. I'll reach out to Elasticsearch, get the stack again. and return to. client.

**Q:** How can the system avoid showing user profiles that the user has previously swiped on?

> We need to store the users. A user has swiped on. Initially, we can keep it on client. If it's manageable. And when we get the stack back, maybe filter out all the client. All the IDs. Swiped IDs which exist on client. But as user keeps on swiping more, this data on client will be hard to manage. And won't be ever available to us at the full time generation. feed generation time. So this can be moved to other discussion. Let's say we are repurposing our swipe cache. to be used here. And then check it. But that also after extensive swipe history will get low. So rather than keeping a plain list, of all the users a user has swiped on, let's keep a bloom filter for users with large swipe history. The bloom filter, while it might give some it might filter out some profiles which you have not swiped on. We'll never let you see. a profile which you have swiped on. That can be a good case, though the bloom filter will have to be managed. And that adds a little bit of complexity to our design. A bloom filter is easy to recreate with the swipe data, but that would be computationally expensive in the event of a node outage.

**Q:** You mentioned Bloom filters may need to be recreated after a node outage. How would you handle rebuilding or recovering that per user filter state while keeping feed requests fast and avoiding long periods of bad filtering behavior?

> If our Redis has an, swipe cache has a node of age, we will need to recreate our bloom filters for extensive, users with extensive. So I history. Let's say we have a cron which runs whenever our swipe cache goes down. It filters users with large wife history and tries to rebuild their bloom filter. While this is happening, the users the users with extensive strife history can normally use the app. But the, the check for them might be a little bit slow. While we are rebuilding the cache. the bloom filter. swipe for our swipe cache. We can directly query our index. column of our swipe DB. which will. help. keep things running till our bloom filter is ready for. filtering the profiles.

​