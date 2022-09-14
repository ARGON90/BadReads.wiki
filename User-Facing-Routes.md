# Users
* A new or logged out user may sign up, log in, and log out.
  * Sign-up: `GET/POST /signup`
  * Log-in: `GET/POST /login`

# Books
* Get all books, user books, and book details.
  * All: `GET /books`
  * User: `GET /my-books`
  * One: `GET /books/:book_id`
* A logged in user may create, update, and delete a book.
  * Create/Update/Delete: `POST/PUT/Delete /my-books`


# Bookshelves
* Get user bookshelves.
  * `GET /my-bookshelves`
* A logged in user may create, update, and delete a custom bookshelf.
  * Create/Update/Delete: `POST/PUT/DELETE /my-bookshelves`



# Reviews
* Get all reviews that belong to a specific book.
  * `GET /api/reviews/books/:book_id`
* A logged in user may create and delete a Review.
  * Create: `POST /api/reviews/books/:book_id`
  * Delete: `DELETE /api/reviews/books/:book_id`