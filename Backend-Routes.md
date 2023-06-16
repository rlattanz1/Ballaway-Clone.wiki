# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up (create)

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `Products`
+ `GET /api/products` - returns relevant items (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns a item

### `CartItems`
+ `GET /api/cart_items` - returns relevant cart items (filtered by `data`/`params`)
+ `POST /api/cart_items` - creates cart items
+ `PATCH /api/cart_items/:id` - edit cart items (quantity)
+ `DELETE /api/cart_items/:id` - deletes cart items