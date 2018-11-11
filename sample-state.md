# Sample State

***
```{
  entities: {
    tasks: {
      1: {
        id: 1,
        title: "Make a smoothie bowl",
        complete: false,
      },
      2: {
        id: 2,
        title: "Do laundry",
        complete: true,
      },
      3: {
        id: 3,
        title: "Work on project",
        complete: false,
      }
      4: {
        id: 4,
        title: "Take vitamins",
        complete: true,
      }
    },
    lists: {
      2: {
        id: 2,
        title: "Health",
        listTaskIds: [4]
      }
      3: {
        id: 3,
        title: "Work",
        listTaskIds: [3]
      }
      4: {
        id: 4,
        title: "Health",
        listTaskIds: [2]
      }
      6: {
        id: 6,
        title: "Home",
        listTaskIds: [2]
      }
    }
    users: {
      20: {
        id: 20,
        username: "bumblebee",
        authoredListIds: [3, 4]    
      },
      40: {
        id: 40,
        username: "honeybee",
        authoredListIds: [2, 6]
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