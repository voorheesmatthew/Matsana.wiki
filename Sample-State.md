# Sample State
```js
{
  entities: {
    users: {
      19: {
        id: 19,
        username: "g8z",
        imgUrl: https://pbs.twimg.com/profile_images/988775660163252226/XpgonN0X_400x400.jpg
      },
      21: {
        id: 21,
        username: "chesks",
        imgUrl: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQgTP90uhL4izPjwyU6abOgLGtwhdaHYIyalWc4pVzxgoG3jqzAzQ
      },
      33: {
        id: 33,
        username: "bayz",
        imgUrl: https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Jeff_Bezos_at_Amazon_Spheres_Grand_Opening_in_Seattle_-_2018_%2839074799225%29_%28cropped%29.jpg/440px-Jeff_Bezos_at_Amazon_Spheres_Grand_Opening_in_Seattle_-_2018_%2839074799225%29_%28cropped%29.jpg
      }
    },
    teams: {
      1: {
        id: 1,
        teamName: "Marketing"
      },
      7: {
        id: 7,
        teamName: "Design"
      }
    },
    teamsUsers: {
      1: {
        id: 1,
        teamId: 7,
        userId: 19
      },
      2: {
        id: 2,
        teamId: 1,
        userId: 21
      },
      3: {
        id: 3,
        teamId: 1,
        userId: 33
      },
      4: {
        id: 4,
        teamId: 7,
        userId: 33
      }
    },
    projects: {
      3: {
        id: 3,
        projectName: "Build Computer",
        layout: "Board",
        ownerId: 19,
        teamId: 7
      },
      9: {
        id: 9,
        projectName: "Increase Experiences",
        layout: "List",
        ownerId: 21,
        teamId: 1
      },
      11: {
        id: 11,
        projectName: "Build Mouse",
        layout: "List",
        ownerId: NULL,
        teamId: 7
      },
      12: {
        id: 12,
        projectName: "Make website",
        layout: "Board",
        ownerId: 33,
        teamId: 1
      },
      13: {
        id: 13,
        projectName: "Go to moon",
        layout: "Board",
        ownerId: NULL,
        teamId: 1
      }
    },
    projects_users: {
      1: {
        id: 1,
        projectId: 3,
        userId: 19
      },
      2: {
        id: 2,
        projectId: 11,
        userId: 19
      },
      3: {
        id: 3,
        projectId: 9,
        userId: 21
      },
      4: {
        id: 4,
        projectId: 11,
        userId: 33
      },
      5: {
        id: 5,
        projectId: 12,
        userId: 33
      },
      6: {
        id: 6,
        projectId: 13,
        userId: NULL
      }
    },
    tasks: {
      3: {
        id: 3,
        taskName: "Find billboards",
        description: "Good for marketing",
        dueDate: 01/14/2020,
        teamId: 1,
        userId: NULL
      },
      4: {
        id: 4,
        taskName: "Talk to people",
        description: NULL,
        dueDate: 02/20/2019,
        teamId: 1,
        userId: 33
      },
      5: {
        id: 5,
        taskName: "Start bank account",
        description: "For the money",
        dueDate: 10/21/2018,
        teamId: 7,
        userId: 19
      },
      6: {
        id: 6,
        taskName: "Find garage",
        description: "Need adequate build space",
        dueDate: 10/21/2019,
        teamId: 7,
        userId: 19
      },
      8: {
        id: 8,
        taskName: "Go to Italy",
        description: "Might have experiences",
        dueDate: 11/14/2018,
        teamId: 1,
        userId: 21
      },
      9: {
        id: 9,
        taskName: "Get cords",
        description: "For electronics",
        dueDate: 07/08/19,
        teamId: 7,
        userId: 33
      }
    },
    projects_tasks: {
      1: {
        id: 1,
        projectId: 3,
        taskId: 6
      },
      2: {
        id: 2,
        projectId: 3,
        taskId: 9
      },
      3: {
        id: 3,
        projectId: 11,
        taskId: 9
      },
      4: {
        id: 4,
        projectId: 9,
        taskId: 8
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["The username or password is not correct."],
  },
  session: { currentUserId: 21 }
  }
}
```