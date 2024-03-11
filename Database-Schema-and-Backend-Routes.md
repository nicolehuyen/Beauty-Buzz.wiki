# Database Schema

<img width="915" alt="BeautyBuzz-Database" src="https://github.com/nicolehuyen/Beauty-Buzz/assets/140116857/7395fee7-9881-4121-a147-a29575228aba">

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

`GET /api/auth/logout`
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

### Shopping Bag

`GET /api/bag/`
* Returns all of the current user's shopping bag items

`POST /api/bag/new`
* Adds a new item

`PUT /api/bag/:itemId`
* Updates an item

`DELETE /api/bag/:itemId`
* Removes an item

`DELETE /api/bag/:itemId`
* Clears the bag 

### Order

`GET /api/orders/`
* Returns all of the current user's orders

`GET /api/orders/:orderId`
* Returns one order

`POST /api/orders/new`
* Creates a new order

`DELETE /api/orders/:orderId`
* Deletes an order

`GET /api/orders/:orderId/items`
* Returns all the order items in an order
