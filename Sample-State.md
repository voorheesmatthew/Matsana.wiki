# Sample State
```js
{
  entities: {
    users: {
      19: {
        id: 19,
        username: "$$$G888z",
        img_url: https://pbs.twimg.com/profile_images/988775660163252226/XpgonN0X_400x400.jpg
      },
      21: {
        id: 21,
        username: "chesskers",
        img_url: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQgTP90uhL4izPjwyU6abOgLGtwhdaHYIyalWc4pVzxgoG3jqzAzQ
      }
    },
    teams: {
      1: {
        id: 1,
        workspace_name: "Marketing"
      },
      7: {
        id: 7,
        workspace_name: "Design"
      }
    },
    users_teams: {
      1: {
        id: 1,
        user_id: 19,
        team_id: 7
      }
      2: {
        id: 2,
        user_id: 21,
        team_id: 1
      }
    },
    projects: {
      3: {
        id: 3,
        project_name: "Build Computer",
        layout: "Grid",
        team_id: 7
      },
      9: {
        id: 9,
        project_name: "Increase Experiences",
        layout: "List",
        team_id: 1
      }
    },
    users_projects: {
      1: {
        id: 1,
        user_id: 19,
        project_id: 3
      }
      2: {
        id: 2,
        user_id: 21,
        project_id: 9
      }
    },
    tasks: {
      6: {
        id: 6,
        task_name: "Find a garage",
        description: "Need adequate build space",
        due_date: 10/21/2019,
        project_id: 3,
        user_id: 19
      }
      8: {
        id: 8,
        task_name: "Travel to Italy",
        description: "Might have experiences",
        due_date: 11/14/2018,
        project_id: 9,
        user_id: 21
      }
    }
  },
  ui: {
    // TBD
  },
  errors: {
    login: ["The username or password is not correct."],
    // TBD Note: Disable buttons until validations are true to limit errors
  },
  session: {
    // TBD
  }
}
```