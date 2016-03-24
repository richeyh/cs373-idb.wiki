Our web application is hosted on [Carina by Rackspace](https://getcarina.com/). Carina is a container runtime environment that is built on the open-source [Docker](https://www.docker.com/) Swarm project.

##Docker
![docker toolbox](https://www.docker.com/sites/default/files/docker_toolbox_banner_icon.png)

[Docker](https://www.docker.com/) is an open-source project that automates the deployment of applications into containers. To use docker, first install the [Docker Toolbox](https://docs.docker.com/toolbox/overview/).

The Toolbox includes:
* Docker Machine for running `docker-machine` commands
* Docker Engine for running the `docker` commands
* Docker Compose for running the `docker-compose` commands
* Kitematic, the Docker GUI
* A shell preconfigured for a Docker command-line environment
* Oracle VirtualBox

###Docker Hub
Then create a [Docker Hub](https://hub.docker.com/) account to build and ship Docker images.

##Carina by Rackspace
Carina is a Docker Swarm solution hosted in the cloud by Rackspace. It allows you to quickly host and run Docker containers on their hardware. To host a web application on Carina, create an account at [Carina](https://getcarina.com/).

###Create and Connect to the Cluster
1. Login to the [Carina Control Panel](https://app.getcarina.com).
2. Then, on the Clusters page, click **Add Cluster** to create a Docker Swarm Cluster.
3. To connect to the cluster, click on the **Get Access** button associated with the cluster and click **Download File**. The downloaded .zip file contains the cluster credentials. Unzip the file.
4. To configure the client, run the following commands. Replace `<cluster-path>` with the path to your cluster.

        $ cd <cluster-path>
        $ mkdir -p $HOME/bin
        $ mv docker-1.10.1 $HOME/bin/docker
        $ chmod u+x $HOME/bin/docker
        $ export PATH=$HOME/bin:$PATH
        $ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
        $ source docker.env

5. Running the command `docker info` will display the cluster information.
6. To reconnect to the cluster, run the command `source docker.env` in the cluster directory.

For a more complete tutorial, check out [Getting Started on Carina](https://getcarina.com/docs/getting-started/getting-started-on-carina/) by [Everett Toews](https://github.com/everett-toews). He goes through how to run a sample application.

###Deployment on Carina
We used Docker Swarm cluster on Carina as our production deployment environment.

####Initialize the environment
1. Initialize the environment by running the command `source docker.env` in the application's cluster directory.
2. Check the environment by running the command `env | grep DOCKER`.

####Build the images
1. Login to Docker Hub by running the command `docker login`. Once logged in, run `export DOCKER_HUB_USERNAME=<docker-hub-username>`. Replace `<docker-hub-username>` with your username.
2. `cd` into the web application directory.


###gunicorn
Gunicorn is a service that hosts WSGI applications. Natively flask is built as a WSGI application and can be run as one. This service creates a worker pull that waits for connections on a specific port and then serves back content from the app. 

###nginx
Nginx serves as a cache that redirects traffic from port 80 on the main web page to port 8000 where the gunicorn process takes over the request. Here is a [tutorial](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04) that explains how to use gunicorn and nginx with flask.

###Flask

###Domain
The domain name we are using for our web application is http://ibdb.me. We were able to register this domain name for free on [Namecheap](https://www.namecheap.com/).

###Problems/Issues encountered
* problem
* screenshot
* solution