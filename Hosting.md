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

![Carina by Rackspace](https://657cea1304d5d92ee105-33ee89321dddef28209b83f19f06774f.ssl.cf1.rackcdn.com/carina-logo-69ecb9689d028f8d8f0db1caad4b95472040cb3af32104bbc98716fe2088dca4.svg)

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
3. To build and push image, run the following commands for each image. Replace `${DOCKER_HUB_USERNAME}` with your Docker Hub username.

        $ docker build -t ${DOCKER_HUB_USERNAME}/cs373idb_app app
        $ docker push ${DOCKER_HUB_USERNAME}/cs373idb_app
        $ docker build -t ${DOCKER_HUB_USERNAME}/cs373idb_lb lb
        $ docker push ${DOCKER_HUB_USERNAME}/cs373idb_lb

####Run the application
To run the application, use the `docker-compose up` command.

        $ docker-compose --file docker-compose-prod.yml up -d

To view the application, run the following command and copy and paste the IP address into your web browser.

        $ docker port cs373idb_lb 80

For a more complete tutorial, check out [Develop a Python web application](https://getcarina.com/docs/tutorials/develop-a-python-web-application/)

###Domain
![Namecheap](https://ap.www.namecheap.com/assets/img/logos/namecheap-hd.png)

We got our domain name, [ibdb.me](http://ibdb.me), for free from [Namecheap](https://nc.me/) through their educational program. We manage our domain name at [Namecheap.com](https://www.namecheap.com/).