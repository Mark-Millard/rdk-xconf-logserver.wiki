This page provides hints to troubleshoot the Xconf Log Server configuration.

## Unable to connect to Cassandra Docker container

If you are having trouble connecting to the Cassandra DB docker container when starting up the Xconf Log server, then it may be because the “hosts” IP address is incorrect.

Use the following command to see what the IP Address is for the docker container:

`````
$ docker network inspect xconf-logserver-network -f "{{json .Containers}}"
`````

You should see something like:

`````
{
    "eceb27dc2239957b60bcaf5a534f15eb30f6d689674c2b2f9b952d435dfb9ba3": {
    "Name":"xconf-logserver-cassandra",
    "EndpointID": "784b4018b0c50af81c86f199ddc1eff32063c7ce69ae4bee296837b8983b929b",
    "MacAddress": "02:42:ac:13:00:02",
    "IPv4Address": "172.19.0.2/16",
    "IPv6Address": ""
    }
}
`````

Use the **Ipv4Address** value for the _config.yml_ configuration

`````
cassandra:
    hosts: [
        "172.19.0.2"
    ]
````
