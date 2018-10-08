# Sample State #

```JS
{
  entities: {
    teams: {
      1: {
        id: 1,
        name: "team1"
      },
      2: {
        id: 2,
        name: "team2"
      }
    },
    projects: {
      1: {
        id: 1,
        name: "project1",
        description: ""
      },
      2: {
        id: 2,
        name: "project2",
        description: "we will make stuff"
      }
    },
    sections: {
      1: {
        id: 1,
        name: "section1",
        projectId: 1,
        order: 1

      },
      2: {
        id: 2,
        name: "section2",
        projectId: 1,
        order: 2
      }
    },
    tasks: {
      1: {
        id: 1,
        name: "task1",
        order: 1,
        description: "do first step",
        userAssigned: 1,
        dueDate: '2018/10/03',
        completed: false
      },
      2: {
        id: 1,
        name: "task2",
        order: 2,
        description: "do second step",
        userAssigned: 2,
        userCompleted: 1,
        dueDate: '2018/10/01',
        completed: true
      }
    },
    comments: {
      1: {
        id: 1,
        taskId: 1,
        body: "nice task",
        userId: 2
      }
    },
    favourites: {
      1: {
        id: 1,
        userId: 1,
        projectId: 1
      },
      2: {
        id: 2,
        userId: 1,
        projectId: 2
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        commentId: 1
      },
      2: {
        id: 2,
        userId: 2,
        commentId: 1
      }
    },
    teamMemberships: {
      1: {
        id: 1,
        teamId: 1,
        userId: 1
      },
      2: {
        id: 2,
        teamId: 1,
        userId: 2
      }
    }
    users: {
      1: {
        id: 1,
        username: "bob",
        role: "",
        department: "",
        pronoun: "",
        aboutMe: "",
        vacationInd: false
      },
      2: {
        id: 2,
        username: "other_bob",
        role: "",
        department: "",
        pronoun: "",
        aboutMe: "",
        vacationInd: false
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}

```
