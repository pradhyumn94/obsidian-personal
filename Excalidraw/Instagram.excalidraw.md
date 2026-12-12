---
excalidraw-plugin: parsed
tags: [excalidraw]
---

See also: [[Instagram]].

# Excalidraw Data

## Text Elements
Design a Photo Sharing App Like Instagram ^hi-title-cmw0yg2981n7401ad9sa0ds97

Instagram is a social media platform primarily focused on visual content, allowing users to share photos and videos with their
followers. ^hi-subtitle-cmw0yg2981n7501adg8a62etw

Example ^hi-cmw0yg2981n7801ad7vov4sfd

Non-Functional Requirements:
- Availability > consistency
- Low latency feed gen
- System should be scalable
- ... ^hi-cmw0yg2981n7701adcjh47yqj

Functional Requirements ^hi-cmw0yg2991n7901adcc3ih81o

1. Users should be able to create posts featuring photos, videos, and a simple caption
2. Users should be able to follow other users
3. Users should be able to see a chronological feed of posts from the users they
follow ^hi-cmw0yg2991n7a01adh51qf331

System Scale ^hi-cmw0yg2991n7b01adcpid2ap3

- 500M DAU with 100M posts per day ^hi-cmw0yg2991n7c01adeqdua5cw

Non-Functional Requirements ^hi-cmw0yg2991n7d01ad1w51cxwr

1. Availability >> consistency for photos and videos
2. Feed response time << 500ms
3. Photo and videos should render with minimal latency
4. Scalable upto 500M DAU with 100M posts

Out of scope:
1. Authorization and authentication
2. GDPR compliance and other countries rule compliance
3. Analytics about users and posts     ^fE4H1dkAe1CEbmB88rOtl

Example ^hi-cmw0ynfyy000y3b6xn0nmc9ey

Core Entities
- User
- Tweet
- Follow
         ^hi-cmw0ynfyy000x3b6x4gob3o1r

Core Entities ^hi-cmw0ynfyy000z3b6x0rh979dz


Post: will have user and media. Image and video post not separate. 

Media: can be images/videos.

Follow: relationship between two users

User: client of our system, will have user details  ^4XftuYvuBdqBbXBbTdsuM

Example ^hi-cmw0ysnpk001p3b6x8cwg52nd

GET /feed -> Tweet[]

POST /tweets -> Tweet
body: {
    content: string
}

POST /follows -> void
{
    userId: string
} ^hi-cmw0ysnpk001o3b6xfnly1t17

API Routes ^hi-cmw0ysnpk001q3b6xri06vavb




GET /feed?limit={pageSize}&from={cursor} -------------> posts[]


POST /posts ----------------------------------------> postId
{
  "media": mediaUploadId, // uploaded directly using presigned-uploads
  "caption": "My cool photo!",
} ^yz_jHP3ACyMM6tXrkGLwC

POST /follows ----------------------------------------> {success:true/false}
{
  "followedUserId": "123"
}



 ^WmuRI60yJYhbesEMvbgSe

High-Level Design ^hi-cmw0z78jy002r3b6xbhgiin3a

Simple Example ^hi-cmw0z78jy002u3b6xe6lv29k8

Client ^hi-cmw0z78jy002w3b6xmb63zv3f

Server ^hi-cmw0z78jy002z3b6xn2109n29

DB ^hi-cmw0z78jy00323b6x5ucs6lg0

Client ^R-xS9YR0OxW9LDYqQyZpU

API Gateway
-routing
-authentication ^7CQhzk22_A-nd_KEI2tNS

Post service ^Cumjx9H8Gd9PCDiOMbZnN

DB
Postgres ^eWPJW1GPBAxBQlMUewI7G

S3 like
Block
Storage ^A2GgStqVxovh5pDP6Y0xo

upload via pre-signed urls ^T3AH-B8cSWANgjF7Zdr4Z

createPost(mediaUploadIds,caption) ^CFETW0YnxAfw6f2PRC-u1

PostTable
-id
-userId
-mediaIds
-caption
-createdAt
-... ^KPAzoP8ns2I7yowXmADJu

Follower service ^-N5MdLJbj18B090hBT2nA

FollowerTable
-followedId
-followerId
-followedAt ^OkCgxtJSu8JftxqvNF-PL

follow(followedUserId) ^hr5l6jn6CzZAbFweYBYWP

Message queue
-store post ids  ^piSQHSGJvuWvlgf24WgOM

Async feed
generators ^167hL57rDIxoumzQtPwCQ

Feed cache
Redis with
durability ^Iwq7oZBwnYvJ9EojKIk6v

CDN ^mIoRmKhlGVOV5saw8VOk0

media download ^xTbdDs9l1bSy7Y501xnsK

Media processors ^U3qy7Z2wSspl1glEoG985

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://www.hellointerview.com",
  "elements": [
    {
      "frameId": null,
      "index": "a0",
      "type": "text",
      "version": 2,
      "versionNonce": 1118217403,
      "isDeleted": false,
      "id": "hi-title-cmw0yg2981n7401ad9sa0ds97",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 0,
      "y": 0,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 1201.171875,
      "height": 62.5,
      "seed": 850581521.5373074,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501773,
      "link": null,
      "locked": true,
      "fontSize": 50,
      "fontFamily": 3,
      "text": "Design a Photo Sharing App Like Instagram",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Design a Photo Sharing App Like Instagram",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a1",
      "type": "text",
      "version": 2,
      "versionNonce": 470767733,
      "isDeleted": false,
      "id": "hi-subtitle-cmw0yg2981n7501adg8a62etw",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 0,
      "y": 100,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 2214.84375,
      "height": 75,
      "seed": 408133778.781572,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "Instagram is a social media platform primarily focused on visual content, allowing users to share photos and videos with their\nfollowers.",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Instagram is a social media platform primarily focused on visual content, allowing users to share photos and videos with their\nfollowers.",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a2",
      "id": "hi-work-area-static-functional-requirements",
      "type": "rectangle",
      "x": 0,
      "y": 300,
      "width": 1250,
      "height": 430,
      "angle": 0,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 390441649.79197603,
      "version": 1,
      "versionNonce": 1380179195,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726501363,
      "link": null,
      "locked": true
    },
    {
      "frameId": null,
      "index": "a3",
      "id": "hi-work-area-requirements",
      "type": "rectangle",
      "x": 0,
      "y": 780,
      "width": 1250,
      "height": 320,
      "angle": 0,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 666381870.0413029,
      "version": 1,
      "versionNonce": 1244709941,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726501363,
      "link": null,
      "locked": true
    },
    {
      "frameId": null,
      "index": "a4",
      "id": "hi-cmw0yg2981n7601ad7m6n0kn4",
      "type": "arrow",
      "x": -210,
      "y": 812,
      "width": 171.5,
      "height": 33,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 976068867.1371521,
      "version": 1,
      "versionNonce": 1096058267,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726501363,
      "link": null,
      "locked": true,
      "points": [
        [
          0,
          0
        ],
        [
          72.5,
          -33
        ],
        [
          171.5,
          -13.75
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-work-area-requirements",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "triangle"
    },
    {
      "frameId": null,
      "index": "a5",
      "type": "text",
      "version": 2,
      "versionNonce": 1904760155,
      "isDeleted": false,
      "id": "hi-cmw0yg2981n7801ad7vov4sfd",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 823,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 82.03125,
      "height": 25,
      "seed": 356797461.4731617,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "Example",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Example",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a6",
      "type": "text",
      "version": 2,
      "versionNonce": 165052885,
      "isDeleted": false,
      "id": "hi-cmw0yg2981n7701adcjh47yqj",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 857,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 262.5,
      "height": 100,
      "seed": 418911392.42119646,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "Non-Functional Requirements:\n- Availability > consistency\n- Low latency feed gen\n- System should be scalable\n- ...",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Non-Functional Requirements:\n- Availability > consistency\n- Low latency feed gen\n- System should be scalable\n- ...",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a7",
      "type": "text",
      "version": 2,
      "versionNonce": 103477755,
      "isDeleted": false,
      "id": "hi-cmw0yg2991n7901adcc3ih81o",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 340,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 404.296875,
      "height": 37.5,
      "seed": 172230690.2944517,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "Functional Requirements",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Functional Requirements",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a8",
      "type": "text",
      "version": 2,
      "versionNonce": 2075230005,
      "isDeleted": false,
      "id": "hi-cmw0yg2991n7a01adh51qf331",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 420,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 1007.8125,
      "height": 100,
      "seed": 88870504.46219602,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "1. Users should be able to create posts featuring photos, videos, and a simple caption\n2. Users should be able to follow other users\n3. Users should be able to see a chronological feed of posts from the users they\nfollow",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "1. Users should be able to create posts featuring photos, videos, and a simple caption\n2. Users should be able to follow other users\n3. Users should be able to see a chronological feed of posts from the users they\nfollow",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "a9",
      "type": "text",
      "version": 2,
      "versionNonce": 1905326747,
      "isDeleted": false,
      "id": "hi-cmw0yg2991n7b01adcpid2ap3",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 586,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 140.625,
      "height": 25,
      "seed": 683426139.7047184,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "System Scale",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "System Scale",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aA",
      "type": "text",
      "version": 2,
      "versionNonce": 1745211541,
      "isDeleted": false,
      "id": "hi-cmw0yg2991n7c01adeqdua5cw",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 616,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 398.4375,
      "height": 25,
      "seed": 446441886.28483003,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "- 500M DAU with 100M posts per day",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "- 500M DAU with 100M posts per day",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aB",
      "type": "text",
      "version": 2,
      "versionNonce": 1617751867,
      "isDeleted": false,
      "id": "hi-cmw0yg2991n7d01ad1w51cxwr",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 820,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 474.609375,
      "height": 37.5,
      "seed": 510603839.80349064,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726501774,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "Non-Functional Requirements",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Non-Functional Requirements",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "id": "fE4H1dkAe1CEbmB88rOtl",
      "type": "text",
      "x": 55.16927083333337,
      "y": 868.7630208333334,
      "width": 632.8125,
      "height": 216,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aC",
      "roundness": null,
      "seed": 566271099,
      "version": 422,
      "versionNonce": 714009883,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726825895,
      "link": null,
      "locked": false,
      "text": "1. Availability >> consistency for photos and videos\n2. Feed response time << 500ms\n3. Photo and videos should render with minimal latency\n4. Scalable upto 500M DAU with 100M posts\n\nOut of scope:\n1. Authorization and authentication\n2. GDPR compliance and other countries rule compliance\n3. Analytics about users and posts    ",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "1. Availability >> consistency for photos and videos\n2. Feed response time << 500ms\n3. Photo and videos should render with minimal latency\n4. Scalable upto 500M DAU with 100M posts\n\nOut of scope:\n1. Authorization and authentication\n2. GDPR compliance and other countries rule compliance\n3. Analytics about users and posts    ",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "frameId": null,
      "index": "aD",
      "id": "hi-work-area-core-entities",
      "type": "rectangle",
      "x": 0,
      "y": 1150,
      "width": 1250,
      "height": 400,
      "angle": 0,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 185558992.94756496,
      "version": 1,
      "versionNonce": 2400859,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726845594,
      "link": null,
      "locked": true
    },
    {
      "frameId": null,
      "index": "aE",
      "id": "hi-cmw0ynfyy000w3b6x2714g9ko",
      "type": "arrow",
      "x": -210,
      "y": 1190,
      "width": 171.5,
      "height": 33,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 352876917.49217445,
      "version": 1,
      "versionNonce": 2075231445,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793726845594,
      "link": null,
      "locked": true,
      "points": [
        [
          0,
          0
        ],
        [
          72.5,
          -33
        ],
        [
          171.5,
          -13.75
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-work-area-core-entities",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "triangle"
    },
    {
      "frameId": null,
      "index": "aF",
      "type": "text",
      "version": 1,
      "versionNonce": 1974836987,
      "isDeleted": false,
      "id": "hi-cmw0ynfyy000y3b6xn0nmc9ey",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 1201,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 255,
      "height": 27.5,
      "seed": 513117881.1181384,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726845594,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "Example",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Example",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aG",
      "type": "text",
      "version": 1,
      "versionNonce": 557064757,
      "isDeleted": false,
      "id": "hi-cmw0ynfyy000x3b6x4gob3o1r",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 1235,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 255,
      "height": 100,
      "seed": 430125925.151126,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726845594,
      "link": null,
      "locked": true,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "Core Entities\n- User\n- Tweet\n- Follow\n        ",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Core Entities\n- User\n- Tweet\n- Follow\n        ",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aH",
      "type": "text",
      "version": 1,
      "versionNonce": 1430128539,
      "isDeleted": false,
      "id": "hi-cmw0ynfyy000z3b6x0rh979dz",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 1200,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 1000,
      "height": 50,
      "seed": 17686240.6837236,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793726845594,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "Core Entities",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Core Entities",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "id": "4XftuYvuBdqBbXBbTdsuM",
      "type": "text",
      "x": 57.421875,
      "y": 1257.9557291666667,
      "width": 785.15625,
      "height": 192,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aI",
      "roundness": null,
      "seed": 604817787,
      "version": 354,
      "versionNonce": 256380315,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727075006,
      "link": null,
      "locked": false,
      "text": "\nPost: will have user and media. Image and video post not separate. \n\nMedia: can be images/videos.\n\nFollow: relationship between two users\n\nUser: client of our system, will have user details ",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "\nPost: will have user and media. Image and video post not separate. \n\nMedia: can be images/videos.\n\nFollow: relationship between two users\n\nUser: client of our system, will have user details ",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "frameId": null,
      "index": "aJ",
      "id": "hi-work-area-api",
      "type": "rectangle",
      "x": 0,
      "y": 1600,
      "width": 1250,
      "height": 900,
      "angle": 0,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 255894698.69842973,
      "version": 1,
      "versionNonce": 1483711195,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727088905,
      "link": null,
      "locked": true
    },
    {
      "frameId": null,
      "index": "aK",
      "id": "hi-cmw0ysnpk001n3b6x1n0n5jtd",
      "type": "arrow",
      "x": -210,
      "y": 1690,
      "width": 171.5,
      "height": 33,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 752323530.8760045,
      "version": 1,
      "versionNonce": 1643433045,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727088905,
      "link": null,
      "locked": true,
      "points": [
        [
          0,
          0
        ],
        [
          72.5,
          -33
        ],
        [
          171.5,
          -13.75
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-work-area-api",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "triangle"
    },
    {
      "frameId": null,
      "index": "aL",
      "type": "text",
      "version": 1,
      "versionNonce": 2110558075,
      "isDeleted": false,
      "id": "hi-cmw0ysnpk001p3b6x8cwg52nd",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 1701,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 255,
      "height": 27.5,
      "seed": 605937402.283185,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727088905,
      "link": null,
      "locked": true,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "Example",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Example",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aM",
      "type": "text",
      "version": 1,
      "versionNonce": 2124577205,
      "isDeleted": false,
      "id": "hi-cmw0ysnpk001o3b6xfnly1t17",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": -270,
      "y": 1735,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 255,
      "height": 220,
      "seed": 503651123.40924454,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727088905,
      "link": null,
      "locked": true,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "GET /feed -> Tweet[]\n\nPOST /tweets -> Tweet\nbody: {\n    content: string\n}\n\nPOST /follows -> void\n{\n    userId: string\n}",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "GET /feed -> Tweet[]\n\nPOST /tweets -> Tweet\nbody: {\n    content: string\n}\n\nPOST /follows -> void\n{\n    userId: string\n}",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aN",
      "type": "text",
      "version": 1,
      "versionNonce": 237168667,
      "isDeleted": false,
      "id": "hi-cmw0ysnpk001q3b6xri06vavb",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 50,
      "y": 1650,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 1000,
      "height": 50,
      "seed": 230759041.56966144,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727088905,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "API Routes",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "API Routes",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "id": "yz_jHP3ACyMM6tXrkGLwC",
      "type": "text",
      "x": 53.281250000000114,
      "y": 1713.5221354166667,
      "width": 820.3125,
      "height": 264,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aO",
      "roundness": null,
      "seed": 988248571,
      "version": 165,
      "versionNonce": 1281202485,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727738198,
      "link": null,
      "locked": false,
      "text": "\n\n\nGET /feed?limit={pageSize}&from={cursor} -------------> posts[]\n\n\nPOST /posts ----------------------------------------> postId\n{\n  \"media\": mediaUploadId, // uploaded directly using presigned-uploads\n  \"caption\": \"My cool photo!\",\n}",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "\n\n\nGET /feed?limit={pageSize}&from={cursor} -------------> posts[]\n\n\nPOST /posts ----------------------------------------> postId\n{\n  \"media\": mediaUploadId, // uploaded directly using presigned-uploads\n  \"caption\": \"My cool photo!\",\n}",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "WmuRI60yJYhbesEMvbgSe",
      "type": "text",
      "x": 57.740885416666686,
      "y": 2223.8411458333335,
      "width": 890.625,
      "height": 192,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aP",
      "roundness": null,
      "seed": 927872725,
      "version": 322,
      "versionNonce": 581395259,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727691187,
      "link": null,
      "locked": false,
      "text": "POST /follows ----------------------------------------> {success:true/false}\n{\n  \"followedUserId\": \"123\"\n}\n\n\n\n",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "POST /follows ----------------------------------------> {success:true/false}\n{\n  \"followedUserId\": \"123\"\n}\n\n\n\n",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "frameId": null,
      "index": "aQ",
      "id": "hi-work-area-high-level-design",
      "type": "rectangle",
      "x": 1300,
      "y": 300,
      "width": 3500,
      "height": 2200,
      "angle": 0,
      "strokeColor": "#299a8d",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 10,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 724986709.6113833,
      "version": 1,
      "versionNonce": 1449571643,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": true
    },
    {
      "frameId": null,
      "index": "aR",
      "type": "text",
      "version": 1,
      "versionNonce": 813076469,
      "isDeleted": false,
      "id": "hi-cmw0z78jy002r3b6xbhgiin3a",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 1350,
      "y": 350,
      "strokeColor": "#000000",
      "backgroundColor": "transparent",
      "width": 1000,
      "height": 50,
      "seed": 623050279.1774296,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": true,
      "fontSize": 30,
      "fontFamily": 3,
      "text": "High-Level Design",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "High-Level Design",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aS",
      "id": "hi-cmw0z78jy002s3b6xwdj0dcv5",
      "type": "arrow",
      "x": 5150,
      "y": 520,
      "width": 280,
      "height": 60,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 381970955.74272543,
      "version": 1,
      "versionNonce": 603084251,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          -100,
          -60
        ],
        [
          -280,
          -25
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-work-area-high-level-design",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "triangle"
    },
    {
      "frameId": null,
      "index": "aT",
      "type": "text",
      "version": 1,
      "versionNonce": 191547733,
      "isDeleted": false,
      "id": "hi-cmw0z78jy002u3b6xe6lv29k8",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 5150,
      "y": 540,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 1000,
      "height": 50,
      "seed": 3779735.9994310443,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "fontSize": 20,
      "fontFamily": 3,
      "text": "Simple Example",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Simple Example",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aU",
      "id": "hi-cmw0z78jy002v3b6xw8pblxxz",
      "type": "rectangle",
      "x": 5150,
      "y": 570,
      "width": 100,
      "height": 100,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 919618454.8108267,
      "version": 1,
      "versionNonce": 1283515003,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false
    },
    {
      "frameId": null,
      "index": "aV",
      "type": "text",
      "version": 1,
      "versionNonce": 1649465013,
      "isDeleted": false,
      "id": "hi-cmw0z78jy002w3b6xmb63zv3f",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 5180,
      "y": 612,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 20,
      "height": 20,
      "seed": 382013033.92382824,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "Client",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Client",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aW",
      "id": "hi-cmw0z78jy002x3b6x7y81nprg",
      "type": "arrow",
      "x": 5260,
      "y": 620,
      "width": 50,
      "height": 0,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 141642613.59777087,
      "version": 1,
      "versionNonce": 1221909275,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          50,
          0
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-cmw0z78jy002v3b6xw8pblxxz",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "frameId": null,
      "index": "aX",
      "id": "hi-cmw0z78jy002y3b6xa6neybjn",
      "type": "rectangle",
      "x": 5320,
      "y": 520,
      "width": 100,
      "height": 200,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 565207081.3865081,
      "version": 1,
      "versionNonce": 2144221205,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false
    },
    {
      "frameId": null,
      "index": "aY",
      "type": "text",
      "version": 1,
      "versionNonce": 1432403899,
      "isDeleted": false,
      "id": "hi-cmw0z78jy002z3b6xn2109n29",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 5340,
      "y": 612,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 20,
      "height": 20,
      "seed": 744260855.2952679,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "Server",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Server",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "frameId": null,
      "index": "aZ",
      "id": "hi-cmw0z78jy00303b6xfadd160m",
      "type": "arrow",
      "x": 5430,
      "y": 620,
      "width": 50,
      "height": 0,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 2
      },
      "seed": 943550130.9958645,
      "version": 1,
      "versionNonce": 1037593973,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          50,
          0
        ]
      ],
      "elbowed": false,
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "hi-cmw0z78jy002y3b6xa6neybjn",
        "focus": 0,
        "gap": 0
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "frameId": null,
      "index": "aa",
      "id": "hi-cmw0z78jy00313b6x3d1jszbl",
      "type": "rectangle",
      "x": 5490,
      "y": 570,
      "width": 100,
      "height": 100,
      "angle": 0,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 167193652.11854887,
      "version": 1,
      "versionNonce": 2085032027,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false
    },
    {
      "frameId": null,
      "index": "ab",
      "type": "text",
      "version": 1,
      "versionNonce": 464844501,
      "isDeleted": false,
      "id": "hi-cmw0z78jy00323b6x5ucs6lg0",
      "fillStyle": "hachure",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "angle": 0,
      "x": 5520,
      "y": 612,
      "strokeColor": "#B8B8B8",
      "backgroundColor": "transparent",
      "width": 20,
      "height": 20,
      "seed": 431999040.64036196,
      "groupIds": [],
      "roundness": null,
      "boundElements": [],
      "updated": 1793727769102,
      "link": null,
      "locked": false,
      "fontSize": 16,
      "fontFamily": 3,
      "text": "DB",
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "DB",
      "lineHeight": 1.25,
      "autoResize": true
    },
    {
      "id": "pFe7_aGzyKmguv0rgH5u3",
      "type": "rectangle",
      "x": 1425.3977130001203,
      "y": 934.049921940589,
      "width": 122.46625628416541,
      "height": 37.751163307656725,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ac",
      "roundness": {
        "type": 3
      },
      "seed": 335107125,
      "version": 392,
      "versionNonce": 169866901,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "R-xS9YR0OxW9LDYqQyZpU"
        },
        {
          "id": "CV5vSZj1ElUp7j04ZHebX",
          "type": "arrow"
        }
      ],
      "updated": 1793729864835,
      "link": null,
      "locked": false
    },
    {
      "id": "R-xS9YR0OxW9LDYqQyZpU",
      "type": "text",
      "x": 1451.474591142203,
      "y": 940.9255035944174,
      "width": 70.3125,
      "height": 24,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "acV",
      "roundness": null,
      "seed": 807931611,
      "version": 204,
      "versionNonce": 1453200149,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728924600,
      "link": null,
      "locked": false,
      "text": "Client",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "pFe7_aGzyKmguv0rgH5u3",
      "originalText": "Client",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "gfJyZ_YY8y2xuJ6aAityL",
      "type": "rectangle",
      "x": 1684.5169675138104,
      "y": 837.9832804748943,
      "width": 203.50153740950765,
      "height": 228.27011271851404,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ad",
      "roundness": {
        "type": 3
      },
      "seed": 827223285,
      "version": 1586,
      "versionNonce": 910789979,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "7CQhzk22_A-nd_KEI2tNS"
        },
        {
          "id": "fBksH32YIl4-zmze7zMAn",
          "type": "arrow"
        },
        {
          "id": "Ur94SmvlE0h9N2TgV-u0J",
          "type": "arrow"
        },
        {
          "id": "zxYyKubEF9wtUj4xLcZSw",
          "type": "arrow"
        }
      ],
      "updated": 1793728916117,
      "link": null,
      "locked": false
    },
    {
      "id": "7CQhzk22_A-nd_KEI2tNS",
      "type": "text",
      "x": 1698.3771112185643,
      "y": 916.1183368341513,
      "width": 175.78125,
      "height": 72,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ae",
      "roundness": null,
      "seed": 1658015195,
      "version": 1364,
      "versionNonce": 235219451,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916117,
      "link": null,
      "locked": false,
      "text": "API Gateway\n-routing\n-authentication",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "gfJyZ_YY8y2xuJ6aAityL",
      "originalText": "API Gateway\n-routing\n-authentication",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "XM1XZ-xF0KuLFIpLhODB1",
      "type": "rectangle",
      "x": 2102.5047510772138,
      "y": 861.2865193442705,
      "width": 232.5535196071387,
      "height": 43.34235944410625,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "af",
      "roundness": {
        "type": 3
      },
      "seed": 356165909,
      "version": 851,
      "versionNonce": 542598485,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "Cumjx9H8Gd9PCDiOMbZnN"
        },
        {
          "id": "fBksH32YIl4-zmze7zMAn",
          "type": "arrow"
        },
        {
          "id": "UI7g1XJUGBmw7xyXgxfwq",
          "type": "arrow"
        },
        {
          "id": "ignmCNb87_BTgk83m70nH",
          "type": "arrow"
        },
        {
          "id": "hlyhna-BoUIVT8GQnZmMU",
          "type": "arrow"
        }
      ],
      "updated": 1793729819693,
      "link": null,
      "locked": false
    },
    {
      "id": "Cumjx9H8Gd9PCDiOMbZnN",
      "type": "text",
      "x": 2148.469010880783,
      "y": 870.9576990663236,
      "width": 140.625,
      "height": 24,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ag",
      "roundness": null,
      "seed": 184632885,
      "version": 610,
      "versionNonce": 1384418587,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916117,
      "link": null,
      "locked": false,
      "text": "Post service",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "XM1XZ-xF0KuLFIpLhODB1",
      "originalText": "Post service",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "fBksH32YIl4-zmze7zMAn",
      "type": "arrow",
      "x": 1890.404479576398,
      "y": 893.0417986270437,
      "width": 208.1233487215004,
      "height": 0.973247146433323,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ah",
      "roundness": {
        "type": 2
      },
      "seed": 104664475,
      "version": 2450,
      "versionNonce": 1783924821,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916771,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          208.1233487215004,
          -0.973247146433323
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "gfJyZ_YY8y2xuJ6aAityL",
        "focus": -0.5112042324397614,
        "gap": 2.385974653079984
      },
      "endBinding": {
        "elementId": "XM1XZ-xF0KuLFIpLhODB1",
        "focus": -0.3848093241669249,
        "gap": 3.976922779315373
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "Ur94SmvlE0h9N2TgV-u0J",
      "type": "arrow",
      "x": 1557.287198866467,
      "y": 950.8704734464802,
      "width": 126.26354944845912,
      "height": 1.327234743640247,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ai",
      "roundness": {
        "type": 2
      },
      "seed": 1687916571,
      "version": 1542,
      "versionNonce": 278148885,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916771,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          126.26354944845912,
          1.327234743640247
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": {
        "elementId": "gfJyZ_YY8y2xuJ6aAityL",
        "focus": -0.01006117217929354,
        "gap": 1
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "UI7g1XJUGBmw7xyXgxfwq",
      "type": "arrow",
      "x": 2340.0210122513604,
      "y": 875.9578418347114,
      "width": 66.35267955706013,
      "height": 0.8669967381207471,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aj",
      "roundness": {
        "type": 2
      },
      "seed": 1733136091,
      "version": 2138,
      "versionNonce": 233550645,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916771,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          66.35267955706013,
          -0.8669967381207471
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "XM1XZ-xF0KuLFIpLhODB1",
        "focus": -0.2335301170398689,
        "gap": 4.9627415670079245
      },
      "endBinding": {
        "elementId": "4pgtkWJwMWmGuVqPu3o1z",
        "focus": -0.0896984017925179,
        "gap": 5.22308889148471
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "4pgtkWJwMWmGuVqPu3o1z",
      "type": "ellipse",
      "x": 2411.1342040532604,
      "y": 789.8280448110602,
      "width": 174.73546865067192,
      "height": 154.0914594309586,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ak",
      "roundness": {
        "type": 2
      },
      "seed": 1223053051,
      "version": 1067,
      "versionNonce": 1778232821,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "eWPJW1GPBAxBQlMUewI7G"
        },
        {
          "id": "UI7g1XJUGBmw7xyXgxfwq",
          "type": "arrow"
        },
        {
          "id": "DbFzgXfpfyr646ao9I0vh",
          "type": "arrow"
        },
        {
          "id": "2iTkP3a3Xo4MJZsm2Iujc",
          "type": "arrow"
        }
      ],
      "updated": 1793729953102,
      "link": null,
      "locked": false
    },
    {
      "id": "eWPJW1GPBAxBQlMUewI7G",
      "type": "text",
      "x": 2451.848620980247,
      "y": 842.8942165832582,
      "width": 93.75,
      "height": 48,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "al",
      "roundness": null,
      "seed": 1189327419,
      "version": 851,
      "versionNonce": 110520699,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916117,
      "link": null,
      "locked": false,
      "text": "DB\nPostgres",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "4pgtkWJwMWmGuVqPu3o1z",
      "originalText": "DB\nPostgres",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "GT9klRLL63bCBHWe43Qsd",
      "type": "ellipse",
      "x": 2432.9530857047102,
      "y": 600.72125742915,
      "width": 131.85336715196445,
      "height": 130.95738504293547,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "am",
      "roundness": {
        "type": 2
      },
      "seed": 769829397,
      "version": 662,
      "versionNonce": 1081358133,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "A2GgStqVxovh5pDP6Y0xo"
        },
        {
          "id": "Pjl7B6BmvkoEhv6VgrXDk",
          "type": "arrow"
        },
        {
          "id": "2iTkP3a3Xo4MJZsm2Iujc",
          "type": "arrow"
        }
      ],
      "updated": 1793729953102,
      "link": null,
      "locked": false
    },
    {
      "id": "A2GgStqVxovh5pDP6Y0xo",
      "type": "text",
      "x": 2457.7469392629755,
      "y": 630.3995224454591,
      "width": 82.03125,
      "height": 72,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "an",
      "roundness": null,
      "seed": 670874139,
      "version": 489,
      "versionNonce": 1922098901,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728920366,
      "link": null,
      "locked": false,
      "text": "S3 like\nBlock\nStorage",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "GT9klRLL63bCBHWe43Qsd",
      "originalText": "S3 like Block Storage",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "su9hvuIkMe12x_hK80LyJ",
      "type": "arrow",
      "x": 1504.6845954215871,
      "y": 931.993040313285,
      "width": 919.3289897625789,
      "height": 266.82861870702277,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ao",
      "roundness": {
        "type": 2
      },
      "seed": 798096859,
      "version": 1260,
      "versionNonce": 616966645,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "T3AH-B8cSWANgjF7Zdr4Z"
        }
      ],
      "updated": 1793728916771,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          213.33405351498482,
          -183.9902816333701
        ],
        [
          919.3289897625789,
          -266.82861870702277
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "T3AH-B8cSWANgjF7Zdr4Z",
      "type": "text",
      "x": 1448.3051109830512,
      "y": 436.55817927866536,
      "width": 304.6875,
      "height": 24,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ap",
      "roundness": null,
      "seed": 656543003,
      "version": 28,
      "versionNonce": 933332635,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728044560,
      "link": null,
      "locked": false,
      "text": "upload via pre-signed urls",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "su9hvuIkMe12x_hK80LyJ",
      "originalText": "upload via pre-signed urls",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "CFETW0YnxAfw6f2PRC-u1",
      "type": "text",
      "x": 1916.1913168247384,
      "y": 816.7205348310528,
      "width": 273.92578125,
      "height": 16.50500135244072,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aq",
      "roundness": null,
      "seed": 222958229,
      "version": 869,
      "versionNonce": 720655355,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916117,
      "link": null,
      "locked": false,
      "text": "createPost(mediaUploadIds,caption)",
      "fontSize": 13.7541677937006,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "createPost(mediaUploadIds,caption)",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "KPAzoP8ns2I7yowXmADJu",
      "type": "text",
      "x": 2616.856468596658,
      "y": 819.2340079967435,
      "width": 117.1875,
      "height": 168,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ar",
      "roundness": null,
      "seed": 1040324469,
      "version": 632,
      "versionNonce": 1917414331,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729982574,
      "link": null,
      "locked": false,
      "text": "PostTable\n-id\n-userId\n-mediaIds\n-caption\n-createdAt\n-...",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "PostTable\n-id\n-userId\n-mediaIds\n-caption\n-createdAt\n-...",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "PZ4nnBnZXCg_VeSHsQNJl",
      "type": "rectangle",
      "x": 2113.3783134959176,
      "y": 965.6173963100327,
      "width": 210.63989610918725,
      "height": 68.68761458545532,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "as",
      "roundness": {
        "type": 3
      },
      "seed": 469040539,
      "version": 743,
      "versionNonce": 774785429,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "-N5MdLJbj18B090hBT2nA"
        },
        {
          "id": "zxYyKubEF9wtUj4xLcZSw",
          "type": "arrow"
        },
        {
          "id": "DbFzgXfpfyr646ao9I0vh",
          "type": "arrow"
        }
      ],
      "updated": 1793729310439,
      "link": null,
      "locked": false
    },
    {
      "id": "-N5MdLJbj18B090hBT2nA",
      "type": "text",
      "x": 2124.9482615505112,
      "y": 987.9612036027604,
      "width": 187.5,
      "height": 24,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "at",
      "roundness": null,
      "seed": 809257781,
      "version": 608,
      "versionNonce": 423251701,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729310439,
      "link": null,
      "locked": false,
      "text": "Follower service",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "PZ4nnBnZXCg_VeSHsQNJl",
      "originalText": "Follower service",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "zxYyKubEF9wtUj4xLcZSw",
      "type": "arrow",
      "x": 1891.497819571432,
      "y": 989.5868618402266,
      "width": 212.42516884526412,
      "height": 4.343502764674781,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "au",
      "roundness": {
        "type": 2
      },
      "seed": 1636067419,
      "version": 1830,
      "versionNonce": 1130276949,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729310439,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          212.42516884526412,
          4.343502764674781
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "gfJyZ_YY8y2xuJ6aAityL",
        "focus": 0.3027207876798195,
        "gap": 5.213129443988464
      },
      "endBinding": {
        "elementId": "PZ4nnBnZXCg_VeSHsQNJl",
        "focus": 0.10322717280796889,
        "gap": 10.132679607615955
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "DbFzgXfpfyr646ao9I0vh",
      "type": "arrow",
      "x": 2326.439615509873,
      "y": 999.8567297197538,
      "width": 103.7474752911371,
      "height": 81.28477751432979,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "av",
      "roundness": {
        "type": 2
      },
      "seed": 1873963707,
      "version": 1837,
      "versionNonce": 1316017589,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729310440,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          103.7474752911371,
          -81.28477751432979
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "PZ4nnBnZXCg_VeSHsQNJl",
        "focus": 0.7210264237573986,
        "gap": 2.5591599587173732
      },
      "endBinding": {
        "elementId": "4pgtkWJwMWmGuVqPu3o1z",
        "focus": 0.01415390695048737,
        "gap": 2.5107770686288005
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "OkCgxtJSu8JftxqvNF-PL",
      "type": "text",
      "x": 2776.1709213923937,
      "y": 821.4973651852239,
      "width": 152.34375,
      "height": 96,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "aw",
      "roundness": null,
      "seed": 1551837077,
      "version": 720,
      "versionNonce": 916515253,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729986080,
      "link": null,
      "locked": false,
      "text": "FollowerTable\n-followedId\n-followerId\n-followedAt",
      "fontSize": 20,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "FollowerTable\n-followedId\n-followerId\n-followedAt",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "hr5l6jn6CzZAbFweYBYWP",
      "type": "text",
      "x": 1931.6092737760298,
      "y": 950.2342236938056,
      "width": 206.25,
      "height": 19.2,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ax",
      "roundness": null,
      "seed": 1391055323,
      "version": 670,
      "versionNonce": 651399579,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793728916117,
      "link": null,
      "locked": false,
      "text": "follow(followedUserId)",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "follow(followedUserId)",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "iV16UHLwyy8oJtseS6Pz9",
      "type": "rectangle",
      "x": 1978.7821424683439,
      "y": 1130.9345042821096,
      "width": 192.54036161969316,
      "height": 52.334727055729445,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dotted",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ay",
      "roundness": {
        "type": 3
      },
      "seed": 1397046235,
      "version": 91,
      "versionNonce": 852197589,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ignmCNb87_BTgk83m70nH",
          "type": "arrow"
        },
        {
          "type": "text",
          "id": "piSQHSGJvuWvlgf24WgOM"
        },
        {
          "id": "jOQUlbfZqrARnYfwsIyXP",
          "type": "arrow"
        }
      ],
      "updated": 1793729761210,
      "link": null,
      "locked": false
    },
    {
      "id": "piSQHSGJvuWvlgf24WgOM",
      "type": "text",
      "x": 2000.0523232781904,
      "y": 1137.9018678099744,
      "width": 150,
      "height": 38.4,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "dotted",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "ayG",
      "roundness": null,
      "seed": 1743549301,
      "version": 39,
      "versionNonce": 1219560123,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729744588,
      "link": null,
      "locked": false,
      "text": "Message queue\n-store post ids ",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "iV16UHLwyy8oJtseS6Pz9",
      "originalText": "Message queue\n-store post ids ",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "ignmCNb87_BTgk83m70nH",
      "type": "arrow",
      "x": 2145.770560093937,
      "y": 906.3098125557244,
      "width": 216.11883738819824,
      "height": 214.81236016568005,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "az",
      "roundness": {
        "type": 2
      },
      "seed": 249617403,
      "version": 275,
      "versionNonce": 934662139,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729750703,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          -216.11883738819824,
          157.14170508534835
        ],
        [
          -129.69193102064287,
          214.81236016568005
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "XM1XZ-xF0KuLFIpLhODB1",
        "focus": 0.27994335595421105,
        "gap": 1.6809337673477103
      },
      "endBinding": {
        "elementId": "iV16UHLwyy8oJtseS6Pz9",
        "focus": -0.03729913219460017,
        "gap": 9.81233156070516
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "jOQUlbfZqrARnYfwsIyXP",
      "type": "arrow",
      "x": 2086.9171993174314,
      "y": 1184.1837653936018,
      "width": 52.121564982582186,
      "height": 93.02117824332004,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b00",
      "roundness": {
        "type": 2
      },
      "seed": 1359975061,
      "version": 450,
      "versionNonce": 1507900181,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729777396,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          52.121564982582186,
          93.02117824332004
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "iV16UHLwyy8oJtseS6Pz9",
        "focus": 0.029834737518693425,
        "gap": 1
      },
      "endBinding": {
        "elementId": "s1ysKnMzAiVpLQ4hLzAj8",
        "focus": -0.3467840957399489,
        "gap": 1.4390014459215197
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "s1ysKnMzAiVpLQ4hLzAj8",
      "type": "rectangle",
      "x": 2131.557463152117,
      "y": 1270.7069385038694,
      "width": 166.4864553243101,
      "height": 133.9345438958744,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b01",
      "roundness": {
        "type": 3
      },
      "seed": 442703931,
      "version": 180,
      "versionNonce": 886216757,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "jOQUlbfZqrARnYfwsIyXP",
          "type": "arrow"
        },
        {
          "type": "text",
          "id": "167hL57rDIxoumzQtPwCQ"
        },
        {
          "id": "zNOdBQkD20carDWOB3wkf",
          "type": "arrow"
        }
      ],
      "updated": 1793729814948,
      "link": null,
      "locked": false
    },
    {
      "id": "167hL57rDIxoumzQtPwCQ",
      "type": "text",
      "x": 2167.9256908142725,
      "y": 1318.4742104518066,
      "width": 93.75,
      "height": 38.4,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b02",
      "roundness": null,
      "seed": 1455307259,
      "version": 28,
      "versionNonce": 1629650037,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729789186,
      "link": null,
      "locked": false,
      "text": "Async feed\ngenerators",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "s1ysKnMzAiVpLQ4hLzAj8",
      "originalText": "Async feed generators",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "s45Q3IBWumyjnzwRt-STh",
      "type": "ellipse",
      "x": 2340.7794760445995,
      "y": 1112.8707376318139,
      "width": 153.69673093544407,
      "height": 129.7400643919991,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b03",
      "roundness": {
        "type": 2
      },
      "seed": 1723561109,
      "version": 126,
      "versionNonce": 1061409813,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "Iwq7oZBwnYvJ9EojKIk6v"
        },
        {
          "id": "zNOdBQkD20carDWOB3wkf",
          "type": "arrow"
        },
        {
          "id": "hlyhna-BoUIVT8GQnZmMU",
          "type": "arrow"
        }
      ],
      "updated": 1793729819693,
      "link": null,
      "locked": false
    },
    {
      "id": "Iwq7oZBwnYvJ9EojKIk6v",
      "type": "text",
      "x": 2370.912841166993,
      "y": 1149.0707301662326,
      "width": 93.75,
      "height": 57.599999999999994,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b04",
      "roundness": null,
      "seed": 74330939,
      "version": 40,
      "versionNonce": 2058522965,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729894428,
      "link": null,
      "locked": false,
      "text": "Feed cache\nRedis with\ndurability",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "s45Q3IBWumyjnzwRt-STh",
      "originalText": "Feed cache\nRedis with  durability ",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "zNOdBQkD20carDWOB3wkf",
      "type": "arrow",
      "x": 2294.488925191995,
      "y": 1272.2953397586157,
      "width": 61.15688640568396,
      "height": 55.27086270844234,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b05",
      "roundness": {
        "type": 2
      },
      "seed": 1233313083,
      "version": 76,
      "versionNonce": 1872480661,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729814948,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          61.15688640568396,
          -55.27086270844234
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "s1ysKnMzAiVpLQ4hLzAj8",
        "focus": 0.04669376594133145,
        "gap": 7.708702267161637
      },
      "endBinding": {
        "elementId": "s45Q3IBWumyjnzwRt-STh",
        "focus": 0.12457277505336835,
        "gap": 1
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "hlyhna-BoUIVT8GQnZmMU",
      "type": "arrow",
      "x": 2332.5830505222725,
      "y": 904.5220016196465,
      "width": 70.7079225218854,
      "height": 211.3467574280519,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b06",
      "roundness": {
        "type": 2
      },
      "seed": 1422808501,
      "version": 109,
      "versionNonce": 1732899509,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729819693,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          70.7079225218854,
          211.3467574280519
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "XM1XZ-xF0KuLFIpLhODB1",
        "focus": -0.8628637772632558,
        "gap": 2.1483131047192052
      },
      "endBinding": {
        "elementId": "s45Q3IBWumyjnzwRt-STh",
        "focus": 0.06456499979735945,
        "gap": 1.8352020031180727
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "07VlbWkrzL4RoKYsrW3Sy",
      "type": "rectangle",
      "x": 1492.6901013405513,
      "y": 461.90814721808897,
      "width": 75.36998334750365,
      "height": 53.483051772364206,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b07",
      "roundness": {
        "type": 3
      },
      "seed": 1971613749,
      "version": 215,
      "versionNonce": 926462645,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "mIoRmKhlGVOV5saw8VOk0"
        },
        {
          "id": "CV5vSZj1ElUp7j04ZHebX",
          "type": "arrow"
        }
      ],
      "updated": 1793729875513,
      "link": null,
      "locked": false
    },
    {
      "id": "mIoRmKhlGVOV5saw8VOk0",
      "type": "text",
      "x": 1516.3125930143033,
      "y": 479.04967310427105,
      "width": 28.125,
      "height": 19.2,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b08",
      "roundness": null,
      "seed": 68764059,
      "version": 127,
      "versionNonce": 593138709,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729875513,
      "link": null,
      "locked": false,
      "text": "CDN",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "07VlbWkrzL4RoKYsrW3Sy",
      "originalText": "CDN",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "CV5vSZj1ElUp7j04ZHebX",
      "type": "arrow",
      "x": 1520.2772512464792,
      "y": 518.5723207875246,
      "width": 70.98046206568597,
      "height": 414.84065078696983,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b09",
      "roundness": {
        "type": 2
      },
      "seed": 886779387,
      "version": 218,
      "versionNonce": 1736001909,
      "isDeleted": false,
      "boundElements": [
        {
          "type": "text",
          "id": "xTbdDs9l1bSy7Y501xnsK"
        }
      ],
      "updated": 1793729875514,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          -70.98046206568597,
          414.84065078696983
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "07VlbWkrzL4RoKYsrW3Sy",
        "focus": 0.1178065589819487,
        "gap": 5.322175632786184
      },
      "endBinding": {
        "elementId": "pFe7_aGzyKmguv0rgH5u3",
        "focus": -0.6310590775384836,
        "gap": 2.0300128848812165
      },
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "xTbdDs9l1bSy7Y501xnsK",
      "type": "text",
      "x": 1375.5211368142404,
      "y": 727.125630974864,
      "width": 131.25,
      "height": 19.2,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b0A",
      "roundness": null,
      "seed": 1916622459,
      "version": 18,
      "versionNonce": 1716772283,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729872053,
      "link": null,
      "locked": false,
      "text": "media download",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "CV5vSZj1ElUp7j04ZHebX",
      "originalText": "media download",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "ojay31LZG3iDkO-UAdBzU",
      "type": "rectangle",
      "x": 2741.7854690068953,
      "y": 573.3712828866443,
      "width": 184.01387869378232,
      "height": 128.85303511986808,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b0B",
      "roundness": {
        "type": 3
      },
      "seed": 1264373141,
      "version": 66,
      "versionNonce": 1138789237,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "Pjl7B6BmvkoEhv6VgrXDk",
          "type": "arrow"
        },
        {
          "type": "text",
          "id": "U3qy7Z2wSspl1glEoG985"
        }
      ],
      "updated": 1793729976095,
      "link": null,
      "locked": false
    },
    {
      "id": "U3qy7Z2wSspl1glEoG985",
      "type": "text",
      "x": 2758.7924083537864,
      "y": 628.1978004465783,
      "width": 150,
      "height": 19.2,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b0BV",
      "roundness": null,
      "seed": 1870864347,
      "version": 29,
      "versionNonce": 627347067,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729981767,
      "link": null,
      "locked": false,
      "text": "Media processors",
      "fontSize": 16,
      "fontFamily": 3,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ojay31LZG3iDkO-UAdBzU",
      "originalText": "Media processors",
      "autoResize": true,
      "lineHeight": 1.2
    },
    {
      "id": "Pjl7B6BmvkoEhv6VgrXDk",
      "type": "arrow",
      "x": 2579.4934861914635,
      "y": 653.5546039742222,
      "width": 157.15143369173302,
      "height": 13.720890607408705,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b0C",
      "roundness": {
        "type": 2
      },
      "seed": 1934149045,
      "version": 192,
      "versionNonce": 823259701,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729976095,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          157.15143369173302,
          -13.720890607408705
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "GT9klRLL63bCBHWe43Qsd",
        "focus": -0.07978884537518173,
        "gap": 15.683648189023573
      },
      "endBinding": {
        "elementId": "ojay31LZG3iDkO-UAdBzU",
        "focus": 0.08896032869392655,
        "gap": 6.332976431261159
      },
      "startArrowhead": "arrow",
      "endArrowhead": "arrow",
      "elbowed": false
    },
    {
      "id": "2iTkP3a3Xo4MJZsm2Iujc",
      "type": "arrow",
      "x": 2502.005641499295,
      "y": 734.1642479991367,
      "width": 2.37916378416503,
      "height": 58.90837034377023,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "b0D",
      "roundness": {
        "type": 2
      },
      "seed": 467781365,
      "version": 75,
      "versionNonce": 1941014677,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1793729953102,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          -2.37916378416503,
          58.90837034377023
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "GT9klRLL63bCBHWe43Qsd",
        "focus": -0.08561585670255621,
        "gap": 2.5565149160222154
      },
      "endBinding": {
        "elementId": "4pgtkWJwMWmGuVqPu3o1z",
        "focus": -0.020514138004548668,
        "gap": 3.237975472503549
      },
      "startArrowhead": "arrow",
      "endArrowhead": "arrow",
      "elbowed": false
    }
  ],
  "appState": {
    "gridSize": 20,
    "gridStep": 5,
    "gridModeEnabled": false,
    "viewBackgroundColor": "#FFF"
  },
  "files": {}
}
```
%%
