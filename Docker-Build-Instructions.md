This page describes how to build and configure the Xconf Log Server using Docker. The host development environment assumes that you are using an Ubuntu 18.04 LTS 64-bit linux platform.

## Table of Contents
* [Server Architecture](#server-architecture)
* [Server Configuration](#server-configuration)
  * [Docker Installation](#docker-installation)
  * [Docker Network Configuration](#docker-network-configuration)
  * [Cassandra Configuration](#cassandra-configuration)
    * [Database Storage](#database-storage)
    * [Cassandra DB Setup](#cassandra-db-setup)
      * [Connect to Cassandra Server Instance](#connect-to-cassandra-server-instance-cqlsh)
      * [Specify Keyspace](#specify-keyspace)
      * [Create Tables](#create-tables)
        * [LogEntry Table](#logentry-table)
        * [LogOwner Table](#logowner-table)
        * [LogSize Table](#logsize-table)
        * [LogTimestamp Table](#logtimestamp-table)
      * [Create Column Indices](#create-column-indices)
  * [Xconf Log Server](#xconf-log-server)
    * [Log Server Build Instructions](#log-server-build-instructions)
      * [Log Server Configuration](#log-server-configuration)
      * [Run Docker Container](#run-docker-container)

# Server Architecture

The Xconf Log Server is comprised of two Docker containers communicating over a Docker network bridge. The first container is configured for the log server and the second container is configured for a Cassandra NoSQL database. The log server is designed to store the log files using a shared volume between the Docker container and the host machine. Meta-data, information about the log file, is stored in the Cassandra DB.

# Server Configuration

The information here describes how to set up the log server configuration for a Docker container built using the _Dockerfile_ provided with the _rdk-xconf-logserver_ source. The _Dockerfile_ configuration uses a pre-defined Ubuntu 18.04 LTS 64-bit Docker image distributed via [Docker Hub](https://hub.docker.com/).

## Docker Installation

Instructions for installing Docker on the Ubuntu 18.04 LTS 64-bit host development platform may be found on the [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/engine/install/ubuntu/) web site.

## Docker Network Configuration

The Docker configuration for Cassandra and the log server will use a custom bridge network. To create a new Docker network called _xconf-logserver-network_, do the following:

````
$ docker network create -d bridge xconf-logserver-network
````

Use "_docker network ls_" to verify that the network was created.

## Cassandra Configuration

The Cassandra DB runs in a Docker container, utilizing an official image downloaded from the [Docker Hub](https://hub.docker.com/_/cassandra). For this configuration, Cassandra v3.111.9 is used.

Downloading and running the Cassandra instance is simple:

````
$ docker run --name xconf-logserver-cassandra --network xconf-logserver-network -d cassandra:3.11.9
````

This should pull version 3.11.9 of the Docker Cassandra image and start the container.  The container will be named _xconf-logsserver-cassandra_.

Use "_docker image ls_" and "_docker container ls_" to confirm that the Docker Cassandra image was built and that the container is running.

### Database Storage

Create a data directory on the host system (outside the container) and mount this to a directory visible from inside the container. This places the database files in a known location on the host system, and makes it easy for tools and applications on the host system to access the files. Make sure that the directory exists, and that the directory permissions and other security mechanisms on the host system are set up correctly.

````
$ sudo mkdir -p /opt/logserver/cassandra
$ sudo chown -R <user> /opt/logserver
$ chgrp -R <group> /opt/logserver
$ chmod -R 755 /opt/logserver/cassandra
````

Where **\<user\>** is the file owner for the directory "_/opt/logserver_" and **\<group\>** is the file group for the directory "_/opt/logserver_". The linux owner and group should already exist on the host development platform before running the above commands.

Then start the Cassandra container like this:

````
$ docker run --name xconf-logserver-cassandra -v /opt/logserver/cassandra:/var/lib/cassandra --network xconf-logserver-network -d cassandra:3.11.9
````

The "_-v /opt/logserver/cassandra:/var/lib/cassandra_" part of the command mounts the "_/opt/logserver/cassandra_" directory from the underlying host system as "_/var/lib/cassandra_" inside the container, where Cassandra by default will write its data files.

> **Note**: you will probably need to stop the running container started above before restarting it with the mapped storage volume. You may also need to remove (or rename) the container to be able to reuse the name _xconf-logserver-cassandra_.

### Cassandra DB Setup

You should now be ready to  configure the Cassandra database for the Xconf log server.

#### Connect to Cassandra Server Instance (cqlsh)

The following command starts another Cassandra container instance and runs cqlsh (Cassandra Query Language Shell) against your original Cassandra container, allowing you to execute CQL statements against your database instance:

````
$ docker run -it --network xconf-logserver-network --rm cassandra:3.11.9 cqlsh xconf-logserver-cassandra
````

You should see something like:

````
Connected to Test Cluster at xconf-logserver:9042.
[cqlsh 5.0.1 | Cassandra 3.11.9 | CQL spec 3.4.4 | Native protocol v4]
Use HELP for help.
cqlsh>
````

More information about the CQL can be found in the [Cassandra documentation](https://cassandra.apache.org/doc/latest/cql/index.html).

#### Specify Keyspace

To create the Xconf log server keyspace, enter the following command at the "**cqlsh>**" prompt:

````
CREATE KEYSPACE "LogDataService" WITH replication = {
'class': 'SimpleStrategy',
'replication_factor': '1'
};
````

This creates the keyspace, **LogDataService**.

To use this keyspace, do the following:

````
cqlsh> USE “LogDataService”;
````

#### Create Tables

To create the data model tables, enter the following command at the "**cqlsh:LogDataService>**" prompt:

##### LogEntry Table

````
CREATE TABLE "LogEntry" (
  time_id timeuuid,
  file_name text,
  location text,
  contact text,
  description text,
  PRIMARY KEY ((time_id), file_name, contact, description, location)
);
````

This will create a table called **LogEntry** with the following columns

* **time_id** - A unique identifier based on a timestamp. The primary key.
* **file_name** - The name of the file (i.e. B827EBEADCAB_Logs_03-31-20-09-55PM.tgz).
* **location** - The location of the file (i.e. URL to local file system or remote server).
* **contact** - Contact information for the file owner (i.e. email address or user name).
* **description** - A textual description of the file contents.

##### LogOwner Table

````
CREATE TABLE "LogOwner" (
  time_id timeuuid,
  owner text,
  PRIMARY KEY ((time_id), owner)
);
````

This will create a table called **LogOwner** with the following columns

* **time_id** - A unique identifier based on a timestamp. The primary key.
* **owner** - The owner of the file (i.e. STB MAC Address - B827EBEADCAB).

##### LogSize Table

````
CREATE TABLE "LogSize" (
  time_id timeuuid,
  size bigint,
  PRIMARY KEY ((time_id), size)
);
````

This will create a table called **LogSize** with the following columns

* time_id - A unique identifier based on a timestamp. The primary key.
* size - The size of the file (in Bytes).

##### LogTimestamp Table

````
CREATE TABLE "LogTimestamp" (
  time_id timeuuid,
  create_date timestamp,
  modify_date timestamp,
  PRIMARY KEY ((time_id), create_date)
);
````

This will create a table called **LogTimestamp** with the following columns

* **time_id** - A unique identifier based on a timestamp. The primary key.
* **create_date** - A date stamp indicating when the file was created (i.e. UTC).
* **modify_date** - A date stamp indicating when the file was last modified (i.e. UTC)

#### Create Column Indices

In order to query against each of the columns, create an index for each column. At the "_cqlsh:LogDataService>_" prompt, enter the following four commands:

````
cqlsh:LogDataService> CREATE INDEX ON "LogEntry" (file_name);
cqlsh:LogDataService> CREATE INDEX ON "LogOwner" (owner);
cqlsh:LogDataService> CREATE INDEX ON "LogTimestamp" (create_date);
cqlsh:LogDataService> CREATE INDEX ON "LogSize" (size);
````

> **Note**: the columns, “_contact_”, “_description_” and “_location_” in the LogEntry table will not be searchable since we are not indicating that they are secondary keys.

## Xconf Log Server

The Xconf Log Server may be built and executed as a Docker image.

### Log Server Build Instructions

Begin by downloading the Xconf Log Server source from Github.

````
$ git clone https://github.com/Mark-Millard/rdk-xconf-logserver.git
````

A “_Dockerfile_” has been provided that may be use for the construction of the image. To build the image, do the following:

````
$ cd rdk-xconf-logserver/docker
$ docker build --no-cache --rm -t logserver:v0.1.0 .
````

To check whether the image was created successfully, use:

```
$ docker image ls -a
```

You should see a **REPOSITORY** image listing for "_logserver_" with the build **TAG** "_v0.1.0_".

#### Log Server Configuration

This build uses the default configuration, _config.yml_, located in “_/etc/logserver_”. The Cassandra host is specified for the _xconf-logserver-cassandra_ Docker container described above. Logs will be stored locally under the directory "_/opt/logserver/logs_".

#### Run Docker Container

To run the Docker container, and thus the Xconf Log Server, use:

````
$ docker run --network xconf-logserver-network -p 8080:8080 -v /opt/logserver/logs:/opt/logserver/logs -t -i logserver:v0.1.0
````

The **xconf-logserver-network** is the Docker bridge network configured to work with the Cassandra DB Docker container (see above). If the log server is configured to use a different Cassandra server, then the **--network** option may be dropped.

The log server Docker port **8080** is mapped to the Docker host platform running the log server. If the log server is configured to use a different port (see _config.yml_), then this port should be modified appropriately to map the correct value.

The log server Docker directory, **/opt/logserver/logs** is mapped to the Docker host platform directory **/opt/logserver/logs**. If the _config.yml_ file specifies a different directory, then this volume specification should be modified appropriately to map the correct location.

 