Python was used in this project as a major part of the back-end implementation. It is an open source object-oriented programming language, comparable to Perl, Ruby, and Java. 

##Flask
Flask is micro web framework written in Python. It is also based on the Werkzeug toolkit and Jinja2 template engine. The reason it is called a micro framework is that it does not force its users to use a particular tool or library, but allows the developer to use extensions to add application features as if they were native to Flask. In this project, it was used in conjuction with nginx and gunicorn to help implement the back-end server.

In our case we built our project in the [application factory](http://flask.pocoo.org/docs/0.10/patterns/appfactories/) style of flask. This style has its pros and cons but in our opinion this is the best way to go about building a large project like this. 

* **Gunicorn** is a service that hosts WSGI applications. Natively, Flask is built as a WSGI application and can be run as one. This service creates a worker pull that waits for connections on a specific port and then serves back content from the app. 

* **Nginx** serves as a cache that redirects traffic from port 80 on the main web page to port 8000 where the gunicorn process takes over the request. Nginx also handles the 404 pages and server error pages that our users see if that occurs. This would also allow us in the future to run multiple applications all listening on port 80 of the nginx server but hitting different ports on the host machine allowing a django app to run side by side with a flask app. 

This [tutorial](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04) that explains how to use gunicorn and nginx with flask.

We in this case have also plugged in a few extra goodies of our own.
* **Flask-admin** A utility for building in a feature complete admin page for model and file manipulation. It empowers the users to quickly have CRUD methods for models and also allows to easily build authentication out. 
* **Flask-migrate** A migration tool written by Miguel Greenberg arguably one of the best tutorial writers in the flask world. But it allows user to update DB models without hosing all of your data. This was if in the future we decide that a certain model needs more or less columns we can quickly update our immense database of information without having to dumb it all and regenerate it all over again. 