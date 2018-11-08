# Sample State

***
```{
  entities: {
    tasks: {
      1: {
        id: 1,
        title: "Clean room",
        priority: 3,
        complete: false,
        authorId: 20
      },
      2: {
        id: 2,
        title: "Do laundry",
        priority: 1,
        complete: true,
        authorId: 20
      },
      3: {
        id: 3,
        title: "Cook dinner",
        note: "Quickly",
        complete: false,
        authorId: 40
      }
    },
    users: {
      20: {
        id: 20,
        username: "bumblebee",
        authoredTaskIds: [1, 2]    
      },
      40: {
        id: 40,
        username: "honeybee",
        authoredTaskIds: [3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
  },
  session: { currentUserId: 40 }
}
```