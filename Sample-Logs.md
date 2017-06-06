## During app installation

```
2017-02-08 13:21:12,793 | INFO  | -message-handler | ApplicationManager               | 127 - org.onosproject.onos-core-net - 1.9.0.SNAPSHOT | Application com.vz.onosproject.zeromqprovider has been installed
```

## During app activation

```
2017-02-08 13:22:34,335 | INFO  | -message-handler | ApiDocManager                    | 156 - org.onosproject.onos-rest - 1.9.0.SNAPSHOT | Sample app REST API registered at /onos/zeromqprovider
2017-02-08 13:22:34,423 | INFO  | -message-handler | ZeromqSBControllerImpl           | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | ZMQ DeviceController Started
2017-02-08 13:22:34,444 | INFO  | -message-handler | ZeromqDeviceProvider             | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | #### Controller is not null
2017-02-08 13:22:34,445 | INFO  | -message-handler | ZeromqDeviceProvider             | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | #### providerService is not null
2017-02-08 13:22:34,462 | INFO  | -message-handler | ZeromqDeviceProvider             | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | DeviceProvider Started
2017-02-08 13:22:34,463 | INFO  | -message-handler | ZMQAppComponent                  | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | Started
2017-02-08 13:22:34,463 | INFO  | pool-17-thread-1 | ZeromqSBControllerImpl           | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | ### Starting executorService ###
2017-02-08 13:22:34,780 | INFO  | -message-handler | HttpServiceFactoryImpl           | 65 - org.ops4j.pax.web.pax-web-runtime - 3.2.9 | Binding bundle: [com.vz.onosproject.zeromqprovider [176]] to http service
2017-02-08 13:22:34,810 | INFO  | -message-handler | ApplicationManager               | 127 - org.onosproject.onos-core-net - 1.9.0.SNAPSHOT | Application com.vz.onosproject.zeromqprovider has been activated
```

## During app deactivation

```
2017-02-08 13:26:23,319 | INFO  | -message-handler | FeaturesServiceImpl              | 20 - org.apache.karaf.features.core - 3.0.8 | Uninstalling feature zeromqprovider 1.0-SNAPSHOT
2017-02-08 13:26:23,380 | INFO  | -message-handler | ZeromqDeviceProvider             | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | DeviceProvider Stopped
2017-02-08 13:26:23,380 | INFO  | -message-handler | ZMQAppComponent                  | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | Stopped
2017-02-08 13:26:23,381 | INFO  | -message-handler | ApiDocManager                    | 156 - org.onosproject.onos-rest - 1.9.0.SNAPSHOT | Sample app REST API unregistered
2017-02-08 13:26:23,382 | INFO  | -message-handler | ZeromqSBControllerImpl           | 176 - com.vz.onosproject.zeromqprovider - 1.0.0.SNAPSHOT | ZMQ DeviceController Stopped
2017-02-08 13:26:23,383 | INFO  | -message-handler | Activator                        | 71 - org.ops4j.pax.web.pax-web-extender-war - 3.2.9 | Destroying extension for bundle com.vz.onosproject.zeromqprovider
2017-02-08 13:26:23,413 | INFO  | -message-handler | ContextHandler                   | 57 - org.eclipse.jetty.aggregate.jetty-all-server - 8.1.19.v20160209 | stopped HttpServiceContext{httpContext=WebAppHttpContext{com.vz.onosproject.zeromqprovider - 176}}
2017-02-08 13:26:23,419 | INFO  | -message-handler | HttpServiceFactoryImpl           | 65 - org.ops4j.pax.web.pax-web-runtime - 3.2.9 | Unbinding bundle: [com.vz.onosproject.zeromqprovider [176]]
2017-02-08 13:26:23,459 | INFO  | -message-handler | ApplicationManager               | 127 - org.onosproject.onos-core-net - 1.9.0.SNAPSHOT | Application com.vz.onosproject.zeromqprovider has been deactivated
```