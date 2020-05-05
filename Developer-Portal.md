This page provides a portal for disseminating Developer information.

# Server Architecture

The following image shows how the Alticast Xconf Log Server is defined in context of the RDK Xconf Server technology.

![Alticast Log Server Architecture](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Alticast-LogServer-Architecture.png)

The Alticast Log Server is a RDK component that works in conjunction with the RDK Xconf Server, providing services for uploading and downloading logs collected from an RDK Xconf Client. The log server may be configured independently from the the RDK Xconf Server, using a separate Cassandra DB to manage meta-data associated with the log files.

# Docker Support

Instructions for building the Docker image of the Xconf Log Server may be found on the [Docker Build Instructions wiki page](https://github.com/alticast/rdk-xconf-logserver/wiki/Docker-Build-Instructions).