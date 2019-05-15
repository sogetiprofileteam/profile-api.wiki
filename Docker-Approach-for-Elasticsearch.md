# Elasticsearch with Docker (locally)

Docker is super powerful and can quickly initialize containers that can be ran locally and those containers can be deployed very easily. With the importance of docker in software development growing I thought it would be a very functional, quick, easy and fun solution to our local dev instances of Elasticsearch. In this wiki I will explain the steps it takes to install and deploy an Elasticsearch and Kibana instance using docker.


## Step 1: 
Install [Docker](https://www.docker.com/get-started).

## Step 2:
Once docker is installed we can use the docker registry to pull down the latest image of elasticsearch. This can be achieved by running the following command from your favorite command line/terminal:
`docker pull docker.elastic.co/elasticsearch/elasticsearch:Latest.image.version`.
In our case we want the Lastest.image.version as 7.0.1.

## Step 3:
We are gonna want an option to visualize our data so we will want to pull down the latest image of Kibana which is achieved by the following command:
`docker pull docker.elastic.co/kibana/kibana:Latest.image.version`.
In our case we want the Lastest.image.version as 7.0.1.

## Step 4: 
Create a network to run Kibana and Elasticsearch. To do this run the command `docker network create esnetwork --driver=bridge`.

## Step 5:
Now that we have the network setup, run the containers with the following commands:
`docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name elasticsearch -d --network esnetwork docker.elastic.co/elasticsearch/elasticsearch:Latest.image.version`
and
`docker run -p 5601:5601 --name kibana -d --network esnetwork docker.elastic.co/kibana/kibana:Latest.image.version`

## Step 6:
Now that we have our containers running we will cluster Kibana and ElasticSearch. This will also be a good approach to multi node solutions later on. Navigate to the solution folder and run: `docker-compose up`. Now when we navigate to 'localhost:9200' we should see our running instance of ES and when we navigate to 'localhost:5601' we should see Kibana running connected to our elastic instance. To terminate the cluster run command `docker-compose down`. To terminate cluster and destroy data volumes run `docker-compose down -v`.