This page describes how to use the [Xconf-OSS Angular Admin](https://wiki.rdkcentral.com/display/RDK/Xconf+Angular+Admin) user interface to configure the RDK Xconf Server to use the Alticast Xconf Log Server software.

## Table of Contents
* [Assumptions](#assumptions)
* [Quick Instructions](#quick-instructions)
* [Detailed Instructions](#detailed-instructions)

# Assumptions

The instructions on this page assume that the user is already familiar with bringing up and configuring the RDK Xconf Server applications. For more information, please refer to the [Xconf Server Overview](https://github.com/alticast/rdk-xconf-logserver/wiki/Xconf-Server-Overview) wiki page. From there, you should be able to navigate to the RDK web site which explains how to run the Xconf Server applications.

# Quick Instructions

In the Xconf Server _Angular Admin UI_, create a upload repository that references the Alticast Xconf Log Server. Select "_**DCM->Upload repository**_" from the menu bar, bringing up the "_**Upload repositories**_" page. Now select the "_**+Create**_" button in the upper, right-hand corner. On the "_**Create Upload repository**_" page, give the log server reference a __Name__, __Description__ and, most importantly, identify the __URL__. Specify the HTTP protocol and locator for the Log Server upload REST API. For example, the URL should look something like

````
http://<log_server_ip_address>:8080/api/v1/logs/upload
````

where __log_server_ip_address__ is the IP Address for the Alticast Xconf Log Server. Refer to the following image for an example.

![Xconf Server Create Upload Reposityr](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_DCM_Create_Upload_Repository.png)

The Alticast Log Server setting may now be used in the Log Upload Settings when creating a DCM Formula.

# Detailed Instructions

Detailed instructions for integrating the Alticast Xconf Log Server with the RDk Xconf Server may be found on the [Create Upload Respository](https://github.com/alticast/rdk-xconf-logserver/wiki/Create-Upload-Repository-(Detailed-Instructions)) wiki page.