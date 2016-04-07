There are two major entities in our data model: Author and Book. The data model is subject to change as the project progresses.
##UML Diagram
![UML Model](http://yuml.me/diagram/scruffy/class/%2F%2F Cool Class Diagram, [Book]*<->1[Author])

As shown in the UML model, there following relationship can be easily explained:

**Author-Book (1-M):** Multiple books can be written by a single author, and a book is written by one main author. Secondary authors are classified as contributors and are not added to the data model as of right now.

##Author Data Model

**Description:** An author is a person who writes books.

**Attributes:**
* `id(integer)`: The ID of the author, used to identify in the database.
* `first_name(string)`: The first name of the author.
* `last_name(string)`: The last name of the author.
* `bio(string)`: The bio of the author.
* `book_count(integer)`: The number of books the author has had on the New York Times Best Sellers List.
* `best_seller_date(date)`: The most recent week the author has been on the New York Times Best Sellers List.
* `link(string)`: The link to the author's image.
* `Books(Book)`: The list of books the author has had on the New York Times Best Sellers List.

##Book Data Model

**Description:** A book is a written or printed work produced by an author.

**Attributes:**
* `id(integer)`: The ID of the book, used to identify in the database.
* `isbn(string)`: The International Standard Book Number of the book. This number is used to identify unique books such as the edition number and variation of the book.
* `title(string)`: The title of the book.
* `summary(text)`: The summary of the book. Most books have a summary on the back cover.
* `best_seller_date(date)`: The most recent week the book has been on the New York Times Bets Sellers List.
* `best_seller_list(string)`: The specific list the book has been on.
* `book_image(string)`: An image of the front cover of the book.
* `amazon_link(string)`: Amazon product page for the book.
* `author_id(integer)`: A foreign key ID to author that links the book and author of the book.
* `publisher(string)`: The publisher who published the book.
* `author(Author)`: The list of authors that has contributed to writing the book.
* `description(string)`: The description of the book from Amazon.

###SQLAlchemy
SQLAlchemy is a Python SQL Toolkit and Object Relational Mapper that gives application developers the ability to manage databases without the use of SQL. It gives full control and flexibility of SQL while working in Python. This way, developers can focus on using Python instead of using both Python and SQL. It also allows you to construct Python objects that map to any relational database table.