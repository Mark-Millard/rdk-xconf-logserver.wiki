This page describes how to build and configure the Xconf Log Server using Docker. The host development environment assumes that you are using an Ubuntu 18.04 LTS 64-bit linux platform.

## Table of Contents
* [Server Architecture](#server-architecture)
* [Server Configuration](#server-configuration)
  * [Docker Installation](#docker-installation)
  * [Docker Network Configuration](#docker-network-configuration)

# Server Architecture

The Xconf Log Server is comprised of two Docker containers communicating over a Docker network bridge. The first container is configured for the Cassandra NoSQL DB and the second container is configured for the log server.

# Server Configuration

The information here describes how to set up the log server configuration for a Docker container built using the _Dockerfile_ provided with the _rdk-xconf-logserver_ source. The _Dockerfile_ configuration uses a pre-defined Ubuntu 18.04 LTS 64-bit Docker image distributed via [Docker Hub](https://hub.docker.com/).

## Docker Installation

Instructions for installing Docker on the Ubuntu 18.04 LTS 64-bit host development platform may be found on the [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/engine/install/ubuntu/) web site.

## Docker Network Configuration

The Docker configuration for Cassandra and the log server will use a custom bridge network. To create a new Docker network called x_conf-logserver-network_, do the following:

````
$ docker network create -d bridge xconf-logserver-network
````

Use "_docker network ls_" to verify that the network was created.