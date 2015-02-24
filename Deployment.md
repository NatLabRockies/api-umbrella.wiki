**(NOTE: This is a work in process)**

The intent of this page is to start to describe what a production deployment of API Umbrella looks like.

![Deployment Diagram](https://raw.githubusercontent.com/darylrobbins/api-umbrella/deployment/website/images/docs/deployment.png)

A production deployment consists of three types of nodes:
* **API Umbrella Router** (including a gatekeeper and optionally a static website and/or admin portal)
* **MongoDB nodes** for storing configuration and operational data
* **ElasticSearch nodes** for gathering usage analytics

The embedded MongoDB and ElasticSearch servers included in the all-in-one package should not be used in a production deployment. Instead, these two services should each be configured independently according to their respective best practices.

*(Are we recommending the all-in-one package for setting up the router in a production deploy?)*

## Router

The Router is the core of the API Umbrella deployment. There should be one or more of them, fronted by a Load Balancer.

The `/etc/api-umbrella/api-umbrella.yml` configuration file for the router nodes should look something like the following:

    services:
      - router
      - web
    web:
      admin:
        initial_superusers:
          - <insert email of admin here>
    mongodb:
      url: "mongodb://<user>:<password>@<host1>:<port1>,<host2>:<port2>[,...]/<database>"
    elasticsearch:
      hosts:
        - "http://<server1>:<port1>"
        - "http://<server2>:<port2>"
        ...

## Web Portal

## General Database (MongoDB)

## Log Database