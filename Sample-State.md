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
        project_id: 1,
        order: 1

      },
      2: {
        id: 2,
        name: "section2",
        project_id: 1,
        order: 2
      }
    },
    tasks: {
      1: {
        id: 1,
        name: "task1",
        order: 1,
        description: "do first step",
        user_assigned: 1,
        due_date: '2018/10/03',
        completed: false
      },
      2: {
        id: 1,
        name: "task2",
        order: 2,
        description: "do second step",
        user_assigned: 2,
        user_completed: 1,
        due_date: '2018/10/01',
        completed: true
      }
    },
    comments: {
      1: {
        id: 1,
        task_id: 1,
        body: "nice task",
        user_id: 2
      }
    },
    favourites: {
      1: {
        id: 1,
        user_id: 1,
        project_id: 1
      },
      2: {
        id: 2,
        user_id: 1,
        project_id: 2
      }
    },
    likes: {
      1: {
        id: 1,
        user_id: 1,
        comment_id: 1
      },
      2: {
        id: 2,
        user_id: 2,
        comment_id: 1
      }
    },
    team_memberships: {
      1: {
        id: 1,
        team_id: 1,
        user_id: 1
      },
      2: {
        id: 2,
        team_id: 1,
        user_id: 2
      }
    }
    users: {
      1: {
        id: 1,
        username: "bob",
        role: "",
        department: "",
        pronoun: "",
        about_me: "",
        vacation_ind: false
      },
      2: {
        id: 2,
        username: "other_bob",
        role: "",
        department: "",
        pronoun: "",
        about_me: "",
        vacation_ind: false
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
