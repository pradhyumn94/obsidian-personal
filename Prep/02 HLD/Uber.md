---
status: Done
category: Mobility
date: 2026-12-19
---

# Design a Ride-Sharing Service Like Uber - Practice Notes

### Design a Ride-Sharing Service Like Uber Guided Practice - December 19, 2026

![[Excalidraw/Uber.excalidraw.md]]

<!-- EXCALIDRAW_PRACTICE practiceId="cmxu3phvt0nr201adpz8fkdae" -->

#### Key Takeaways

**Requirements**

* When defining non-functional requirements for a matching system, always specify latency targets (e.g. under 60 seconds for ride matching), consistency guarantees (strong consistency to prevent double-booking), and scale thresholds (e.g. 100K+ concurrent requests during surge). These three dimensions give your design clear goals to optimize for.

* Listing out-of-scope items explicitly during requirements gathering is a strong interview habit. It shows you can prioritize and prevents scope creep, which helps you go deeper on the core problem rather than spreading your design too thin.

**Core Entities**

* Separating Location from Driver as its own entity makes real-time location updates more efficient. Instead of rewriting the entire Driver record every few seconds, you only update a lightweight Location record, reducing write overhead on a high-frequency operation.

* Separating Fare from Ride gives you flexibility for surge pricing logic, fare breakdowns, and historical fare analysis without bloating the Ride table. It also makes it easier to store multiple fare estimates or adjustments tied to a single ride.

**API**

* RESTful API endpoints should use plural nouns for resource names. Use POST /fares instead of POST /fare because REST treats endpoints as collections of resources, and plural naming makes the API consistent and predictable for other developers.

**High Level Design**

* When a rider requests a ride, the system must first validate that the fareId exists and is not stale before creating a Ride record. This prevents the system from committing to a ride that references a missing or outdated estimate.

* A newly created Ride record should always be stored with an explicit initial status like 'requested'. This status field is what drives the ride lifecycle forward and lets other services know what stage the ride is in.

* Driver location data must be continuously updated by a dedicated location service that receives GPS pings from the driver client every few seconds. Without this update path, the matching service has no reliable way to know which drivers are actually nearby at the moment a ride is requested.

* The driver notification flow must be a complete loop. The matching service picks a candidate driver, the notification service sends ride details including pickup coordinates and estimated fare, the driver client calls an acceptRide or declineRide endpoint, and the ride service updates the ride status based on the response. Stopping at the notification step leaves the backend with no way to assign or reassign the ride.

**Deep Dives**

* A Redis distributed lock works by doing an atomic SET NX (set if not exists) with a TTL before dispatching a request to a driver. This is stronger than a database lock table because the check and the write happen in one atomic step, so two workers cannot both read 'free' and both proceed. The lock key is the driver ID, the TTL matches your response window (e.g. 10 seconds), and you release it on accept or decline.

* A fencing token is a monotonically increasing number attached to each lock acquisition. When a worker acquires a lock, it gets token N. Any downstream write (like updating driver status) must include a conditional check that the token still matches. This rejects late-arriving stale responses from crashed or slow workers, preventing a second dispatch from succeeding after the lock has already expired.

* When using a message queue to decouple ride creation from ride matching, workers must only acknowledge a message after successfully processing it, not when they receive it. This is called at-least-once delivery. If a worker crashes mid-processing and has not acknowledged, the queue redelivers the message to another worker so no ride request is silently dropped.

* Partitioning a Kafka queue by geographic region (e.g. city or region) isolates surges so a spike in one city does not slow down matching everywhere else. The tradeoff is that finer partitions (per city) give better isolation but require more partitions and consumer groups to manage, while coarser partitions (per region) are simpler but a large region can still bleed across nearby areas. Each partition should have its own dedicated pool of matching workers.

​

#### My Answers

**Requirements**

**Q:** What are the non-functional requirements of the system?

> Ride matching low latency (<1 min) High consistency in ride match (Driver:Ride 1:1) Surge of traffic (>100K) Out of scope GDPR and other data laws Scheduling rides and choosing type of vehicle Backups etc

**Core Entities**

**Q:** What are the core entities of the system?

> Rider Ride Location Fare Driver

**API**

**Q:** What are the external APIs that your system will expose in order to satisfy the functional requirements?

> POST /fare -----------> Fare\
> Body: {\
> pickup,\
> dropLocation\
> }\
> POST /rides ----------> Ride\
> Body: {\
> fareId\
> }\
> POST /drivers/location ----------> Success/Error\
> Body: {\
> lat, long\
> }\
> PATCH /rides/:rideId ----------------> Ride Body: { accept/deny } userId/driverId is present in the session cookie or JWT and not in the body or path params

**High Level Design**

**Q:** How would you give users a estimated fare based on their start location and destination?

> Further client will reach out to API gateway. which will take care of. routing, authentication, authorization. And then API gateway will connect to face service, which with input needed for. prepare estimate. Face service would get distance and traffic. from a third party mapping service, for example, Google Maps or any other similar service. Calculate the fare, save that fare to estimate to DB with the ID. pickup location, drop location, and any other details needed. Return it back to rider client.

**Q:** How will riders be able to request a ride based on the estimated fare?

> The other client will reach out to share in right service via API gateway. With share ID as its input. Share ID, share service will then check whether this is a valid share ID. If it's a valid share ID, that user is accepted. Then create a entry in right table. And then call the right matching service. ID. And return that ID to the leder client also.

**Q:** How does your system match riders to the best driver for their ride?

> Now, the driver client comes into play. The driver client will keep updating its location—let's say, every five seconds—to the database. It will go through the API gateway, and then the location service will update the location in the database. For fair and right service, we'll call the right matching service with the right ID. The ride matching service will reach out to the DB to get the nearest travel locations of, let's say, the top five rated drivers that are available. Then it will keep trying those drivers to match with the right rider. It will give each driver ten seconds to accept or deny the ride and then keep moving through this list.

**Q:** How does your system notify matched drivers and allow them to accept/decline rides?

> Drive matching service, well, not if. Send notification through notification service through the drive client. This notification will haveright details. Which user is requesting the right. From where to where the right is being requested, pickup and drop locations, how much is the estimated fare. All those details. Driver will then have ten seconds to either accept the ride or decline the ride. When driver accepts or declines the ride, it will again go to fare and ride service, which will update. The ride table. Which will update the like they will, if. That I were accepted otherwise. The matching service will keep on retrying.

**Deep Dives**

**Q:** How can you handle the high write throughput from drivers sending location updates every couple seconds and efficiently perform proximity searches for matching?

> If it's you the platform has six million drivers, let's say at any given point of time, half of the drivers are online, that's extremely, and every five seconds they are publishing their location. to the location service. That will come out to be around six hundred K transactions per second, which is too much. for any database to handle. We can try to batch them. But, though it will reduce the transactions per second or writes per second to the database. But it will induce a latency while the write matching service will query the database. So we need something which can handle this missed traffic. But also be accurate. all the time. So rather than writing every location update to a database, let's write to a Redis cluster. which will keep track of location for every driver. The Redis cluster can handle this amount of load. Also the ride matching service can directly query Redis for driver, driver servicingity, because Redis works on something called geohash. which makes it easier to query. geographical data. Given l-longitude and latitude, it can easily query nearest drivers. We cna also work on reducing updates by drivers stationary drivers don't need to publish location and other ways

**Q:** How do we guarantee each driver receives at most one ride request at a time?

> In a place with many, many riders requesting a ride, same ride can land up on the, on a particular driver, so we need to ensure that every driver gets a single ride request at one point of time. So, we need a lock. At the driver level. We are going ahead with a distributed lock. Global distributed lock that our Redis cluster can have that lock. So right matching service while sending a request, right request. to a driver will create a lock in our Redis cluster. And other servers trying to get the lock on. The same driver will fail. This is said with a particular TTL, let's say, 10 seconds. After 10 seconds, if the driver has not accepted the ride, or the notification expired, he is free to take. Next, next sequence. That way we can ensure a particular driver always has a single ride. Notification.

**Q:** How would you handle the case where the lock expires at almost the same moment a driver accepts the request so that you do not accidentally let a second ride request reach that same driver?

> We can use a monotonic fencing token. Locky pock. Tied to the offer and enforce an atomic conditional. Status state machine transition. Between available. To offering. To assigned. On acceptance. So an expired lock cannot second dispatch. Overriding a winning ride. Pair that with a short server side grace window and an immediate. Driver unavailable cancellation event to retract any racing offer.

**Q:** How can we ensure no ride requests are dropped during peak demand periods?

> We can introduce a matching queue. between our fair and right service and a matching service. All the matching requests land up here. Then right matching service keeps on. Picking from. this message queue. this ride matching queue, and keep on matching. This will handle our peak demand. Time periods. To scale it further, we can horizontally scale our ride matching service when the load increases. or the queues grow beyond a certain thresholds.

**Q:** How would your queue based design behave if one city suddenly gets a huge burst of ride requests while other cities stay normal, and what tradeoffs would you consider in how you split that workload across queues or workers?

> In a single queue, our queue can be sharded. Let's say we are using Kafka, Kafka can be sharded based on geographical locations or the region. And so that one high demand reason does not affect every ride matching. service.

​