```
{
 entities: {
     users: {
         17: {
              id: 17,
              firstname: "Willow",
              lastname: "Granger",
              email: "willow@granger.com",
         },
         23: {
              id: 23,
              firstname: "Olive",
              lastname: "Potter",
              email: "olive@potter.com"
         }
      },
      parks: {
           1: {
               id: 1,
               name: "Acadia National Park",
               description: "Acadia National Park attracts more than two million visitors each year. Hiking and mountain biking are among the most popular activities in Acadia National Park. There are freshwater, estuary, forest, and intertidal habitats and 158 miles of hiking trails.",
               parkType: "national",
               acreage: 49,076,
               contact: "207-288-3338"
           }
      },
      trails: {
           10: {
                id: 10,
                name: "Artist Bluff Trail",
                description: "Artist Bluff Trail is a 1.5 mile heavily trafficked loop trail located near Franconia, New Hampshire that features a lake and is rated as moderate. The trail is primarily used for hiking, nature trips, and bird watching and is best used from April until October. Dogs are also able to use this trail but must be kept on leash.",
                difficulty: "moderate",
                length: 1.5,
                elevation: 436,
                routeType: "loop",
                parkId: 2
            }
      },
      reviews: {
             8: {
                 id: 8,
                 rating: 5,
                 activityDate: "2021-08-23",
                 reviewText: "Amazing view, very dog-friendly!",
                 userId: 17,
                 trailId: 10,
             }
      },
      photos: {
           2: {
                id: 2,
                photoDate: "2020-07-16",
                userId: 17,
                trailId: 10
           }
      },
 },
 ui: {
      loading: true/false
 },
 errors: {
          session: ["Invalid username or password"]
 },
 session: { currentUserId: 23 }
}

}
```
