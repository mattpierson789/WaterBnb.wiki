<h1> API Endpoints </h1>

<h2>Users</h2>

- `GET /api/users` - returns the user information for the User Search feature
- `POST /api/users` - sign up

<h2>Listings</h2>

- `GET /api/listings` - returns listings filtered by search
- `GET /api/listings/:id` - returns specific listing with reviews
- `POST /api/listings` - creates a new listing
- `PUT /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - remove a listing

<h2>Reservations</h2>

- `POST /api/reservations` - make a reservation from the listings page
- `GET /api/reservations/:id` - make an individual reservation
- `DELETE /api/reservations/:id` - cancel a reservation

<h2>Reviews</h2>

- `POST /api/reviews` - make a review
- `GET /api/reviews` - return reviews
- `DELETE /api/reviews/:id` - delete a review


