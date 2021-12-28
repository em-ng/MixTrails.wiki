## HTML
* `GET /StaticPagesController#root`


## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information for a specific user
* `POST /api/users` - creates a new user
* `PATCH /api/users` - edits a user

### `session`
* `POST /api/session` - logs a user in
* `DELETE /api/session` - logs a user out

### `parks`
* `GET /api/parks/:id` - returns information for a specific park

### `trails`
* `GET /api/trails/:id` - returns information for a specific trail
* `GET /api/parks/:park_id/trails` - returns all trails for a specific park

### `reviews`
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

### `photos`
* `POST /api/photos` - create a photo
