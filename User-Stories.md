# User Stories

## Users

### Sign Up

* As a new user, I want to sign up for Badreads using a signup form so that I can access user features on Badreads.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and password into a form.
    * I want to be logged in after successful completion of the sign-up form.
  * When I enter invalid data I want the form to intelligently clear and error-handle.

### Log in

* As an existing user, I want to log in for Badreads using a login form so that I can access user features on Badreads.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username, and password into a form.
    * I want to be logged in after successful completion of the sign-up form.
  * When I enter invalid data I want the form to intelligently clear and error-handle.

### Demo User

* As a new user, I want to log in as a demo user for Badreads using a demo button so that I can access user features on Badreads with ease.
  * When I'm on the `/signup` page:
    * I would like a link saying "login as demo" to redirect me to the login page
  * When I'm on the `/login` page:
    * I would like to be able to click the "login as demo" button and log in as a predetermined user.

### Log Out

* As a logged in user, I want to log out via a log out button in the dropdown from the user icon in the nav bar.
  * I want to be able to do this on any page and be redirected to the homepage

## Reviews

### Create a Review

* As a logged in user I would like to be able to leave a review on a banned book so that I can let other users know my thoughts and influence the rating.
   * When I am on the `/books/<book_id>` page I would like to be able to leave a review on a book.
   * I can only leave one review per book.

### Read a Review

* As a user I would like to be able to see reviews on a banned book so that I can get an idea of how good a banned book is.
   * When I am on the `/books/<book_id>` page I would like to be able see all of the reviews for that book.

### Delete a Review

* As a logged in user I would like to be able to delete my review of a banned book so that It will be gone from the list of reviews for that book.
   * When I am on the `/books/<book_id>` page I would like to be able to delete my review.