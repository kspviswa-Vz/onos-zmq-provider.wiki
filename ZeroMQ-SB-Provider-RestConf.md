### The REST URI for this application, can be accessed @ `http://localhost:8181/onos/v1/docs/`
Note : Replaced `localhost` with controller IP if accessing from outside system.

Select _**Sample app REST API**_ from the drop down.

![](https://cloud.githubusercontent.com/assets/25103024/22621003/0fddac80-eb3f-11e6-940c-2293496196ba.png)

Click _**Zmq : Sample Web Resource**_ to know list of REST URI endpoints available for this application.


### GET /zmq/flows/{deviceId}

Get all flows for a given ZMQ device 

```
Curl

curl -X GET --header 'Accept: application/json' 'http://localhost:8181/onos/zeromqprovider/zmq/flows/zmq%3Aviswa'

Request URL

http://localhost:8181/onos/zeromqprovider/zmq/flows/zmq%3Aviswa

Response Body

{
  "Flows": [
    "This is sample payload2",
    "This is sample payload2",
    "This is sample payload1",
    "This is sample payload1",
    "This is sample payload1"
  ]
}

Response Code

200

Response Headers

{
  "content-length": "141",
  "content-type": "application/json",
  "server": "Jetty(8.1.17.v20150415)"
}
```

### GET /zmq/devices 

Get total ZMQ devices known to this app

```

Curl

curl -X GET --header 'Accept: application/json' 'http://localhost:8181/onos/zeromqprovider/zmq/devices'

Request URL

http://localhost:8181/onos/zeromqprovider/zmq/devices

Response Body

{
  "ZMQ Devices": [
    "zmq:viswa",
    "zmq:127.0.0.1"
  ]
}

Response Code

200

Response Headers

{
  "content-length": "45",
  "content-type": "application/json",
  "server": "Jetty(8.1.17.v20150415)"
}

```

### GET /zmq/flows

Get all flows for all ZMQ devices

```
Curl

curl -X GET --header 'Accept: application/json' 'http://localhost:8181/onos/zeromqprovider/zmq/flows'

Request URL

http://localhost:8181/onos/zeromqprovider/zmq/flows

Response Body

{
  "Flows": [
    {
      "Device Flows": [
        "This is sample payload1",
        "This is sample payload2",
        "This is sample payload3",
        "This is sample payload3"
      ],
      "Device ID": "zmq:viswa"
    },
    {
      "Device Flows": [
        "This is sample payload1",
        "This is sample payload1",
        "This is sample payload2",
        "This is sample payload2",
        "This is sample payload3"
      ],
      "Device ID": "zmq:127.0.0.1"
    }
  ]
}

Response Code

200

Response Headers

{
  "content-length": "335",
  "content-type": "application/json",
  "server": "Jetty(8.1.17.v20150415)"
}
```

### POST /zmq/flows 

Installs flows to downstream ZMQ device

```
Curl

curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{ \ 
   "DeviceId" : "zmq:viswa", \ 
   "Payload" : "This is sample payload3" \ 
 }' 'http://localhost:8181/onos/zeromqprovider/zmq/flows'

Request URL

http://localhost:8181/onos/zeromqprovider/zmq/flows

Response Body

no content

Response Code

200

Response Headers

{
  "content-length": "0",
  "server": "Jetty(8.1.17.v20150415)",
  "content-type": null
}

```