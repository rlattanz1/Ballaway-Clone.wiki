```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "these balls are so great and fly so straight",
        authorId: 11, \\tailor to the schema
      },
      2: {
        id: 2,
        body: "this driver is super amazing... I love it!",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "these golf shoes are super comfortable but the grip could be better",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "ball_buster",

      },
      25: {
        id: 25,
        username: "ball_destroyer",

      }
    },
    products: {
        1: {
           id: 1, 
           userId: 2,
           reviewId: 1 //tailor to schema
        }
    }

// Cart items sample state add
  },
  ui: {
    loading: true/false,
    modal: true/false
  },


  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Invalid email/password]
    reviewForm: ["Review body cannot be blank"],
    
  },
  session: { currentUserId: 25 }
}
```