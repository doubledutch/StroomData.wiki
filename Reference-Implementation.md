The reference implementation for Stroom Data is a java based process that allows you to host all of the different components from the Stroom specification within one process. You will need Java 8 in order to run it.

The service is started using java as follows.

````
java -jar multihost-0.1.jar stroomconfig.json
````

If you start it without any configuration parameters, it will start up a simple stream service that stores its data in "./streamdata/". You can give it a single configuration file - either as the name of a local file or as a url if you store the configuration in a service such as consul or in a stream on a different Stroom node.

The following snippet shows default configuration used if you do not supply one. If you do give a configuration at startup, but don't include all parameters, these are also the defaults that will be used.

````
{
    "streams":{
        "path":"./streamdata/",
        "commit_batch_size":32,
        "commit_batch_timeout":50
    },
    "api":{
        "port":8080
    },
    "filters":[],
    "aggregates":[]
}
````

# Configuration

## Filters
