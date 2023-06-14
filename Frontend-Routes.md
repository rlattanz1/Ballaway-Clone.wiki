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
+ `/reviews/new`
  + `ReviewForm`(create)
+ `/reviews/:reviewId`
  + `ReviewShow`
+ `/reviews/:reviewId/edit`
  + `ReviewForm` (update)