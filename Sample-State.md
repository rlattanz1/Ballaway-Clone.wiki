```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "these balls are so great and fly so straight",
        rating: 5,
        title: Ballaway Premium Golf Balls,
        value: 5,
        quality: 5,
        durability: 5,
        authorId: 11,
        productId: 15,
      },
      2: {
        id: 2,
        body: "this driver is super amazing... I love it!",
        rating: 5,
        title: Ballaway Paradox Driver,
        value: 5,
        quality: 5,
        durability: 5,
        authorId: 25,
        productId: 1,
      },
      3: {
        id: 3,
        body: "these golf shoes are super comfortable but the grip could be better",
        rating: 4,
        title: Ballaway Golf Cleats,
        value: 5,
        quality: 4,
        durability: 3,
        authorId: 11,
        productId: 20,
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
    cartItems: {
           id: 1,
           product_id: 1,
           user_id: 11,
           quantity: 1
    }
    cartItems: {
           id: 2,
           product_id: 10,
           user_id: 25,
           quantity: 3
    }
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