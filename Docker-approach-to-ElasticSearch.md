# Elasticsearch with Docker (locally)

Docker is super powerful and can quickly initialize containers that can be ran locally and those containers can be deployed very easily. With the importance of docker in software development growing I thought it would be a very functional, quick, easy and fun solution to our local dev instances of Elasticsearch. In this wiki I will explain the (few) steps it takes to install and deploy an Elasticsearch instance using docker.


## Step 1: 
The obvious step is to install [Docker](https://www.docker.com/get-started).

## Step 2:
Once docker is installed we can use the docker registry to pull down the latest image of elasticsearch. This can be achieved by running the following command from your favorite command line/terminal:
`docker pull docker.elastic.co/elasticsearch/elasticsearch:Latest.image.version`.
In our case we want the Lastest.image.version as 6.7.1.

## Step 3:
We are gonna want an option to visualize our data and its just a pretty cool interface so we will want to pull down the latest image of Kibana which is achieved by the following command:
`docker pull docker.elastic.co/kibana/kibana:Latest.image.version`.
In our case we want the Lastest.image.version as 6.7.1.

## Step 4: 
We want to create a network to run Kibana and Elasticsearch under using a docker network. To do this run the command `docker network create esnetwork --driver=bridge`.

## Step 5:
Now that we have the network setup all we have to do is run the containers with the two commands:
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name elasticsearch -d --network esnetwork docker.elastic.co/elasticsearch/elasticsearch:Latest.image.version
docker run -p 5601:5601 --name kibana -d --network esnetwork docker.elastic.co/kibana/kibana:Latest.image.version

## Step 6:
Now that we have our containers set we will need to ensure that when we run the containers we will not lose out data from each instance. In the API Repository there is a docker-compose.yml that will preserve the data in our database so to run this we need to navigate to the solution folder of the sogeti-portfolio-api and run: `docker-compose up`. **Note that before we run this we need to ensure that the versions of elasticserach we used in our previous steps match the versions in our docker-compose.yml before we run 'docker-compose up' Now when we navigate to 'localhost:9200' we should see some JSON values and when we navigate to 'localhost:5601' we should see Kibana up and running connected to our elastic instance.
