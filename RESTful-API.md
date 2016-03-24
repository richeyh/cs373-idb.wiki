##IBDB.ME API
Our API has two data models: Book and Author. The user can request the entire list of each model or just a single entry with its id. The documentation can be found on the [Apiary page](http://docs.bookapi5.apiary.io/#).

### Books
* To request for the list of all books: ```http://ibdb.me/api/books``` This will return the list of all books in JSON format.

* To request for a single book by its id: ```http://ibdb.me/api/books/{book_id}``` This will return information about the book with the specified id in JSON format.

### Authors
* To request for the list of all authors: ```http://ibdb.me/api/authors``` This will return the list of all authors in JSON format.

* To request for a single author by its id: ```http://ibdb.me/api/authors/{author_id}``` This will return information about the author with the specified id in JSON format.