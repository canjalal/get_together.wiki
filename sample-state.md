```js
{
   entities: {
     users: {
       1: { id: 1,
            name: "Jane Rabinowitz",
            groups: [1, 2],
            events: [1]
          },
       2: { id: 2,
            name: "Lucius Malfoy",
            groups: [1, 2],
            events: [1, 17]
           },
       4: {
            id: 4,
            name: "Tara Reid",
            groups: [1, 4, 5],
            events: []
          }
     },
     groups: {
       1: {id: 1, name: "East Bay Extreme Knitters"},
       4: {id: 4, name: "Pizza lovers in SF" },
       5: {id: 5, name: "Oakland Windows 3.1 Enthusiasts" }
     },
     events: {
       1: {id: 1, title: "July North Beach Pizza Get Together" },
       2: {id: 2, title: "MS-DOS 6.22 Jam Session" },
       3: {id: 3, title: "Battle of the Deep Dish" }
       17: {id: 17, title: "June Knitting Sprint" }
     },
    
   }
}
```