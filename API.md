``###What is an API?
API stands for Application Programming Interface. It is a set of rules and mechanisms that serves as a way of allowing users to access data from another service and integrate it to his or her own application. The API is an indispensable tool for developers and engineers to increase the functionality of their applications without having to reinvent the wheel. There are different API styles, and in our case, web service APIs which use the internet to allow access to its data. The most common types of web service APIs are SOAP, XML-RPC, JSON-RPC, and REST. We use the RESTful API for this project. 

REST stands for Representational State Transfer. REST is different from other types of web service because of its architecture. It utilizes a simple interface, identifies resources within the request, and is able to manipulate its resources via the interface. The most commonly-used data format this type of API uses is JSON or XML.

###The New York Times Books API: Best Sellers
The [NYTimes Books API](http://developer.nytimes.com/docs/books_api/Books_API_Best_Sellers) takes advantage of the RESTful style. Access to the API is free to the public with the condition that the user register for an API key. Usage is also limited to 5,000 requests per day. There are 5 types available from this API: get a best-seller list, search best-seller lists, get the history of a best seller, get an overview of all of the best-seller lists for a given week and get the names of Times best-seller lists. 

Below is an example URI request for a best-selling list:
```http://api.nytimes.com/svc/books/{version}/lists/[date/]{list-name}[.response_format]?[optional-param1=value1]&[...]&api-key={your-API-key}```

To supplement the data collected from this API, we also use [ISBNdb](http://isbndb.com/api/v2/docs/books) and [Goodreads](http://www.goodreads.com/api), both RESTful style APIs.

###IBDB.ME API
[details about our API]
[What is Apiary and how was it used to make our API]