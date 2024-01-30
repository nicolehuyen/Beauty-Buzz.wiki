# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, and preferred password on a clear form.
    * I would like the website to log me in upon completing the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill the forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form. 
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clear form. 
    * I would like the website to log me in upon completing the log-in form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill the forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log in, allowing me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the profile drop-down.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.

# First Feature: Products 

### Create Makeup Products 
* As a logged-in user, I want to be able to post a new makeup product.
  * When I'm on the `/products/new` page: 
    * I can create a post including my product's name, picture, price, description, and category. 
    * I would like the form to tell me which input fields are required. 

### View Makeup Products
* As a logged-in or logged-out user, I want to be able to view a selection of makeup products. 
  * When I'm on the `/products` page:
    * I can view a list of makeup products. 
* As a logged-in or logged-out user, I want to be able to view a specific makeup product and its associated reviews.
  * When I'm on the `/products/:id` page:
    * I can view the product's information and the associated reviews. 

### Update Makeup Products
* As a logged-in user, I want to be able to edit my makeup product by going to the `/products/manage` page and clicking the edit button next to the product I want to update.
  * When I'm on the `/products/:id/edit` page: 
    * I can edit the product's information. 
    * I would like the form to tell me which input fields are required and have my previous inputs already populated so if I don't want to change something, the data is already there. 

### Delete Makeup Products
* As a logged-in user, I want to be able to delete my makeup product by going to the `/products/manage` page and clicking the delete button next to the product I want to delete. 
  * When I'm on the delete modal:
    * I can click 'Delete' to permanently delete a makeup product that I have posted. 

# Second Feature: Reviews

### Create Reviews
* As a logged-in user, I want to be able to post a review on makeup products. 
  * When I'm on the `/products/:id` page:
    * I can click the 'Add a Review' button to add my review and rating.
    * I would like the form to tell me which input fields are required. 

### View Reviews
* As a logged-in or logged-out user, I want to be able to view a specific makeup product's reviews.
  * When I'm on the `/products/:id` page:
    * I can view the product's reviews. 

### Update Reviews 
* As a logged-in user, I want to be able to update my review on a makeup product. 
  * When I'm on the `/products/:id` page:
    * I can click the edit button next to my review and make changes. 
    * I would like the form to tell me which input fields are required and have my previous inputs already populated so if I don't want to change something, the data is already there. 

### Delete Reviews 
* As a logged-in user, I want to be able to delete my review on a makeup product. 
  * When I'm on the `/products/:id` page:
    * I can click the delete button next to my review. 
  * When I'm on the delete modal:
    * I can click 'Delete' to permanently delete the review that I posted for the makeup product. 
