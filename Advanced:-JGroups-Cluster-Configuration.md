# Overview
By default Orbit leverages JGroups and Infinispan to cluster servers together.
The default Orbit configuration uses UDP Multicast based on the cluster name but can be customized where required.

 # TCP Discovery
Cloud providers (such as AWS) often do not provide UDP multicast support. In these scenarios TCPPing is one possible alternative if the server addresses (IP or hostname) are known ahead of time.

Orbit exposes the JGroups configuration so developers can configure the clustering as they require.  

# Advanced Usage
To perform more advanced changes to the JGroups stack it is possible to write a custom JGroups configuration file and add it the the classpath.

```
classpath:/conf/jgroups.xml
```
When using maven this will be: src/main/resources/conf/jgroups.xml