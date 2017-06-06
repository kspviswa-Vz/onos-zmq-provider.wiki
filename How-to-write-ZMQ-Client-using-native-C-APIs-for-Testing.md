In this post, I will try to explain how to write a ZMQ client ( analogous to ZMQ device for this provider ) using native C API.

ZMQ Provider will be running a Server with `ZMQ_ROUTER` socket, listening in port 7900. Hence every ZMQ client ( i.e ZMQ device ) should connect to this server:port using `ZMQ_REQ` socket.

Every ZMQ Device have to be identified uniquely by ONOS. Hence it is very important to name the device. This can be set using `zsocket_set_identity()` API.

The REQ-REP pattern always work in "dialogue" basis. i.e Server won't send another message, unless Client asks for it. Hence it is also very important for the client to explicitly request server to send message. This is accomplished by sending a special message `READY`, to flag the server that, client is ready for accepting messages.

Following code explains above points with example.

### Create ZMQ context and init client

```
zctx_t *ctx = zctx_new ();
void *client = zsocket_new (ctx, ZMQ_REQ);
```

### Set `Identity` of the client so that ONOS can identify this device

```
char identity [10];
sprintf (identity, "zmq:%s", "localhost");
zsocket_set_identity (client, identity);
```

### Connect to server and signal that, client is ready to accept messages

```
zmq_connect (client, "tcp://localhost:7900");
while(true) {
    zmq_send (socket, "Ready", 5, 0);
    ....
    ....
}
```

### Accept messages from Server and keep listening for more after flagging `Ready`

```
/* Create an empty ØMQ message */
zmq_msg_t msg;
int rc = zmq_msg_init (&msg);

zmq_connect (client, "tcp://localhost:7900");
while(true) {
    zmq_send (socket, "Ready", 5, 0);
    assert (rc == 0);
    /* Block until a message is available to be received from socket */
    rc = zmq_recvmsg (socket, &msg, 0);
    assert (rc != -1);
    ....
}
```

