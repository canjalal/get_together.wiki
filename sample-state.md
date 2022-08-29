```js
{
   entities: {
     users: {
       1: {
            id: 1,
            name: "Jane Rabinowitz",
            joined_groups: [1, 4],
            events_attending: [1],
            interests: [1, 3]
          },
       2: {
            id: 2,
            name: "Lucius Malfoy",
            joined_groups: [1, 5],
            events_attending: [1, 9],
            interests: [2, 4]
           },
       4: {
            id: 4,
            name: "Tara Reid",
            joined_groups: [1, 4, 5],
            events_attending: [],
            interests: [1, 2, 3]
          }
     },
     groups: {
       1: { 
            id: 1,
            name: "East Bay Extreme Knitters",
            group_keywords: [1, 4]
          },
       4: {
            id: 4,
            name: "Pizza lovers in SF",
            group_keywords: [3]
            },
       5: {
            id: 5,
            name: "Oakland Windows 3.1 Enthusiasts",
            group_keywords: [2, 4]
          }
     },
     events: {
       1: {
            id: 1,
            title: "July North Beach Pizza Get Together",
            topics: [3]
          },
       2: {
            id: 2,
            title: "MS-DOS 6.22 Jam Session",
            topics: [2]
          },
       3: {
            id: 3,
            title: "Battle of the Deep Dish".
            topics: [3, 4]
          },
       9: {
            id: 9,
            title: "June Knitting Sprint",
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
     permission: ["Only moderators can create an event"]
   }
}
```