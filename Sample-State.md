# Sample State
``` js
{
  entities: {
    users: {
      3: {
        id: 3,
        name: 'Nicolas Flamel',
        },
      12: {
        id: 12,
        name: 'Katniss Everdeen',
      },
      15: {
        id: 15,
        name: 'Lissa Dragomir',
      }
    },
    stories: {
      56: {
        id: 56,
        title: 'Surviving the Hunger Games',
        body: 'I didn\'t think. I just did. For my sister.',
        authorId: 12,
      },
      81: {
        id: 81,
        title: 'My Experiments in Alchemy',
        body: 'My entire life I sought to create the philospher\'s stone.',
        authorId: 3,
      }
    },
    comments: {
      9: {
        id: 9,
        body: 'So courageous of you to do that, you are an inspiration',
        authorId: 15,
        storyId: 56,
      },
      20: {
        id: 20,
        body: 'Your work and writing fascinates me',
        authorId: 12,
        storyId: 81,
      }
    },
    claps: {
      34: {
        id: 34,
        userId: 3,
        storyId: 56,
      },
      72: {
        id: 72,
        userId: 15,
        storyId: 56,
      }
    },
    follows: {
      85: {
        id: 85,
        userId: 3,
        followerId: 12,
      },
      99: {
        id: 99,
        userId: 15,
        followerId: 3,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story body cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 12 }
}
```