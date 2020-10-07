```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bobpants@domin.com",
        fname: "Bob",
		lname: "Pants"
      },
      25: {
        id: 25,
        username: "patstar@domain.com",
        fname: "Pat",
		lname: "Star"
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```