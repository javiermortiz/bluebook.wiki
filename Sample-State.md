```js
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "Hello, world!",
        authorId: 1,
        profileId: 1
      },
      2: {
        id: 2,
        body: "About to go out to a party!",
        authorId: 1,
        profileId: 1
      },
      3: {
        id: 3,
        body: "Chillin at the beach!",
        authorId: 2,
        profileId: 2
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Javier",
        surname: "Ortiz",
        email: "user1@user.com",
        birthday: "1989-3-3",
        gender: "male",
        authoredCommentsIds: [1, 2],
        profile_img_url: 'profile_pics/user1'
      },
      2: {
        id: 2,
        firstName: "Mauricio",
        surname: "Lopez",
        email: "user2@user.com",
        birthday: "1989-3-3",
        gender: "male",
        authoredCommentsIds: [3],
        profile_img_url: 'profile_pics/user2'
      }
    },
  },
  ui: {
    
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```
