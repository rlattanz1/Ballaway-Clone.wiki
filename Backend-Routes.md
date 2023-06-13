# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed reviews and for the User Search feature (index, show)
+ `POST /api/users` - sign up (create)
+ `DELETE /api/users` - delete account (destroy)

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `GET /api/reviews/:id` - returns a review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `Products`
+ `GET /api/items` - returns relevant items (filtered by `data`/`params`)
+ `GET /api/items/:id` - returns a item
+ `POST /api/items` - creates items
+ `PATCH /api/items/:id` - edit items
+ `DELETE /api/items/:id` - deletes items

### `CartItems`
+ `GET /api/cart_items` - returns relevant cart items (filtered by `data`/`params`)
+ `POST /api/cart_items` - creates cart items
+ `PATCH /api/cart_items/:id` - edit cart items
+ `DELETE /api/cart_items/:id` - deletes cart items