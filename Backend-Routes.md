# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information for user profile page
* `POST /api/users` - signs up a user
* `PATCH /api/users` - edits a user's profile

### `session`
* `POST /api/session` - logs user in
* `DELETE /api/session` - logs user out

### `trails`
* `GET /api/trails` - returns filtered trails
* `GET /api/trails/:id` - return trail information for trail page

### `parks`
* `GET /api/parks/:id` - return park information for park page

### `reviews`
* `GET /api/users/:userId/reviews` - return a user's reviews
* `GET /api/hikes/:hike_id/reviews` - returns a hike's reviews
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a existing review
* `DELETE /api/reviews/:id` - delete a existing review


### `photos`
* `GET /api/users/:userId/photos` - returns a user's photos
* `GET /api/hikes/:hike_id/photos` - returns a hike's photo
* `POST /api/photos` - post photos
