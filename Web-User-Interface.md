This page provides information on how to navigate the Xconf Log Server WebUI.

## Table of Contents
* [Launch the Xconf Log Server WebUI](#launch-the-xconf-log-server-webui)
* [Description](#description)

# Launch the Xconf Log Server WebUI

To launch the Web user interface, simply type the following log server URL into a Web browser:

````
http://<host_ip_address>:<port>/index
````

where **host_ip_address** is the IP Address for the Xconf Log Server and **port** is the port that the server will be listening on.

For example: "_http://192.168.1.26:8080/index_"

The web page should look something like:

![WebUI Landing Page](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Alticast-LogServer-WebUI.png)

# Description

Referring to the image above, you can see that the WebUI provides a listing of the log files being served by the  host. The user interface provides a way to navigate multiple pages if there are a large number of files to display. The number of listings per page may be controlled by a pull-down menu selection in the upper right-hand corner of the screen.

Each entry (row) in the listing displays the name of the log file, the creation date for the file and the size of the file (in bytes). There is also an icon for downloading and deleting the log file from the server.

On the left-hand side of interface, you can search for logs based on filter criterea. Filters include:
* Search by file name
* Search by file size (within a range of values)
* Search by file creation date (within a range of dates)

## Search by File Name

To obtain a list of the logs by file name, simply type in the name of the file in the "**File Name**" field. If a log file exists by that name, then it will appear in the list when the "**Search**" button is pressed. If no matching entries are found, then an empty list will be displayed.

````
Note: wildcards are not yet supported by the REST API used to query the log server. This is currently a limitation of the version of Cassandra CQL being used.
````