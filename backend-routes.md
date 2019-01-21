# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users` 
* `GET /api/users/:id` - Return user's info and saved restaurants
* `POST /api/users`- Sign Up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `restaurants`
* `GET /api/restaurants/` - Return restaurant results via DB query
* `GET /api/restaurants/:id` - Return a specific restaurant, including information about its reviews

### `reservations`
* `GET /api/reservations/:id` - Return the specified reservation
* `PATCH /api/reservations/:id` - Update the specified reservation
* `DELETE /api/reservations/:id` - Remove the specified reservation
* `POST /api/restaurants/:id/reservation` - Make a reservation at the specified restaurant

### `reviews`
* `POST /api/restaurants/:id/reviews` - Create a review for the specified restaurant
* `PATCH /api/reviews/:id` - Edit the specified review
* `DELETE /api/reviews/:id` - Remove the specified review

### `favorites`
* `POST /api/favorites` - Add a restaurant to current user's saved restaurants, passing a restaurantId
* `DELETE /api/favorites/:id` - Remove a restaurant from current user's saved restaurants, passing a restaurantId