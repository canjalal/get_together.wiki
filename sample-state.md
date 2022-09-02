With Join tables:
```js
{
   entities: {
     users: {
       1: {
            id: 1,
            name: "Jane Rabinowitz",
            email: "jane.d.rabinowitz@gmail.com",
            location: "Los Angeles, CA"
          },
       2: {
            id: 2,
            name: "Lucius Malfoy"
           },
       4: {
            id: 4,
            name: "Tara Reid",
            
          }
     },
     groups: {
       1: { 
            id: 1,
            name: "East Bay Extreme Knitters",
          },
       4: {
            id: 4,
            name: "Pizza lovers in SF",
            },
       5: {
            id: 5,
            name: "Oakland Windows 3.1 Enthusiasts",
            description: "Come and celebrate the OS that changed computing forever.",
            memberLabel: "progman",
            zipcode: "94608",
            ownerId: 5
          }
     },
     events: {
       1: {
            id: 1,
            title: "July North Beach Pizza Get Together",
            dateTime: Tue, 30 Jul 2022 01:00:00.000000000 UTC +00:00,
            duration: 1.5,
            online: false,
            venue: "North Beach Pizza",
            groupId: 4
          },
       2: {
            id: 2,
            title: "MS-DOS 6.22 Jam Session",
            groupId: 5
          },
       3: {
            id: 3,
            title: "Battle of the Deep Dish",
            groupId: 4
          },
       9: {
            id: 9,
            title: "June Knitting Sprint",
            groupId: 1
          }
     },
     keywords: {
       1: {
            id: 1,
            name: "knitting"
          },
       2: {
            id: 2,
            name: "tech"
          },
       3: {
            id: 3,
            name: "food"
          },
       4: {
            id: 4,
            name: "East Bay"
          }
     },
     group_keywords: {
       1: {
            id: 1,
            keywordId: 1,
            groupId: 1
          },
       2: {
            id: 2,
            keywordId: 4,
            groupId: 1
          },
       3: {
            id: 3,
            keywordId: 3,
            groupId: 4
          },
       4: {
            id: 4,
            keywordId: 2,
            groupId: 5
          },
       5: {
            id: 5,
            keywordId: 4,
            groupId: 5
          }
     },
     interests: {
       1: {
            id: 1,
            keywordId: 1,
            userId: 1
          },
       2: {
            id: 2,
            keywordId: 3,
            userId: 1
          },
       3: {
            id: 3,
            keywordId: 1,
            userId: 4
          },
       4: {
            id: 4,
            keywordId: 2,
            userId: 4
          },
       5: {
            id: 5,
            keywordId: 3,
            userId: 4
          },
       6: {
            id: 6,
            keywordId: 2,
            userId: 4
          },
       7: {
            id: 7,
            keywordId: 4,
            userId: 4
          }
     },
     memberships: {
       1: {
            id: 1,
            memberId: 1,
            groupId: 4,
            lastVisit: Tue, 29 Jul 2022 01:00:00.000000000 UTC +00:00,
            joinDate: Tue, 21 Jul 2021 01:00:00.000000000 UTC +00:00            
          },
       2: {
            id: 2,
            memberId: 1,
            groupId: 1,
            lastVisit: Tue, 27 Jul 2022 01:00:00.000000000 UTC +00:00,
            joinDate: Tue, 20 Jul 2021 01:00:00.000000000 UTC +00:00
          },
       3: {
            id: 3,
            memberId: 1,
            groupId: 1,
            lastVisit: Tue, 27 Jul 2022 01:00:00.000000000 UTC +00:00,
            joinDate: Tue, 20 Jul 2021 01:00:00.000000000 UTC +00:00
          },
       4: {
            id: 4,
            memberId: 2,
            groupId: 1,
            lastVisit: Wed, 27 Aug 2022 01:00:00.000000000 UTC +00:00,
            joinDate: Tue, 20 Jul 2021 01:00:00.000000000 UTC +00:00
          },
       5: {
            id: 5,
            memberId: 4,
            groupId: 1,
            lastVisit: Thu, 1 Aug 2022 01:00:00.000000000 UTC +00:00,
            joinDate: Tue, 20 Apr 2021 01:00:00.000000000 UTC +00:00
          }
     },
     signups: {
       1: {
            id: 1,
            eventId: 1,
            attendeeId: 1,
            rsvp_status: "going",
            guest_count: 0
          },
       2: {
            id: 2,
            eventId: 1,
            attendeeId: 2,
            rsvp_status: "going",
            guest_count: 0
          },
       3: {
            id: 3,
            eventId: 9,
            attendeeId: 2,
            rsvp_status: "going",
            guest_count: 2
          }
     },
     event_topics: {
       1: {
            id: 1,
            eventId: 1,
            keywordId: 3
          }
     }
   },
   ui: {
     loading: true/false,
     modal: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     privilege: ["Only moderators can create an event"],
     signup: ["You are limited to two guests at this event"]
   },
   session: [currentUserId: 2]
}
```


Without join tables:
```js
{
   entities: {
     users: {
       1: {
            id: 1,
            name: "Jane Rabinowitz",
            joinedGroups: [1, 4],
            eventsAttending: [1],
            interests: [1, 3],
            savedEvents: [3]
          },
       2: {
            id: 2,
            name: "Lucius Malfoy",
            joinedGroups: [1, 5],
            eventsAttending: [1, 9],
            interests: [2, 4],
            savedEvents: [];
           },
       4: {
            id: 4,
            name: "Tara Reid",
            joinedGroups: [1, 4, 5],
            eventsAttending: [],
            interests: [1, 2, 3],
            savedEvents: [1, 2, 3, 9]
          }
     },
     groups: {
       1: { 
            id: 1,
            name: "East Bay Extreme Knitters",
            ownerId: 2,
            team: [1, 2],
            groupKeywords: [1, 4]
          },
       4: {
            id: 4,
            name: "Pizza lovers in SF",
            ownerId: 4,
            team: [4],
            groupKeywords: [3]
            },
       5: {
            id: 5,
            name: "Oakland Windows 3.1 Enthusiasts",
            ownerId: 5,
            team: [5],
            groupKeywords: [2, 4]
          }
     },
     events: {
       1: {
            id: 1,
            title: "July North Beach Pizza Get Together",
            groupId: 4,
            topics: [3]
          },
       2: {
            id: 2,
            title: "MS-DOS 6.22 Jam Session",
            groupId: 5,
            topics: [2]
          },
       3: {
            id: 3,
            title: "Battle of the Deep Dish",
            groupId: 4,
            topics: [3, 4]
          },
       9: {
            id: 9,
            title: "June Knitting Sprint",
            groupId: 1,
            topics: [1]
          }
     },
     keywords: {
       1: {
            id: 1,
            name: "knitting"
          },
       2: {
            id: 2,
            name: "tech"
          },
       3: {
            id: 3,
            name: "food"
          },
       4: {
            id: 4,
            name: "East Bay"
          }
     }
   },
   ui: {
     loading: true/false,
     modal: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     privilege: ["Only moderators can create an event"],
     signup: ["You are limited to two guests at this event"]
   },
   session: [currentUserId: 2]
}
```