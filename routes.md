# Routes
## API Endpoints
## `users`
+ `POST /api/users` - sign up

## `businesses`
+ `POST /api/businesses` - create a business
+ `PATCH /api/businesses/:id` - edit a business
+ `GET /api/businesses` - return relevant businesses
+ `GET /api/businesses/:id` - returns business

## `reviews`
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `GET /api/reviews/:id` - returns review
+ `GET /api/reviews` - return relevant reviews (filtered by `data`/`params`)
+ `DELETE /api/reviews/:id` - removes a review

## `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

***

## Frontend Routes
+ `/login`
+ `/signup`
+ `/` - homepage 
+ `/businesses` - search page
+ `/businesses/new` - create a business
+ `/businesses/:businessId` - business show page
+ `/businesses/:businessId/edit` - edit a business
+ `/reviews/:reviewId` - write/edit a review