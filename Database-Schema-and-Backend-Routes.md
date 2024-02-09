# Database Schema

<img width="1424" alt="Beauty-Buzz-Schema" src="https://github.com/nicolehuyen/Beauty-Buzz/assets/140116857/94570ca9-c0f4-40a4-9c7e-c14315f6b720">

# Backend Routes

### User

`GET /api/users/`
* Returns all users

`GET /api/users/:id`
* Returns a user

### Session

`GET /api/auth/`
* Returns the information for the logged-in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/logout`
* Logs out a user

### Product

`GET /api/products/`
* Returns all the makeup products

`GET /api/products/:id`
* Returns one makeup product

`GET /api/products/category/:cate`
* Returns all the products in a specific category

`GET /api/products/manage`
* Returns all the makeup products that the user owns

`POST /api/products/new`
* Creates a new makeup product

`PUT /api/products/:id/edit`
* Edits a makeup product

`DELETE /api/products/:id`
* Deletes a makeup product 

### Review

`GET /api/products/:id/reviews`
* Returns all of the product's reviews

`POST /api/products/:id/reviews`
* Creates a new review

`PUT /api/products/:id/reviews/:reviewId`
* Edits a review

`DELETE /api/products/:id/reviews/:reviewId`
* Deletes a review