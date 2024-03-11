# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the sign-up modal:
    * I would like to be able to enter my first name, last name, email, and preferred password on a clear form.
    * I would like the website to log me in upon completing the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries so that I can try again without needing to refill the form.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form. 
  * When I'm on the login modal:
    * I would like to be able to enter my email and password on a clear form. 
    * I would like the website to log me in upon completing the log-in form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries so that I can try again without needing to refill the form.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the login and sign-up modal to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the login or sign-up modal:
    * I can click on a 'Demo User' button to log in, allowing me access as a normal user to test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the profile drop-down.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.

# First Feature: Products 

### Create Makeup Products 
* As a logged-in user, I want to be able to create a new makeup product.
  * When I'm on the `/products/new` page: 
    * I can create a listing including my product's name, category, price, description, and image. 
    * I would like the form to tell me which input fields are required and any validation errors. 

### View Makeup Products
* As a logged-in or logged-out user, I want to be able to view a selection of makeup products. 
  * When I'm on the `/products` page:
    * I can view a list of makeup products. 
* As a logged-in or logged-out user, I want to be able to view a specific makeup product and its associated reviews.
  * When I'm on the `/products/:id` page:
    * I can view the product's information and the associated reviews. 
* As a logged-in or logged-out user, I want to be able to view a selection of makeup products by category.
  * When I'm on the `/products/category/:cate` page:
    * I can view a list of makeup products in that specific category.

### Update Makeup Products
* As a logged-in user, I want to be able to edit my makeup product by going to the `/products/manage` page and clicking the 'Update' button next to the product I want to update.
  * When I'm on the `/products/:id/edit` page: 
    * I can edit the product's information. 
    * I would like the form to tell me which input fields are required and have my previous inputs already populated so if I don't want to change something, the data is already there. 

### Delete Makeup Products
* As a logged-in user, I want to be able to delete my makeup product by going to the `/products/manage` page and clicking the 'Delete' button next to the product I want to delete. 
  * When I'm on the delete modal:
    * I can click 'Delete' to permanently delete a makeup product that I have posted. 

# Second Feature: Reviews

### Create Reviews
* As a logged-in user, I want to be able to post a review on makeup products. 
  * When I'm on the `/products/:id` page:
    * I can click the 'Write a Review' button to add my review and star rating.
    * I would like the form to tell me which input fields are required and any validation errors. 

### View Reviews
* As a logged-in or logged-out user, I want to be able to view a specific makeup product's reviews.
  * When I'm on the `/products/:id` page:
    * I can view the product's reviews. 

### Update Reviews 
* As a logged-in user, I want to be able to update my review on a makeup product. 
  * When I'm on the `/products/:id` page:
    * I can click the 'Edit' button next to my review and make changes. 
    * I would like the form to tell me which input fields are required and have my previous inputs already populated so if I don't want to change something, the data is already there. 

### Delete Reviews 
* As a logged-in user, I want to be able to delete my review on a makeup product. 
  * When I'm on the `/products/:id` page:
    * I can click the 'Delete' button next to my review. 
  * When I'm on the delete modal:
    * I can click 'Delete' to permanently delete the review that I posted for the makeup product. 

# Third Feature: Shopping Bag

### Add Items
* As a logged-in user, I want to be able to add products to my shopping bag.
  * When I'm on the `/products/:id` page:
    * I can click on the 'Add to Bag' button to add the product.

### View Items
* As a logged-in user, I want to be able to view all the products in my shopping bag.
  * When I'm on the `/bag` page:
    * I can view my shopping bag.

### Update Items
* As a logged-in user, I want to be able to change the quantity of the product in my shopping bag.
  * When I'm on the `/bag` page:
    * I can adjust the quantity of each product by clicking the dropdown select field. 

### Remove Items
* As a logged-in user, I want to be able to remove products from my shopping bag.
  * When I'm on the `/bag` page: 
    * I can remove products by clicking the 'Remove' button.

# Bonus Feature: Past Orders

### Create Orders
* As a logged-in user, I want to be able to create an order when I make a purchase.
  * When I'm on the `/bag` page: 
    * I can create an order when I click on the 'Checkout' button.

### View Orders
* As a logged-in user, I want to be able to view all of my past orders.
  * When I'm on the `/purchases` page:
    * I can view all of my past orders.
    * To view the order details of a specific order, I can click on the 'View Details' button on each order. 
