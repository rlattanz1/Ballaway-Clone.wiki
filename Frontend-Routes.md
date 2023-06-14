## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/reviews`
  + `ReviewIndex`
    + `ReviewIndexItem`
+ `/users/:userId`
  + `UserProfile`
  + `ReviewIndex`
    + `ReviewIndexItem`
  + `CartItemsIndex`
    + `CartItemRemove`
+ `/reviews/new`
  + `ReviewForm`(create)
+ `/reviews/:reviewId`
  + `ReviewShow`
+ `/reviews/:reviewId/edit`
  + `ReviewForm` (update)
+ `/products`
  + `ProductIndex`
+ `/products/:productId`
  + `ProductShow`
