`{`
  `entities: {`
    `users: {`
      `1: {`
        `id: 1,`
        `username: "mreiss",`
        `location: "Bay Area, CA",`
        `profilePicture: "https://pics.com/mrprofile.jpg"`
      `},`
      `2: {`
        `id: 2,`
        `username: "FastRider",`
        `location: "New York, NY",`
        `profilePicture: "https://pics.com/frprofile.jpg"`
      `},`
      `3: {`
        `id: 3,`
        `username: "BlazingTrails",`
        `location: "New York, NY",`
        `profilePicture: "https://pics.com/btprofile.jpg"`
      `},`
    `},`
    `workouts: {`
      `1: {`
        `id: 1,`
        `userId: 1,`
        `routeId: 1,`
        `title: "Redwood/Pinehurst Loop",`
        `type: "cycling",`
        `totalDuration: 7223, `
      `}`
    `},`
    `routes: {`
      `1: {`
        `id: 1,`
        `userId: 1,`
        `distance: 35.4,`
        `type: "cycling",`
        `data: //gpx file`
      `},`
      `2: {`
        `id: 2,`
        `userId: 1,`
        `distance: 4.2,`
        `type: "running",`
        `data: //gpx file`
      `}`
    `},`
    `trainingStats: {`
      `1: {`
        `userId: 1,`
        `totalRunDistance: 309,`
        `totaBikeDistance: 913,`
        `totalRunDuration: 63126,`
        `totaLBikeDuration: 180040`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false,`
    `distance: miles/kilometers`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `signUp: [`
        `"Username taken",`
        `"Enter a location",`
        `"Select your age",`
        `"Select your gender"`
      `],`
    `workoutForm: [`
      `"Enter a duration",`
      `"Enter a title",`
      `"Select a type"`
    `],`
    `routeForm: [`
      `"Enter a title",`
      `"Select a type"`
    `]`
  `},`
  `session: { currentUserId: 1 }`
`}`