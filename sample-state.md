```js
{
   entities: {
     users: {
       1: {
            id: 1,
            name: "Jane Rabinowitz",
            joined_groups: [1, 2],
            events_attending: [1]
          },
       2: {
            id: 2,
            name: "Lucius Malfoy",
            joined_groups: [1, 2],
            events_attending: [1, 9]
           },
       4: {
            id: 4,
            name: "Tara Reid",
            joined_groups: [1, 4, 5],
            events_attending: []
          }
     },
     groups: {
       1: { 
            id: 1,
            name: "East Bay Extreme Knitters"
          },
       4: {
            id: 4,
            name: "Pizza lovers in SF"
            },
       5: {
            id: 5,
            name: "Oakland Windows 3.1 Enthusiasts"
          }
     },
     events: {
       1: {
            id: 1,
            title: "July North Beach Pizza Get Together"
          },
       2: {
            id: 2,
            title: "MS-DOS 6.22 Jam Session"
          },
       3: {
            id: 3,
            title: "Battle of the Deep Dish"
          },
       9: {
            id: 9,
            title: "June Knitting Sprint"
          }
     },
    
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