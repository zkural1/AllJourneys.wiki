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
* `GET /api/trails/:id` - return trail information for trail page

### `parks`
* `GET /api/parks/:id` - return park information for park page

### `reviews`
*

### `photos`
*