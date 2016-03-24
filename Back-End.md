Python was used in this project as a major part of the back-end implementation. It is an open source object-oriented programming language, comparable to Perl, Ruby, and Java. 

##Flask
Flask is micro web framework written in Python. It is also based on the Werkzeug toolkit and Jinja2 template engine. The reason it is called a micro framework is that it does not force its users to use a particular tool or library, but allows the developer to use extensions to add application features as if they were native to Flask. In this project, it was used in conjuction with nginx and gunicorn to help implement the back-end server.

###gunicorn
Gunicorn is a service that hosts WSGI applications. Natively, Flask is built as a WSGI application and can be run as one. This service creates a worker pull that waits for connections on a specific port and then serves back content from the app. 

###nginx
Nginx serves as a cache that redirects traffic from port 80 on the main web page to port 8000 where the gunicorn process takes over the request. Here is a [tutorial](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04) that explains how to use gunicorn and nginx with flask.