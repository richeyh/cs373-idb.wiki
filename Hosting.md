Our web application is hosted on [Carina by Rackspace](https://getcarina.com/). Carina is a container runtime environment that is built on the open-source [Docker](https://www.docker.com/) Swarm project.

##Docker
We first installed the [Docker Toolbox](https://docs.docker.com/toolbox/overview/).

The Toolbox includes:
* Docker Machine for running `docker-machine` commands
* Docker Engine for running the `docker` commands
* Docker Compose for running the `docker-compose` commands
* Kitematic, the Docker GUI
* A shell preconfigured for a Docker command-line environment
* Oracle VirtualBox

##Carina by Rackspace
* post tutorial link
* connection to Rackspace
* Carina is a Docker Swarm solution hosted in the cloud by Rackspace. It allows you to quickly host and run Docker containers on their hardware. 

##gunicorn
* https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04
* Gunicorn is a service that hosts WSGI applications. Natively flask is built as a WSGI application and can be run as one. This service creates a worker pull that waits for connections on a specific port and then serves back content from the app. 

##nginx
* https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04
* Nginx serves as a cache that redirects traffic from port 80 on the main web page to port 8000 where the gunicorn process takes over the request.

##Flask

##Domain
The domain name we are using for our web application is http://ibdb.me. We were able to register this domain name for free on Namecheap.

###Problems/Issues encountered
* problem
* screenshot
* solution