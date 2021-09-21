### HTML

* ```GET /``` ```StaticPagesController#root```

### API Endpoints

### ```users```

* ```GET /api/users/:user_id``` - returns user's profile page, including books they have shelved and their reviews and ratings
* ```POST /api/users``` - user registration

### ```session```

* ```POST /api/session``` - user login
* ```DELETE /api/session``` - user logout

### ```books```

* ```GET /api/books/:book_id``` - return's a book's info page, listing book information and recent reviews by users

### ```reviews```

* ```GET /api/books/:book_id/reviews/:review_id``` - returns a specific review for a book
* ```GET /api/books/:book_id/reviews``` - returns all reviews for a specific book
* ```POST /api/books/:book_id/reviews``` - post a review for a specific book
* ```PATCH /api/books/:book_id/reviews/:review_id``` - edit a review (must be review of logged in user)
* ```DELETE /api/books/:book_id/reviews/:review_id``` - delete a review (must be review of logged in user)