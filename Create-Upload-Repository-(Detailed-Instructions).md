This page describes how to use the [Xconf-OSS Angular Admin](https://wiki.rdkcentral.com/display/RDK/Xconf+Angular+Admin) user interface to configure the RDK Xconf Server to use the Alticast Xconf Log Server software.

## Table of Contents
* [Assumptions](#assumptions)
* [Detailed Instructions](#detailed-instructions)
* [Create Common Xconf Server Configuration](#create-common-xconf-server-configuration)
  * [Environments](#environments)
  * [Model listing](#model-listing)
  * [MAC Address listing](#mac-address-listing)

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

Use the "_**+Create**_" button to bring up the UI to create a new Environment. Fill out the **Id** and **Description** fields and press the "_**Save**_" button to create the _Dev_ environment. See the following image for an example on how to fill out the page:

![Edit Environments Page](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Dev_Environment.png)

After saving, the result should look like:

![Dev Environment Result](https://github.com/alticast/rdk-xconf-logserver/blob/master/doc/images/Xconf_Server_Common_Dev_Environment_Result.png)

### Model listing

### MAC Address listing