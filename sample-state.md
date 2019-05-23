```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "itspanicky",
        email: "ummblr@gmail.com",
      },
      2: {
        id: 2,
        username: "trufish",
        email: "trufishcanbefound@gmail.com",
      },
      3: {
        id: 3,
        username: "spamicky",
        email: "itspamicky@gmail.com",
      }
    },
    posts: {
      1: {
        id: 1,
        type: "text",
        content: "You can spend your entire life finding out what love isn't",
        likes_Ids: [2, 3],
        authorId: 1      
      },
      2: {
        id: 2,
        type: "text",
        content: "Ha!",
        likes_Ids: [3],
        authorId: 2 
      }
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