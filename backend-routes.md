# Backend Routes

## `HTML`
- `GET /` StatePagesController#root

## API ENDPOINT

### `Users`
- `GET /api/users/:id` (returns users info)
- `POST /api/users` (sign up) 

### `Session`
- `POST /api/session` (login)
- `DELETE /api/session` (logout)

### `Restaurants`
- `GET /api/restaurants` (All Restaurants)
- `GET /api/restaurants/:id` (A Restaurant)
- `POST /api/restaurants/` (Create a Restaurant)
- `PATCH /api/restaurants/:id` (Edit a Restaurant)

### `Reservations`
- `GET /api/users/:id/reservations`
- `POST /api/restaurants/:id/reservations`
- `PATCH /api/reservations/:id`
- `DELETE /api/reservations/:id`


### `Reviews`
- `GET /api/restaurants/:id/reviews`
- `POST /api/restaurants/:id/reviews`
- `PATCH /api/reviews/:id`
- `DELETE /api/reviews/:id`

### `Favourites`
- `GET /api/users/:id/favourites`
- `POST /api/favourites`
- `DELETE /api/favourites/:id`