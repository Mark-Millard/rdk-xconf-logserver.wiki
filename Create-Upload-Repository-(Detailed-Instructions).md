This page describes how to use the [Xconf-OSS Angular Admin](https://wiki.rdkcentral.com/display/RDK/Xconf+Angular+Admin) user interface to configure the RDK Xconf Server to use the Alticast Xconf Log Server software.

## Table of Contents
* [Assumptions](#assumptions)
* [Detailed Instructions](#detailed-instructions)
* [Create Common Xconf Server Configuration](#create-common-xconf-server-configuration)
  * [Environments](#environments)
  * [Model listing](#model-listing)
  * [MAC Address listing](#mac-address-listing)
* [Create Upload Repository](#create-upload-repository)

# Assumptions

The instructions on this page assume that the user is already familiar with bringing up and configuring the RDK Xconf Server applications. For more information, please refer to the [Xconf Server Overview](https://github.com/alticast/rdk-xconf-logserver/wiki/Xconf-Server-Overview) wiki page. From there, you should be able to navigate to the RDK web site which explains how to run the Xconf Server applications.

# Detailed Instructions

## Create Common Xconf Server Configuration

To effectively use the Xconf Server services, some common elements must first be configured:
* Environments - Configuration grouping categories
* Models - RDK set-top device model listing
* MAC Addresses - RDK set-top device MAC Address listing

### Environments

In the RDK Xconf _Angular Admin UI_ application, create a development environment configuration by selecting the "_**Common->Environments**_" pull-down menu from the tool bar.

![Empty Environments Page](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Empty_Environments.png)

#### Create an Environment

Use the "_**+Create**_" button to bring up the UI to create a new Environment. Fill out the **Id** and **Description** fields and press the "_**Save**_" button to create the _Dev_ environment. See the following image for an example on how to fill out the page:

![Edit Environments Page](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Dev_Environment.png)

After saving, the result should look like:

![Dev Environment Result](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Dev_Environment_Result.png)

### Model listing

The Models listing interface is used to specify RDK set-top device manufacturing model information. For this demonstration, use the RDK Raspberry Pi reference device.

In the Xconf _Angular Admin UI_ application, select the "_**Common->Models**_" pull-down menu from the tool bar.

![Empty Models Listing](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Empty_Models.png)

#### Create a STB Model

Use the "_**+Create**_" button to bring up the UI to create a new Model. Fill out the **Id** and **Description** fields and press the "_**Save**_" button to create the _RPI_ model definition. See the following image for an example on how to fill out the page:

![Raspberry Pi Model Defintion](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Model_Raspberry_Pi.png)

After saving, the Models listing should look like:

![RPI Models Listing](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Model_Raspberry_Pi_Result.png)

### MAC Address listing

The MAC Address listing interface is used to specify the RDK set-top device MAC Address that Xconf services will be integrating with. Specify the MAC Address for the Raspberry Pi reference device.

In the Xconf _Angular Admin UI_ application, select the "_**Common->MAC**_" pull-down menu from the tool bar.

![Empty Mac Lists](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Empty_MAC_Lists.png)

#### Create a STB Mac Address

Use the "_**+Create**_" button to bring up the UI to create a new MAC Address list. Fill out the **Name** and **Data** fields and press the "_**Save**_" button to create the _RPI_ MAC Address. The _Data_ field is where you specify the MAC Address. See the following image for an example on how to fill out the page:

![MAC Address UI](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Add_MAC_List.png)

After saving, the MAC Address listing should look like:

![MAC Address Result](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Add_MAC_List_Result.png)

# Create Upload Repository

In the Xconf Server _Angular Admin UI_, create a upload repository that references the Alticast Xconf Log Server.

Select "_**DCM->Upload repository**_" from the menu bar, bringing up the "_**Upload repositories**_" page. Now select the "_**+Create**_" button in the upper, right-hand corner.

![Empty Upload Repositories](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_DCM_Empty_Upload_Repositories.png)

#### Create an Upload Repository Reference

On the "_**Create Upload repository**_" page, give the log server reference a __Name__, __Description__ and, most importantly, identify the __URL__. Specify the HTTP protocol and locator for the Log Server upload REST API. For example, the URL should look something like

````
http://<log_server_ip_address>:8080/api/v1/logs/upload
````

where __log_server_ip_address__ is the IP Address for the Alticast Xconf Log Server. Refer to the following image for an example.

![Xconf Server Create Upload Reposityr](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_DCM_Create_Upload_Repository.png)

After saving, the upload repository should look like:

![Upload Repository Result](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_DCM_Upload_Repositories.png)

The Alticast Log Server setting may now be used in the Log Upload Settings when creating a DCM Formula.
