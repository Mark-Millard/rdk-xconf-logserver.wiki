This page provides information on how to navigate the Xconf Log Server WebUI.

## Table of Contents
* [Launch the Xconf Log Server WebUI](#launch-the-xconf-log-server-webui)
* [Description](#description)
  * [Search by File Name](#search-by-file-name)
  * [Search by File Size](#search-by-file-size)
  * [Search by File Creation Date](#search-by-file-creation-date)
* [UI Configuration](#ui-configuration)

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

Referring to the image above, you can see that the WebUI provides a listing of the log files being served by the  host. The user interface provides a way to navigate multiple pages if there are a large number of files to display. The number of listings per page may be controlled by a pull-down menu selection in the upper right-hand corner of the table.

Each entry (row) in the listing displays the name of the log file, the creation date for the file and the size of the file (in bytes). There is also an icon for downloading and deleting the log file from the server.

On the left-hand side of interface, you can search for logs based on filter criterea. Filters include:
* Search by file name
* Search by file size (within a range of values)
* Search by file creation date (within a range of dates)

## Search by File Name

To obtain a list of the logs by file name, simply type in the name of the file in the "**File Name**" field. If a log file exists by that name, then it will appear in the list when the "**Search**" button is pressed. If no matching entries are found, then an empty list will be displayed.

> :information_source: **Note**: wildcards are not yet supported by the REST API used to query the log server. This is currently a limitation of the version of Cassandra CQL being used.

## Search by File Size

To obtain a list of the logs which are of a certain size, use the "**File Size**" fields. The two fields are used to specify a range for the size query. The left field is the lower bound for the range and the right field is the upper bound; the value in the field is inclusive. A mathematical expression for the range may be thought of as "_lower_bound >= search_result <= upper_bound_"

For example:

````
Lower Bound: 20720
Upper Bound: 89900

will search for all log files that have a size between 20720 and 89900 bytes.
````

If only the lower bound field is specified, leaving the upper bound field empty, then all logs matching the lower bound value **and** greater will be returned.

If only the upper bound field is specified, leaving the lower bound field empty, then all logs matching the upper bound value **and lesser** will be returned.

## Search by File Creation Date

The filter for searching for logs by creation date works similar to the size query, using a range of dates to determine the query. The two "**Create Date**" fields are used to specify a range for the creation date query. The left field is the lower bound for the range and the right field is the upper bound; the value in the field is inclusive. A mathematical expression for the range may be thought of as "_lower_bound >= search_result <= upper_bound_".

When selecting one of the range fields, a calendar will pop-up, allowing the the user to select a date. After the date range is identified, use the "**Search**" button to perform the query.

> :information_source: **Note**: currently there is no option to select a time range in addition to the date.

# UI Configuration

The Web UI can be configured by modifying the Javascript file _Config.js_. In fact, this must be done in order to point the **BASE_URI** to the
Xconf Log Server's REST API. For example:

`````
// Set BASE_URI to the URL for the XConf Log Server RESTful API.
BASE_URI: "http://52.7.35.185:8080/api/v1/logs"
`````
will reference the server at IP address **52.7.35.185**.

The _Config.js_ file can be found in the _**src/templates/js**_ directory.