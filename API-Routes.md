# Users
* A new or logged out user may sign up, log in, and log out.
  * Sign-up: `POST /api/users`
  * Log-in: `POST /api/session`
  * Log-out: `DELETE /api/session`

# Books
* A logged in user may create, update, and delete a Book.
  * Create: `POST /api/new-book`
  * Update: `PUT /api/my-books`
  * Delete: `DELETE /api/my-books`

# Bookshelves
* A logged in user may create, update, and delete a custom Bookshelf.
  * Create: `POST /api/my-bookshelves`
  * Update: `PUT /api/my-bookshelves`
  * Delete: `DELETE /api/my-bookshelves`

# Reviews
* A logged in user may create and delete a Review.
  * Create: `POST /api/reviews/books/:book_id`
  * Delete: `DELETE /api/reviews/books/:book_id`