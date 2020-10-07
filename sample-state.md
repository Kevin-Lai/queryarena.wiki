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
      },
    28: {
        id: 28,
        username: "andychecks@domain.com",
        fname: "Andy",
	lname: "Checks"
      },
    },
    questions: {
	  1: {
	    id: 1,
	    body: "Do starfishes have noses?",
	    userId: 1
	  }
	},
    answers: {
	  1: {
	    id: 1,
	    body: "Yes",
	    userId: 25,
	    questionId: 1
	  },
	  2: {
	    id: 2,
	    body: "No",
	    userId: 28,
	    questionId: 1
	  }
	},
    comments: {
	  1: {
	    id: 1,
	    body: "Starfishes don't have noses.",
	    userId: 28,
	    answerId: 1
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