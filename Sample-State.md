```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "itspanicky",
        followers: [2,3],
        followings: [2],
        postIds: [1],
        likes: []
      },
      2: {
        id: 2,
        username: "trufish",
        followers: [1],
        followings: [],
        postIds: [2],
        likes: [1]
      },
      3: {
        id: 3,
        username: "spamicky",
        followers: [],
        followings: [1],
        postIds: [],
        likes: [1, 2]
      }
    },
    posts: {
      1: {
        id: 1,
        type: "text",
        title: "",
        description: "You can spend your entire life finding out what love isn't",
        attachments: [],
        likesIds: [2, 3],
        authorId: 1      
      },
      2: {
        id: 2,
        type: "text",
        title: "Ha!",
        description: "Haha!",
        attachments: [], 
        likesIds: [3],
        authorId: 2 
      },
      3: {
        id: 3,
        type: "gif",
        title: "Umm..."
        description: "umm!",
        attachments: [],
        likesIds: [3],
        authorId: 2 
      }
    },
    likes: {
      1: {
        id: 1,
        postId: 1,
        userId: 2
      },
      2: {
        id: 2,
        postId: 2,
        userId: [1,3]
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    posts: ["Post can't be blank"],
  },
  session: { currentUserId: 1 }
}
```