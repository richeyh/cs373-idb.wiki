#What is an API?
API stands for Application Programming Interface. It is a set of rules and mechanisms that serves as a way of allowing users to access data from another service and integrate it to his or her own application. The API is an indispensable tool for developers and engineers to increase the functionality of their applications without having to reinvent the wheel. There are different API styles, and in our case, web service APIs which use the internet to allow access to its data. The most common types of web service APIs are SOAP, XML-RPC, JSON-RPC, and REST. We use the RESTful API for this project. 

REST stands for Representational State Transfer. REST is different from other types of web service because of its architecture. It utilizes a simple interface, identifies resources within the request, and is able to manipulate its resources via the interface. The most commonly-used data format this type of API uses is JSON or XML.

#Data Scraping
## NYTimes Books API

<p align="center"><img src="https://upload.wikimedia.org/wikipedia/commons/7/77/The_New_York_Times_logo.png" width="500"/></p>

The [NYTimes Books API](http://developer.nytimes.com/docs/books_api/Books_API_Best_Sellers) takes advantage of the RESTful style. Access to the API is free to the public with the condition that the user register for an API key. Usage is also limited to 5,000 requests per day. There are 5 types available from this API: get a best-seller list, search best-seller lists, get the history of a best seller, get an overview of all of the best-seller lists for a given week and get the names of Times best-seller lists. 

Below is an example URI request for a best-selling list:
`http://api.nytimes.com/svc/books/v3/lists/[date/]{list-name}[.response_format]?[optional-param1=value1]&[...]&api-key={your-API-key}`

## Amazon

<p align="center"><img src="http://keichi.de/wp-content/uploads/2013/02/amazon-logo.jpg" width="500"/></p>

For each individual book and author's profile, we have included the book's cover art and description and the author's image and short biography, respectivelly. This was made possible by the NYTimes API which included the link for the Amazon page for each book. Initially we used the [Mechanize](https://pypi.python.org/pypi/mechanize/) and the [Beautiful Soup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/) python packages to accomplish the task of grabbing the HTML from the linked Amazon page and then parsing through the ids and attributes until we found what was needed.

<p align="center"><img src="http://python.memect.com/wp-content/uploads/2014/09/wI7PGlEqCdJPkbsaG8xZtH0YeObPfzHzn2rseb5dXDKNxtGlAwS1NeP79WUrUX18_5cc87f902a2d03a048de87cdb321f9fd01219641f170dc92b1d4777172067266.jpeg" width="300"/></p>

However, we encountered problems due to Mechanize depending on python 2.7, not 3.4. We adapted the scraper to utilize [MechanicalSoup](https://mechanicalsoup.readthedocs.org/en/latest/), which not only worked with python 3.4, but also combined Mechanize and Beautiful Soup into one package. This seemed to be the go to solution while mechanize is still adapting to run in python3. 

## Problems Encountered
Besides the incompatibility of our original scraper with python 3.4, a few problems we encountered were timeouts while attempting to pull data from the New York Times Best-Sellers API and grab the images and text from the Amazon web pages simultaneously. The scraper was a lot slower than the API and the action of populating IBDB.ME's database exceeded the allotted time limit specified by the API. The way we worked around this problem was to first pull all the information we needed from the New York Times Best-Sellers API and then run the scraper after. We also ran into quite a few exception states as well as a chronic 503 response form amazon. We managed to work through the problem by sleeping for 1 second then reattempting the call until a valid response was given. We assumed this issue was due to amazon controlling crawler traffic and the number of hits/second they allow. There were still a few small issues but as stands the scraping seems to give us information for about 95% of books and authors. 

#RESTful API
The IBDB.ME API has two data models: Book and Author. The user can request the entire list of each model or just a single entry with its id. The documentation can be found on the [Apiary page](http://docs.bookapi5.apiary.io/#).

## Books
* To request for the list of all books: ```http://ibdb.me/api/books``` This will return the list of all books in JSON format.

* To request for a single book by its id: ```http://ibdb.me/api/books/{book_id}``` This will return information about the book with the specified id in JSON format.

## Authors
* To request for the list of all authors: ```http://ibdb.me/api/authors``` This will return the list of all authors in JSON format.

* To request for a single author by its id: ```http://ibdb.me/api/authors/{author_id}``` This will return information about the author with the specified id in JSON format.

For more information about the JSON format or to gain a better understanding of its syntax, visit [JSON.org](http://json.org/)

#Search Capability

<p align="center"><img src="https://github.com/richeyh/cs373-idb/blob/dev/app/static/images/search.png" width="400" /></p>

Search was built using [Whoosh](https://pypi.python.org/pypi/Whoosh/). A very comprehensive python library built in pure python for searching data. This tool was then put hand and hand with whoosh-sqlalchmey laid out in the following [guide](http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-x-full-text-search) by Miguel. 

There were a few issues with this approach first off miguel actually had to patch the standard pip version of whoosh-sqlalchmey for python 3 because it was having issues. This version can be found [here](https://github.com/miguelgrinberg/flask-whooshalchemy.git). 

Second issue was that whoosh does not handle the AND and OR sorting required for this part of the project so these had to be written manually. After this was done we created an interface so that both objects could be returned and displayed in one list. We accomplished this by writing get_html and get_link functions so that no matter what object we had we would have a valid way to display it and a way to get the link without having to do if's to test for the type of the objects we have in the list.

![Bootstrap Modal](https://github.com/richeyh/cs373-idb/blob/dev/app/static/images/search_modal.png)

Lastly we had to build a way for users to be able to search from any page. It made sense at first to simply redirect the user to a new page but this seemed like it would be cumbersome if you wanted to do a quick search from the authors page then get back to looking at authors. Instead we decided to add a [twitter bootstrap modal] (http://getbootstrap.com/javascript/#modals) . This modal however would need a way to get the HTML from the previous page so we resulted to AJAX calls to the old endpoint. Here we ran into a problem of how to use the flask url_for command when it expects all url args in solution we decided to just hard code the URL as there was no other solution besides passing around some kind of configuration variable which seemed cumbersome. Once this was completed we now had a search bar that could give you results no matter what page you were on and be able to either click a link and continue your search or quickly get back to the page you were looking at in record time.      